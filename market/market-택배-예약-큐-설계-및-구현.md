> **담당 범위:** 설계 · 구현 · 테스트
>
> **대상 서비스·모듈:** `services/market` (`market.shipment`)
>
> **관련 Issue·PR:** [#351](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/351) · [#398](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/398)(세미 성능 측정) · [#475](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/475) · [#478](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/478)(택배 예약 큐) · [#505](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/505)(택배 취소 큐 · 웹훅 경합 처리) · [#629](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/629)(MSA 운영 측정)
>
> **정리 기준:** [`0b25d9e4`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/0b25d9e4246a0eab7e27c0d3f20802858729b579) (develop, 2026-11-27)
>
> **정리 기준일:** 2026.11.27

## 목차

1. [구현 배경 및 주요 작업](#1-구현-배경-및-주요-작업)
2. [요구사항 및 정책](#2-요구사항-및-정책)
3. [설계 및 기술적 의사결정](#3-설계-및-기술적-의사결정)
4. [아키텍처 및 처리 흐름](#4-아키텍처-및-처리-흐름)
5. [주요 구현 내용](#5-주요-구현-내용)
6. [예외 처리 및 엣지 케이스](#6-예외-처리-및-엣지-케이스)
7. [테스트 및 검증 결과](#7-테스트-및-검증-결과)
8. [트러블슈팅](#8-트러블슈팅)
9. [한계 및 개선 사항](#9-한계-및-개선-사항)
10. [참고 자료](#10-참고-자료)

---

## 1. 구현 배경 및 주요 작업

세미 프로젝트(모놀리스)에서는 주문이 커밋된 직후 `afterCommit`에서 요청 스레드가 택배사 예약 API를 직접 호출했습니다. 세미 성능 측정([#351](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/351))에서 주문 · 결제 시나리오는 목표 25건/초에 못 미치는 5건/초에서 멈췄고, 스레드 덤프로 원인을 확인했습니다.

원인은 커넥션 풀 교착이었습니다. 주문 트랜잭션의 커넥션을 아직 반납하지 않은 상태에서 `afterCommit`의 택배 예약이 배송 정보를 읽으려고 두 번째 커넥션을 요청합니다. 풀(10개)이 이런 요청으로 가득 차면 모든 요청이 서로의 반납을 기다립니다. 덤프 시점에는 Hikari 사용 10 · 대기 202였고, 요청 스레드 10개가 `afterCommit`에서 두 번째 커넥션을, 155개가 주문 요청의 첫 커넥션을 기다리고 있었습니다([스레드 덤프 요약](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/perf/k6/results/threaddump-20261111-155054-summary.txt#L1-L8)). 택배사 응답이 느릴수록 한계는 더 내려가, 지연 1초에서 5건/초, 3초에서 2건/초 이하로 측정됐습니다(#351 「가설 분리 측정」).

그래서 요청 흐름에서 택배사 호출을 떼어 내고, 10초마다 도는 택배 예약 큐가 예약을 맡도록 바꿨습니다([#475](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/475) · [PR #478](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/478)).

| 작업 | 내용 |
| --- | --- |
| 요청 흐름에서 택배사 호출 제거 | 배송 `READY` 행(택배 주문번호 · 상품 요약)만 만들고 응답합니다. `afterCommit` 예약은 삭제했습니다. |
| 10초 택배 예약 큐 | `READY` 배송을 `FOR UPDATE SKIP LOCKED`로 한 건씩 확보하고, 30초 임대를 커밋한 뒤 트랜잭션 밖에서 택배사를 호출합니다. |
| 재시도 | 실패하면 `READY`로 두고 10초 → 30초 → 1분 고정 간격으로 끝까지 다시 시도합니다. |
| 기존 스케줄러 정리 | 5분 재예약 스케줄러와 `rebookReadyShipments`를 삭제했습니다. 큐가 그 역할을 대신합니다. |
| Flyway V5 | `shipment.next_attempt_at` · `attempt_count`와 `READY` 부분 인덱스를 추가했습니다. |

이후 같은 큐 구조를 택배 취소에도 적용했습니다([PR #505](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/505), [ADR 0026](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/decisions/0026-courier-cancel-queue-and-distance-judgment.md)). 판매자 수락 기능이 추가되면서 배송 행을 만드는 시점은 결제에서 판매자 수락으로 옮겨졌습니다([ADR 0013](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/decisions/0013-shipment-after-seller-accept.md)). 이 문서의 동작 설명은 정리 기준 커밋을 따릅니다.

## 2. 요구사항 및 정책

[#475](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/475)의 완료 기준과 [스케줄러 표 「택배 예약 큐」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/reference/schedulers.md#L16)가 원본입니다.

| 항목 | 정책 |
| --- | --- |
| 요청 응답 | 택배사가 느려도 요청(당시 결제, 지금은 판매자 수락)은 택배사를 기다리지 않습니다. |
| 중복 예약 | market 파드 2개에서 큐가 동시에 돌아도 같은 배송을 두 번 예약하지 않습니다. |
| 대상 | 가는 길(`OUTBOUND`)과 반품(`RETURN`)을 포함한 모든 `READY` 배송을 예약합니다. |
| 주기 · 건수 | 10초마다(`fixedDelay`) 실행하고, 한 번 실행할 때 최대 20건을 처리합니다. |
| 임대 | 확보한 배송의 `next_attempt_at`을 30초 뒤로 미룹니다. |
| 재시도 | 실패하면 `READY`로 두고 10초 → 30초 → 1분(이후 고정) 뒤에 다시 시도합니다. 포기하지 않습니다. |
| 택배사 타임아웃 | 연결 3초 · 응답 5초입니다([resilience](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/conventions/resilience.md#L44)). |
| 멱등 키 | `courierOrderNo = shipment-{배송 생성일 yyyyMMdd}-{배송ID 6자리}`를 `Idempotency-Key`로 보냅니다. 예: `shipment-20261112-000123`([market.md](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/services/market.md#L110)) |
| 지연 알림 | 만든 지 10분 넘게 `READY`인 배송이 1건 이상이면 상태 기준으로 한 번 알립니다([관측 「알림 규칙」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/infra/observability.md#L54)). |

## 3. 설계 및 기술적 의사결정

핵심 결정은 택배사를 기다리는 동안 DB 커넥션을 점유하지 않는 것입니다. 그래서 큐는 한 배송을 세 단계로 나눠 처리합니다. 확보 트랜잭션은 행을 잠그고 임대 시각만 기록한 뒤 바로 커밋합니다. 택배사 호출은 트랜잭션 밖에서 하고, 결과는 짧은 트랜잭션으로 저장합니다. 이렇게 하면 커넥션을 쓰는 시간이 택배사 응답 시간과 무관해집니다([코드 주석](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L63-L65)).

market은 파드 2개로 운영하므로 스케줄러도 두 곳에서 동시에 돕니다([ADR 0014](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/decisions/0014-gateway-market-k3s-two-pods.md), [스케줄러 「주의」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/reference/schedulers.md#L40)). `SKIP LOCKED`는 확보 트랜잭션 동안만 다른 파드를 막으므로, 커밋 뒤에도 같은 배송을 다시 확보하지 않도록 `next_attempt_at`을 30초 뒤로 미루는 임대를 둡니다. 30초는 택배사 타임아웃(연결 3초 · 응답 5초)보다 넉넉하게 정한 값입니다([`Shipment.QUEUE_LEASE`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/Shipment.java#L19-L20)).

한 번에 20건을 함께 임대하지 않고 배송 건을 한 건씩 확보합니다. 여러 건을 한꺼번에 임대하면 뒤쪽 배송은 앞 배송들의 택배사 호출이 끝나기를 기다리는 동안 임대 시간을 소모하기 때문입니다([코드 주석](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L35-L36)).

같은 `courierOrderNo`를 멱등 키로 다시 보내므로 계속 재시도해도 안전하다고 보고, 포기 없이 재시도합니다([스케줄러 「끝까지」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/reference/schedulers.md#L42)). 대신 실패를 건마다 알리지 않고 「오래 남은 배송이 있다」는 상태로 한 번 알립니다.

| 결정 | 얻은 것 | 트레이드오프 |
| --- | --- | --- |
| 요청 흐름에서 택배사 호출 분리 | 요청 응답이 택배사 지연 · 장애와 무관해집니다. | 예약이 최대 한 주기(10초) 이상 늦어집니다. |
| 확보 · 호출 · 저장 3단계 | 택배사를 기다리는 동안 DB 커넥션을 점유하지 않습니다. | 호출과 저장 사이에 웹훅 · 취소 저장이 끼어들 수 있어 §6에서 처리합니다. |
| `SKIP LOCKED` + 30초 임대 | 파드 2개가 같은 배송을 두 번 예약하지 않습니다. | 호출 중 파드가 종료되면 그 배송은 임대 30초가 지난 뒤 다시 확보됩니다. |
| 포기 없는 재시도 | 일시 장애가 끝나면 자동으로 예약됩니다. | 고칠 수 없는 실패(4xx)도 계속 재시도합니다(§9). |
| 서킷 브레이커 미사용 | 팀 결정을 따릅니다([ADR 0011](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/decisions/0011-no-circuit-breaker.md)). | 장애 중에도 1분마다 택배사를 호출합니다. |
| `@Scheduled` 스레드 4개 | 택배 예약 큐가 길어져도 다른 스케줄러가 제 주기에 실행됩니다([application.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/resources/application.yml#L26-L31)). | — |

큐 대신 검토한 다른 방식(예: Kafka 이벤트로 예약)은 Issue · PR · ADR에 기록이 없습니다. 택배 예약 큐만 다룬 ADR도 없으며, 취소 큐 ADR([0026](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/decisions/0026-courier-cancel-queue-and-distance-judgment.md))이 예약 큐를 같은 원칙의 선례로 적고 있습니다.

## 4. 아키텍처 및 처리 흐름

### 변경 전 (세미, 2026-11-11 측정 당시)

요청 스레드가 주문 커밋 뒤에도 첫 커넥션을 반납하지 않은 채 두 번째 커넥션과 택배사 응답을 기다렸습니다.

```mermaid
sequenceDiagram
    participant C as 클라이언트
    participant O as 주문 API (요청 스레드)
    participant P as 커넥션 풀 (10개)
    participant K as 택배사
    C->>O: 주문 생성
    O->>P: 커넥션 1 (주문 트랜잭션)
    O->>O: 주문 커밋
    Note over O: afterCommit 실행, 커넥션 1은 아직 반납 전
    O->>P: 커넥션 2 (배송 정보 조회)
    Note over P: 풀이 비면 커넥션 2를 계속 기다림 (교착)
    O->>K: 택배 예약 (응답까지 요청 스레드 대기)
    O-->>C: 응답
```

### 변경 후 (정리 기준 커밋)

판매자 수락은 배송 행만 저장하고 응답합니다. 택배 예약 큐가 배송을 한 건씩 확보해 예약합니다.

```mermaid
sequenceDiagram
    participant S as 판매자 수락 API
    participant DB as market DB (shipment)
    participant Q as 택배 예약 큐 (10초, 파드마다)
    participant K as 택배사
    S->>DB: 수락 트랜잭션에서 READY 행과 courierOrderNo 저장 후 커밋
    Note over S: 택배사를 호출하지 않고 응답
    loop 한 번 실행에 최대 20건
        Q->>DB: [트랜잭션 1] 시도할 때가 된 READY 1건을 FOR UPDATE SKIP LOCKED
        Q->>DB: next_attempt_at을 30초 뒤로 기록(임대) 후 커밋
        Q->>DB: 주문 배송지 · 판매자 기본 배송지 조회
        Q->>K: POST /api/v1/shipments (Idempotency-Key = courierOrderNo)
        alt 성공
            Q->>DB: [트랜잭션 2] BOOKED, 송장번호 · 예약 시각, 상태 이벤트
        else 실패
            Q->>DB: [트랜잭션 3] 아직 READY면 attempt_count 증가, 다음 시도 시각, last_error
        end
    end
```

- 확보 쿼리는 `status = 'READY'`이고 `next_attempt_at`이 비었거나 지난 행을 `next_attempt_at nulls first, id` 순으로 한 건 가져옵니다. 그래서 새 배송이 재시도를 기다리는 배송보다 먼저 확보됩니다([`findNextBookable`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/infrastructure/repository/ShipmentRepository.java#L37-L47)).
- 보내는 쪽과 받는 쪽은 배송 방향으로 정합니다. 가는 길은 판매자 기본 배송지에서 주문 배송지로, 반품은 주문 배송지(구매자)에서 판매자 기본 배송지로 보냅니다([`bookingRequest`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L177-L190)).
- 예약에 성공하면 같은 트랜잭션에서 판매자 알림용 `ShipmentStatusChanged` 이벤트도 남겨 상태와 이벤트를 함께 커밋합니다([`bookClaimed`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L85-L105)).

## 5. 주요 구현 내용

### 5.1 배송 행 생성

판매자 수락 트랜잭션([`SellerOrderDecisionTransactions.accept`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/order/application/SellerOrderDecisionTransactions.java#L61-L70))이 `ShipmentService.createShipment`를 호출합니다. 이 메서드는 배송 행을 저장하고 택배 주문번호만 붙입니다. 반품 승인도 `createReturnShipment`로 같은 방식으로 처리합니다([ShipmentService.java#L45-L61](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L45-L61)).

```java
// ShipmentService.java L49-53
public void createShipment(Long sellerOrderId, List<String> productNames) {
    Shipment shipment = shipmentRepository.save(new Shipment(sellerOrderId, itemSummary(productNames)));
    shipment.assignCourierOrderNo(LocalDate.now());
    shipmentRepository.save(shipment);
}
```

### 5.2 확보 · 호출 · 저장

`ShipmentScheduler`가 10초마다 `bookReadyShipments`를 호출합니다([ShipmentScheduler.java#L18-L23](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/infrastructure/scheduler/ShipmentScheduler.java#L18-L23)). 이 메서드는 최대 20번 반복하며 배송을 한 건 확보하고 바로 예약합니다([ShipmentService.java#L63-L83](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L63-L83)).

```java
// ShipmentService.java L66-83
public void bookReadyShipments() {
    for (int i = 0; i < BOOKING_BATCH_SIZE; i++) {          // 20
        Shipment shipment = claimNextForBooking(LocalDateTime.now());
        if (shipment == null) {
            return;
        }
        bookClaimed(shipment);                               // 트랜잭션 밖에서 택배사 호출
    }
}

private Shipment claimNextForBooking(LocalDateTime now) {
    return new TransactionTemplate(transactionManager).execute(status -> shipmentRepository.findNextBookable(now)
            .map(shipment -> {
                shipment.lease(now);                         // next_attempt_at = now + 30초
                return shipmentRepository.saveAndFlush(shipment);
            })
            .orElse(null));
}
```

### 5.3 큐 상태 저장 위치

별도 큐 테이블을 두지 않고 `shipment` 행의 세 칸으로 큐 상태를 관리합니다.

| 칸 | 용도 | 마이그레이션 |
| --- | --- | --- |
| `next_attempt_at` | 큐가 다음에 확보할 수 있는 시각을 기록합니다. 비어 있으면 바로 확보하며, 임대와 재시도 대기에 함께 씁니다. | [V5](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/resources/db/migration/V5__add_shipment_booking_queue.sql#L1-L11) |
| `attempt_count` | 실패 횟수를 기록하고 다음 대기 시간을 정하는 데 씁니다. | V5 |
| `last_error` | 마지막 실패 원인(예외 종류와 메시지, 최대 500자)을 기록합니다. | [V7](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/resources/db/migration/V7__add_shipment_cancel_queue.sql#L7-L8)(취소 큐와 함께 추가) |

인덱스는 `READY` 행만 담는 부분 인덱스 `idx_shipment_ready_next_attempt_at`입니다. 취소 큐도 같은 칸을 쓰지만, 한 배송은 `READY`(예약 큐)이거나 `CANCEL_PENDING`(취소 큐) 중 하나라 서로 겹치지 않습니다([Shipment.java#L55-L57](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/Shipment.java#L55-L57)).

재시도 간격은 엔티티가 계산합니다. 예약에 성공하면(`book`) 세 칸을 모두 비웁니다([Shipment.java#L106-L123](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/Shipment.java#L106-L123), [`book`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/Shipment.java#L191-L200)).

```java
// Shipment.java L22-23, L113-123
static final List<Duration> QUEUE_RETRY_DELAYS =
        List.of(Duration.ofSeconds(10), Duration.ofSeconds(30), Duration.ofMinutes(1));

public void recordAttemptFailure(LocalDateTime now, String reason) {
    this.attemptCount++;
    this.nextAttemptAt = now.plus(retryDelay(this.attemptCount));
    this.lastError = truncate(reason);
}

static Duration retryDelay(int failedCount) {
    int index = Math.min(failedCount, QUEUE_RETRY_DELAYS.size()) - 1;
    return QUEUE_RETRY_DELAYS.get(index);
}
```

### 5.4 택배사 호출과 실패 분류

`CourierClient.book`은 `Idempotency-Key: {courierOrderNo}` 헤더로 예약을 요청하고, 실패하면 `CourierBookingException`을 던집니다. 5xx · 408 · 429 · 시간 초과 · 연결 실패이면 `retryable`을 `true`로 표시합니다([CourierClient.java#L71-L94](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/infrastructure/courier/CourierClient.java#L71-L94)).

정리 기준 커밋에서 `retryable`은 로그 수준만 구분합니다. 큐는 어느 경우든 배송을 `READY`로 두고 같은 간격으로 다시 시도합니다([`logBookingFailure`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L129-L139)).

| 실패 | 로그 | 큐 동작 |
| --- | --- | --- |
| 5xx · 408 · 429 · 시간 초과 · 연결 실패 | `warn` | `READY`로 두고 다시 시도합니다. |
| 4xx 거절 · 그 밖의 예외 | `error` | `READY`로 두고 다시 시도합니다. 사람이 확인하도록 `error`로 남깁니다. |
| 판매자 기본 배송지를 쓸 수 없음(`SellerAddressUnavailableException`) | `warn` | 예약을 보류하고 `READY`로 두며, 같은 `courierOrderNo`로 다시 시도합니다. |

### 5.5 오래 남은 배송 지표

큐가 포기하지 않으므로 실패를 건마다 알리지 않습니다. 대신 `StuckShipmentMetrics`가 만든 지 10분이 넘도록 `READY`인 배송 수를 게이지 `replant.shipment.stuck{status="READY"}`(Prometheus 이름 `replant_shipment_stuck`)로 노출합니다. DB를 읽지 못하면 0 대신 `NaN`을 반환해 알림이 잘못 꺼지지 않게 합니다([StuckShipmentMetrics.java#L13-L56](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/infrastructure/metrics/StuckShipmentMetrics.java#L13-L56)). 이 지표는 택배 취소 큐 작업([PR #505](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/505))에서 추가했습니다.

## 6. 예외 처리 및 엣지 케이스

확보와 저장 사이에 택배사를 호출하므로, 그 사이에 같은 배송이 다른 경로로 바뀔 수 있습니다. 배송 엔티티의 `@Version`으로 늦게 저장하는 쪽을 실패시키고, 실패한 쪽은 최신 행을 다시 읽어 처리합니다.

| 상황 | 처리 | 근거 |
| --- | --- | --- |
| 두 파드가 같은 순간 큐를 실행 | 잠긴 행은 `SKIP LOCKED`로 건너뛰고, 커밋 뒤에는 임대로 다시 확보하지 않습니다. | [`findNextBookable`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/infrastructure/repository/ShipmentRepository.java#L37-L47), 테스트 S-F07 |
| 택배사 호출 중 파드 종료 | 임대 30초가 지나면 다른 실행이 다시 확보해 같은 `courierOrderNo`로 요청합니다. | [`lease`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/Shipment.java#L106-L110) (테스트 없음) |
| 예약 저장보다 택배사 웹훅이 먼저 반영됨 | 판매자가 집하점 2km 안이면 택배사가 예약 직후 `CANCEL_LOCKED` 웹훅을 보냅니다. 이때 상태는 유지하고 송장번호 · 예약 시각만 채운 뒤 판매자 알림용 `BOOKED` 이벤트를 발행합니다. | [`recoverBookingConflict`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L107-L127), [`fillMissedBooking`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/Shipment.java#L174-L189) |
| 예약 중 구매자가 취소(`CANCEL_PENDING`) | 예약 결과로 덮어쓰지 않습니다. 택배사에 생긴 예약은 택배 취소 큐가 주문번호로 취소합니다. | 같은 코드, [ADR 0026](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/decisions/0026-courier-cancel-queue-and-distance-judgment.md) |
| 충돌 복구 중 다시 충돌 | 이번 예약 알림은 보내지 않고 `warn` 로그를 남깁니다. 배송 상태는 웹훅이 반영합니다. | [ShipmentService.java#L123-L126](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L123-L126) |
| 실패 기록 전에 상태가 바뀜 | 최신 행이 아직 `READY`일 때만 실패를 기록합니다. | [`recordAttemptFailure`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L141-L151) |
| 한 배송이 계속 실패 | 그 배송만 뒤로 미루고 같은 실행에서 다른 배송을 이어서 예약합니다. | 테스트 「한 배송이 실패해도 다른 배송은 이어서 예약한다」 |
| 수락 트랜잭션 롤백 | 같은 트랜잭션이라 배송 행도 남지 않습니다. | 테스트 S-F01 |

## 7. 테스트 및 검증 결과

### 7.1 자동 테스트

정리 기준 커밋 `0b25d9e4`에서 배송 큐 관련 테스트 클래스 5개를 직접 실행했습니다. 2026-11-27 로컬 Windows 11 환경에서 Docker(Testcontainers `SharedPostgres`, 기본 이미지 `postgres:17-alpine`)를 사용했고, `./gradlew :services:market:test --tests <클래스>` 결과 46건이 모두 통과했습니다(실패 0 · 건너뜀 0). 택배사 · 회원 · 주문 조회는 `@MockitoBean`으로 대신했으므로 실제 택배사는 호출하지 않았습니다.

| 시나리오 | 환경·확인 방법 | 결과 | 근거 |
| --- | --- | --- | --- |
| 큐가 `READY`를 예약해 `BOOKED` · 송장번호를 저장하고 같은 멱등 키를 사용합니다. | Testcontainers PostgreSQL | 통과 | [ShipmentBookingQueueIntegrationTest#L96-L109](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L96-L109) |
| [S-F02] 실패하면 `READY`로 남고 10초 안에는 다시 호출하지 않습니다. | 〃 | 통과 | [#L111-L127](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L111-L127) |
| [S-F02] 시도 시각이 지나면 같은 키로 다시 예약하고 간격이 30초로 늘어납니다. | 〃 | 통과 | [#L129-L145](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L129-L145) |
| 판매자 주소를 읽지 못하면 `READY`로 남깁니다. | 〃 | 통과 | [#L147-L159](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L147-L159) |
| `CANCEL_LOCKED` 웹훅이 예약 저장보다 먼저 와도 송장번호 · 예약 시각을 채우고 `BOOKED` 알림을 보냅니다. | 〃 | 통과 | [#L161-L183](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L161-L183) |
| 한 배송이 실패해도 다른 배송은 예약합니다. | 〃 | 통과 | [#L185-L198](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L185-L198) |
| [S-F07] 인스턴스 A가 택배사를 기다리는 동안 B가 큐를 실행해도 같은 배송을 다시 확보하지 않습니다. | 〃, 스레드 2개와 래치 | 통과 | [#L200-L231](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L200-L231) |
| [S-F08] 택배사가 3초 늦어도 수락 쪽 배송 생성은 1초 안에 끝나고, 예약은 큐가 완료합니다. | 〃 | 통과 | [ShipmentCreateIntegrationTest#L116-L139](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentCreateIntegrationTest.java#L116-L139) |
| [S-F01] 수락이 커밋돼도 택배사를 호출하지 않고 `READY`만 남기며, 롤백되면 행을 남기지 않습니다. | 〃 | 통과 | [ShipmentCreateIntegrationTest#L78-L114](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentCreateIntegrationTest.java#L78-L114) |
| 임대 30초, 재시도 10초 → 30초 → 1분 고정, 실패 원인 500자 제한, 성공 시 기록 초기화를 확인합니다. | 단위 테스트 | 통과 | [ShipmentTest#L168-L234](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/test/java/com/justcommit/backend/market/shipment/domain/ShipmentTest.java#L168-L234) |
| 택배사 500을 재시도 가능한 실패로 분류하고 `Idempotency-Key` 헤더를 보냅니다. | 단위 테스트(가짜 HTTP 서버) | 통과 | [CourierClientTest#L43-L82](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/market/src/test/java/com/justcommit/backend/market/shipment/infrastructure/courier/CourierClientTest.java#L43-L82) |
| 오래 남은 배송 수를 세고, DB 오류 때 `NaN`을 반환합니다. | 단위 테스트 | 통과 | `StuckShipmentMetricsTest` |
| PR #478 머지 당시 CI | GitHub Actions | 확인 필요 | 당시 PR 브랜치에 CI 체크 기록이 없습니다. |
| 운영 파드 2개에서 중복 예약이 없는지 | 운영 관찰 | 미실행 | 운영 DB · 로그를 대조한 기록이 없습니다. |

### 7.2 부하 측정 (참고)

세미 측정과 MSA 운영 측정은 같은 k6 시나리오와 판정 기준(p95 2초 또는 에러 5%)을 사용했습니다.

| 측정 | 조건 | 주문 · 결제 한계 | 근거 |
| --- | --- | --- | --- |
| 세미 모놀리스 | t3.medium 1대, 커넥션 풀 10, 택배 가짜 서버 | 5건/초(커넥션 풀 교착) | [PR #398](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/398) |
| MSA 운영 | 앱 서버 t3.large(K3s) + 데이터 서버 t3.medium | 10건/초(p95 198ms), 20건/초에서 앱 서버 CPU 100% | [PR #629](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/629) |

MSA 측정의 주문 시나리오([`perf/k6/order.js`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/perf/k6/order.js#L68-L71): 장바구니 담기 → 주문)는 배송을 만들지 않습니다. 정리 기준 커밋에서는 판매자 수락 때 배송을 만들기 때문입니다. 따라서 5건/초에서 10건/초로의 개선은 예약 큐만의 효과가 아니라 서비스 분리, 서버 구성, 배송 생성 시점 변경이 함께 반영된 결과입니다. 예약 큐 자체의 부하 측정은 실행하지 않았습니다.

## 8. 트러블슈팅

| 문제 | 원인 | 해결 | 근거 |
| --- | --- | --- | --- |
| 세미 주문 교착이 택배 지연 0초에서는 가끔만 재현됩니다. | 경쟁 구간이 짧아 풀 고갈이 확률적으로만 발생합니다. | 택배 가짜 서버에 1초 지연을 넣어 결정적으로 재현했습니다. 서버 JRE에 `jstack`이 없어 `SIGQUIT`으로 스레드 덤프를 남겼습니다. | [PR #398](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/398) 「To Reviewers」 |
| 처음 작성한 동시성 테스트가 임대 코드를 지워도 통과했습니다. | 두 스레드가 같은 지연으로 함께 진행해 경쟁 구간이 생기지 않았습니다. | 래치로 「A가 택배사를 기다리는 동안 B가 큐를 한 번 모두 실행한다」는 순서를 강제했고, 임대를 빼면 테스트가 실패하는 것을 확인했습니다. | [PR #478](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/478) 「To Reviewers」, 테스트 S-F07 |

## 9. 한계 및 개선 사항

2026-11-27 기준 상태입니다. 아래 표의 「현재 동작」은 정리 기준 커밋, 「개선 계획」의 PR은 아직 머지 전(리뷰 중)입니다. 머지되면 §2 · §4 · §5.4 · §5.5 · §6 · §7을 새 정리 기준 커밋으로 다시 정리합니다.

| 한계 | 현재 동작 | 개선 계획 |
| --- | --- | --- |
| 4xx도 끝없이 재시도 | `retryable`은 로그 수준만 구분합니다. 잘못된 주소처럼 고칠 수 없는 요청도 1분마다 택배사를 호출하고 지연 알림이 켜진 채로 남아, 사람이 `last_error`를 보고 처리해야 합니다. | [#671](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/671) → [PR #684](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/684)(리뷰 중): 택배사 응답을 오류 코드까지 읽어 나눕니다. 400 · 409 `IDEMPOTENCY_KEY_REUSED`는 재시도를 멈추고 배송을 `REVIEW_REQUIRED`(확인 필요, 화면 · 주문 모듈에는 `READY`로 보임)로 바꾼 뒤 `replant_shipment_stuck{status="REVIEW_REQUIRED"}`로 바로 알립니다. 5xx · 408 · 429 · 시간 초과와 설정 문제(401 · 404)는 계속 재시도합니다. 409 `ORDER_ALREADY_CANCELLED`는 예약 중 구매자가 취소한 경우 택배 취소 큐가 `CANCELLED`로 맞추고, market이 취소하지 않은 `READY` 배송이면 주문 · 환불이 따라오지 않으므로 확인 필요로 둡니다. 사람이 고친 뒤 `READY`로 되돌리는 순서는 `docs/infra/shipment-review-runbook.md`에 둡니다. |
| 재시도마다 요청 본문을 새로 생성 | 첫 시도가 택배사에 저장된 뒤 판매자 배송지가 바뀌면 같은 멱등 키에 다른 본문을 보내 409 `IDEMPOTENCY_KEY_REUSED`가 반복될 수 있습니다. | [#672](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/672) → [PR #685](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/685)(리뷰 중, #684 다음에 머지): 첫 시도 직전에 본문을 `shipment.booking_request`(Flyway V14)에 판매자 배송지 키로 암호화해 저장 · 커밋하고, 재시도는 같은 본문을 보냅니다. 예약 · 취소로 큐를 떠나면 비웁니다. 「첫 시도 시간 초과 → 판매자 배송지 변경 → 재시도」를 WireMock으로 재현해 409 없이 예약되는 것을 확인했습니다(S-F15). |
| 예약 지연 | 수락 뒤 최대 한 주기(10초)는 예약 전이고, 실패가 이어지면 1분 간격으로 시도합니다. | 설계상 허용합니다(§3). |
| 큐 자체의 부하 측정 없음 | §7.2를 참고합니다. | — |
| 설정 오류 때 큐 계속 호출 | API 키 · 주소 설정이 틀리면(401 · 404) 모든 예약이 같이 실패하는데, 고치기 전까지 1분마다 택배사를 호출합니다. | [#670](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/670) 범위 밖(Should): 설정 오류 때 큐 일시 정지. |

## 10. 참고 자료

- 설계: [스케줄러 표](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/reference/schedulers.md) · [resilience](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/conventions/resilience.md) · [market 서비스 카드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/services/market.md)
- ADR: [0011 서킷 브레이커 미사용](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/decisions/0011-no-circuit-breaker.md) · [0013 판매자 수락 후 배송](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/decisions/0013-shipment-after-seller-accept.md) · [0014 market 파드 2개](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/decisions/0014-gateway-market-k3s-two-pods.md) · [0026 택배 취소 큐](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/docs/decisions/0026-courier-cancel-queue-and-distance-judgment.md)
- 측정: [세미 측정 PR #398](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/398) · [MSA 운영 측정 PR #629](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/629)
- 구현 커밋: [`aa508bb`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/aa508bb963bd7f655f1dc9636eca1feb221286fd)(PR #478 스쿼시 머지)
