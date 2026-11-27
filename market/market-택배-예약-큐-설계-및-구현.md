> **담당 범위:** 설계 · 구현 · 테스트
>
> **대상 서비스·모듈:** `services/market` (`market.shipment`)
>
> **관련 Issue·PR:** [#351](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/351) · [#398](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/398)(세미 성능 측정) · [#475](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/475) · [#478](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/478)(택배 예약 큐) · [#505](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/505)(택배 취소 큐 · 웹훅 경합 처리) · [#629](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/629)(MSA 운영 측정) · [#670](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/670)(택배 큐 신뢰성) · [#684](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/684)(실패 분류 · 확인 필요, #671) · [#685](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/685)(첫 요청 본문 고정, #672) · [#689](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/689)(본문 암호화 키 분리, #688) · [#690](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/690)(옛 키 읽기 제거)
>
> **정리 기준:** [`34519184`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/34519184bff5e5b235977c5e12aa73b43423e332) (develop, 2026-11-27)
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

원인은 커넥션 풀 교착이었습니다. 주문 트랜잭션의 커넥션을 아직 반납하지 않은 상태에서 `afterCommit`의 택배 예약이 배송 정보를 읽으려고 두 번째 커넥션을 요청합니다. 풀(10개)이 이런 요청으로 가득 차면 모든 요청이 서로의 반납을 기다립니다. 덤프 시점에는 Hikari 사용 10 · 대기 202였고, 요청 스레드 10개가 `afterCommit`에서 두 번째 커넥션을, 155개가 주문 요청의 첫 커넥션을 기다리고 있었습니다([스레드 덤프 요약](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/perf/k6/results/threaddump-20261111-155054-summary.txt#L1-L8)). 택배사 응답이 느릴수록 한계는 더 내려가, 지연 1초에서 5건/초, 3초에서 2건/초 이하로 측정됐습니다(#351 「가설 분리 측정」).

그래서 요청 흐름에서 택배사 호출을 떼어 내고, 10초마다 도는 택배 예약 큐가 예약을 맡도록 바꿨습니다([#475](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/475) · [PR #478](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/478)). 그 뒤 Sprint 4에서 큐가 고칠 수 없는 실패까지 끝없이 재시도하던 문제와, 재시도마다 본문을 새로 만들어 멱등 키 충돌이 날 수 있던 문제를 고쳤습니다([#670](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/670) · [PR #684](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/684) · [PR #685](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/685)).

| 작업 | 내용 |
| --- | --- |
| 요청 흐름에서 택배사 호출 제거 | 배송 `READY` 행(택배 주문번호 · 상품 요약)만 만들고 응답합니다. `afterCommit` 예약은 삭제했습니다. (#478) |
| 10초 택배 예약 큐 | `READY` 배송을 `FOR UPDATE SKIP LOCKED`로 한 건씩 확보하고, 30초 임대를 커밋한 뒤 트랜잭션 밖에서 택배사를 호출합니다. (#478) |
| 재시도 | 일시적 실패면 `READY`로 두고 10초 → 30초 → 1분 고정 간격으로 끝까지 다시 시도합니다. (#478) |
| 기존 스케줄러 정리 | 5분 재예약 스케줄러와 `rebookReadyShipments`를 삭제했습니다. 큐가 그 역할을 대신합니다. (#478) |
| Flyway V5 | `shipment.next_attempt_at` · `attempt_count`와 `READY` 부분 인덱스를 추가했습니다. (#478) |
| 실패 분류 · 확인 필요 | 택배사 응답을 오류 코드까지 읽어 나누고, 다시 보내도 같은 거절이면 배송을 `REVIEW_REQUIRED`로 멈춘 뒤 알립니다. (#684) |
| 첫 요청 본문 고정 · Flyway V14 | 첫 시도 직전에 본문을 암호화해 `shipment.booking_request`에 저장하고, 재시도는 같은 본문을 보냅니다. (#685) |
| 본문 암호화 키 분리 | member도 가진 판매자 배송지 키 대신 market 전용 키 `MARKET_BOOKING_REQUEST_KEY`로 암호화합니다. (#689) |

이후 같은 큐 구조를 택배 취소에도 적용했습니다([PR #505](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/505), [ADR 0026](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/decisions/0026-courier-cancel-queue-and-distance-judgment.md)). 판매자 수락 기능이 추가되면서 배송 행을 만드는 시점은 결제에서 판매자 수락으로 옮겨졌습니다([ADR 0013](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/decisions/0013-shipment-after-seller-accept.md)). 이 문서의 동작 설명은 정리 기준 커밋을 따릅니다.

## 2. 요구사항 및 정책

[#475](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/475) · [#670](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/670)의 완료 기준과 [스케줄러 표 「택배 예약 큐」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/reference/schedulers.md#L16)가 원본입니다.

| 항목 | 정책 |
| --- | --- |
| 요청 응답 | 택배사가 느려도 요청(당시 결제, 지금은 판매자 수락)은 택배사를 기다리지 않습니다. |
| 중복 예약 | market 파드 2개에서 큐가 동시에 돌아도 같은 배송을 두 번 예약하지 않습니다. |
| 대상 | 가는 길(`OUTBOUND`)과 반품(`RETURN`)을 포함한 모든 `READY` 배송을 예약합니다. |
| 주기 · 건수 | 10초마다(`fixedDelay`) 실행하고, 한 번 실행할 때 최대 20건을 처리합니다. |
| 임대 | 확보한 배송의 `next_attempt_at`을 30초 뒤로 미룹니다. |
| 재시도 | 일시적 실패(5xx · 408 · 429 · 시간 초과)와 설정 문제(401 · 404)는 `READY`로 두고 10초 → 30초 → 1분(이후 고정) 뒤에 다시 시도합니다. |
| 재시도 멈춤 | 다시 보내도 같은 거절(400 · 409 `IDEMPOTENCY_KEY_REUSED` · `READY`인데 409 `ORDER_ALREADY_CANCELLED`)이면 `REVIEW_REQUIRED`(확인 필요)로 바꾸고 더 시도하지 않습니다. 사람이 고친 뒤 `READY`로 되돌립니다([확인 필요 배송 처리](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/infra/shipment-review-runbook.md)). |
| 화면에 보이는 상태 | `REVIEW_REQUIRED`는 운영 내부 상태라 화면 · 주문 모듈에는 `READY`로 보이고, 구매자 취소도 `READY`처럼 받습니다. |
| 택배사 타임아웃 | 연결 3초 · 응답 5초입니다([resilience](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/conventions/resilience.md#L44)). |
| 멱등 키 | `courierOrderNo = shipment-{배송 생성일 yyyyMMdd}-{배송ID 6자리}`를 `Idempotency-Key`로 보냅니다. 예: `shipment-20261112-000123`([market.md](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/services/market.md#L110)) |
| 요청 본문 | 첫 시도 직전에 만든 본문을 저장하고, 재시도는 같은 본문을 보냅니다. 판매자 주소가 들어 있어 market 전용 키(`MARKET_BOOKING_REQUEST_KEY`)로 암호화합니다([환경변수](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/reference/env-vars.md)). |
| 알림 | 만든 지 10분 넘게 `READY`인 배송, 또는 `REVIEW_REQUIRED` 배송이 1건 이상이면 상태 기준으로 한 번 알립니다([관측 「알림 규칙」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/infra/observability.md#L54)). |

## 3. 설계 및 기술적 의사결정

핵심 결정은 택배사를 기다리는 동안 DB 커넥션을 점유하지 않는 것입니다. 그래서 큐는 한 배송을 세 단계로 나눠 처리합니다. 확보 트랜잭션은 행을 잠그고 임대 시각만 기록한 뒤 바로 커밋합니다. 택배사 호출은 트랜잭션 밖에서 하고, 결과는 짧은 트랜잭션으로 저장합니다. 이렇게 하면 커넥션을 쓰는 시간이 택배사 응답 시간과 무관해집니다([코드 주석](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L64-L66)).

market은 파드 2개로 운영하므로 스케줄러도 두 곳에서 동시에 돕니다([ADR 0014](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/decisions/0014-gateway-market-k3s-two-pods.md), [스케줄러 「주의」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/reference/schedulers.md#L40)). `SKIP LOCKED`는 확보 트랜잭션 동안만 다른 파드를 막으므로, 커밋 뒤에도 같은 배송을 다시 확보하지 않도록 `next_attempt_at`을 30초 뒤로 미루는 임대를 둡니다. 30초는 택배사 타임아웃(연결 3초 · 응답 5초)보다 넉넉하게 정한 값입니다([`Shipment.QUEUE_LEASE`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/Shipment.java#L19-L20)).

한 번에 20건을 함께 임대하지 않고 배송 건을 한 건씩 확보합니다. 여러 건을 한꺼번에 임대하면 뒤쪽 배송은 앞 배송들의 택배사 호출이 끝나기를 기다리는 동안 임대 시간을 소모하기 때문입니다([코드 주석](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L35-L36)).

같은 `courierOrderNo`를 멱등 키로 다시 보내므로 일시적 실패는 계속 재시도해도 안전합니다([스케줄러 「끝까지」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/reference/schedulers.md#L42)). 대신 실패를 건마다 알리지 않고 「오래 남은 배송이 있다」는 상태로 한 번 알립니다. 다만 다시 보내도 같은 결과인 거절까지 재시도하면 큐가 같은 배송을 계속 호출하고 원인이 묻히므로, 그런 거절은 재시도를 멈추고 사람에게 넘깁니다(#684).

멱등 키가 안전하려면 같은 키에 같은 본문을 보내야 합니다. 택배사(404-express)는 같은 키에 다른 본문이 오면 409 `IDEMPOTENCY_KEY_REUSED`로 거절합니다. 그래서 첫 시도 직전에 본문을 저장해 **택배사를 부르기 전에 커밋**하고, 재시도는 저장한 본문을 보냅니다. 호출 뒤에 저장하면 시간 초과처럼 응답을 못 받은 경우 본문이 남지 않습니다(#685).

| 결정 | 얻은 것 | 트레이드오프 |
| --- | --- | --- |
| 요청 흐름에서 택배사 호출 분리 | 요청 응답이 택배사 지연 · 장애와 무관해집니다. | 예약이 최대 한 주기(10초) 이상 늦어집니다. |
| 확보 · 호출 · 저장 3단계 | 택배사를 기다리는 동안 DB 커넥션을 점유하지 않습니다. | 호출과 저장 사이에 웹훅 · 취소 저장이 끼어들 수 있어 §6에서 처리합니다. |
| `SKIP LOCKED` + 30초 임대 | 파드 2개가 같은 배송을 두 번 예약하지 않습니다. | 호출 중 파드가 종료되면 그 배송은 임대 30초가 지난 뒤 다시 확보됩니다. |
| 일시적 실패는 포기 없이 재시도 | 일시 장애가 끝나면 자동으로 예약됩니다. | 장애 중에도 1분마다 택배사를 호출합니다. |
| 같은 거절은 `REVIEW_REQUIRED`로 멈춤 | 고칠 수 없는 요청을 반복 호출하지 않고, 사람이 볼 배송만 알림에 남습니다. | 사람이 고쳐 `READY`로 되돌려야 다시 예약됩니다. 관리 API 없이 운영 SQL로 처리합니다. |
| 확인 필요를 화면에는 `READY`로 보임 | 프론트 · 주문 모듈을 바꾸지 않고, 구매자 취소도 그대로 받습니다. | 구매자 · 판매자는 예약이 멈춘 것을 모릅니다(운영자가 처리). |
| 첫 요청 본문 저장(암호화) | 재시도마다 같은 본문이라 판매자 배송지가 바뀌어도 409가 나지 않습니다. | 예약 전까지 판매자 주소 암호문이 배송 행에 남습니다(예약 · 취소 때 비움). market 전용 키가 하나 늘었습니다. |
| 서킷 브레이커 미사용 | 팀 결정을 따릅니다([ADR 0011](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/decisions/0011-no-circuit-breaker.md)). | 장애 중에도 1분마다 택배사를 호출합니다. |
| `@Scheduled` 스레드 4개 | 택배 예약 큐가 길어져도 다른 스케줄러가 제 주기에 실행됩니다([application.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/resources/application.yml#L26-L31)). | — |

본문 해시만 저장하는 방법도 검토했지만, 해시로는 다시 보낼 본문을 만들 수 없어 택하지 않았습니다([PR #685](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/685) 「To Reviewers」). 큐 대신 검토한 다른 방식(예: Kafka 이벤트로 예약)은 Issue · PR · ADR에 기록이 없습니다. 택배 예약 큐만 다룬 ADR도 없으며, 취소 큐 ADR([0026](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/decisions/0026-courier-cancel-queue-and-distance-judgment.md))이 예약 큐를 같은 원칙의 선례로 적고 있습니다.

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
        Q->>DB: 주문 배송지 조회
        alt 저장된 본문 없음 (첫 시도)
            Q->>DB: 판매자 기본 배송지로 본문 생성
            Q->>DB: [트랜잭션 2] booking_request에 암호화해 저장 후 커밋
        else 저장된 본문 있음 (재시도)
            Q->>Q: booking_request 복호화
        end
        Q->>K: POST /api/v1/shipments (Idempotency-Key = courierOrderNo, 같은 본문)
        alt 성공
            Q->>DB: [트랜잭션 3] BOOKED, 송장번호 · 예약 시각, booking_request 비움, 상태 이벤트
        else 일시적 실패 · 설정 문제
            Q->>DB: [트랜잭션 3] 아직 READY면 attempt_count 증가, 다음 시도 시각, last_error
        else 같은 거절 (400 · 409)
            Q->>DB: [트랜잭션 3] 아직 READY면 REVIEW_REQUIRED, last_error (재시도 멈춤)
        end
    end
```

- 확보 쿼리는 `status = 'READY'`이고 `next_attempt_at`이 비었거나 지난 행을 `next_attempt_at nulls first, id` 순으로 한 건 가져옵니다. 그래서 새 배송이 재시도를 기다리는 배송보다 먼저 확보됩니다. `REVIEW_REQUIRED`는 확보 대상이 아닙니다([`findNextBookable`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/infrastructure/repository/ShipmentRepository.java#L40-L50)).
- 보내는 쪽과 받는 쪽은 배송 방향으로 정합니다. 가는 길은 판매자 기본 배송지에서 주문 배송지로, 반품은 주문 배송지(구매자)에서 판매자 기본 배송지로 보냅니다([`bookingRequest`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L240-L253)). 이 본문은 첫 시도 때 한 번만 만듭니다.
- 예약에 성공하면 같은 트랜잭션에서 판매자 알림용 `ShipmentStatusChanged` 이벤트도 남겨 상태와 이벤트를 함께 커밋합니다([`bookClaimed`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L86-L123)).

## 5. 주요 구현 내용

### 5.1 배송 행 생성

판매자 수락 트랜잭션([`SellerOrderDecisionTransactions.accept`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/order/application/SellerOrderDecisionTransactions.java#L61-L70))이 `ShipmentService.createShipment`를 호출합니다. 이 메서드는 배송 행을 저장하고 택배 주문번호만 붙입니다. 반품 승인도 `createReturnShipment`로 같은 방식으로 처리합니다([ShipmentService.java#L46-L62](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L46-L62)).

```java
// ShipmentService.java L50-54
public void createShipment(Long sellerOrderId, List<String> productNames) {
    Shipment shipment = shipmentRepository.save(new Shipment(sellerOrderId, itemSummary(productNames)));
    shipment.assignCourierOrderNo(LocalDate.now());
    shipmentRepository.save(shipment);
}
```

### 5.2 확보 · 호출 · 저장

`ShipmentScheduler`가 10초마다 `bookReadyShipments`를 호출합니다([ShipmentScheduler.java#L18-L23](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/infrastructure/scheduler/ShipmentScheduler.java#L18-L23)). 이 메서드는 최대 20번 반복하며 배송을 한 건 확보하고 바로 예약합니다([ShipmentService.java#L64-L84](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L64-L84)).

```java
// ShipmentService.java L67-84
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

별도 큐 테이블을 두지 않고 `shipment` 행의 칸으로 큐 상태를 관리합니다.

| 칸 | 용도 | 마이그레이션 |
| --- | --- | --- |
| `next_attempt_at` | 큐가 다음에 확보할 수 있는 시각을 기록합니다. 비어 있으면 바로 확보하며, 임대와 재시도 대기에 함께 씁니다. | [V5](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/resources/db/migration/V5__add_shipment_booking_queue.sql#L1-L11) |
| `attempt_count` | 실패 횟수를 기록하고 다음 대기 시간을 정하는 데 씁니다. | V5 |
| `last_error` | 마지막 실패 원인(실패 종류 · 상태 번호 · 오류 코드, 최대 500자)을 기록합니다. | [V7](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/resources/db/migration/V7__add_shipment_cancel_queue.sql#L7-L8)(취소 큐와 함께 추가) |
| `booking_request` | 첫 시도 때 보낸 본문의 암호문입니다. 재시도는 이 값을 복호화해 보냅니다. | [V14](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/resources/db/migration/V14__add_shipment_booking_request.sql#L1-L7) |

인덱스는 `READY` 행만 담는 부분 인덱스 `idx_shipment_ready_next_attempt_at`입니다. 취소 큐도 같은 칸을 쓰지만, 한 배송은 `READY`(예약 큐)이거나 `CANCEL_PENDING`(취소 큐) 중 하나라 서로 겹치지 않습니다([Shipment.java#L55-L57](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/Shipment.java#L55-L57)). 상태 칸은 문자열이고 체크 제약이 없어 `REVIEW_REQUIRED`를 추가할 때 마이그레이션이 필요 없었습니다.

재시도 간격은 엔티티가 계산합니다. 예약 · 취소로 큐를 떠나면(`resetQueue`) 네 칸을 모두 비웁니다. 그래서 예약이 끝난 배송에는 판매자 주소 암호문이 남지 않습니다([Shipment.java#L111-L150](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/Shipment.java#L111-L150), [`resetQueue`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/Shipment.java#L189-L194)).

```java
// Shipment.java L22-23, L118-122, L147-150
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

`CourierClient.book`은 `Idempotency-Key: {courierOrderNo}` 헤더로 예약을 요청합니다. 실패하면 오류 응답 본문의 `code`까지 읽어 `CourierBookingFailure` 네 종류 중 하나를 붙인 `CourierBookingException`을 던집니다([CourierClient.java#L71-L109](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/infrastructure/courier/CourierClient.java#L71-L109), [CourierBookingFailure.java](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/infrastructure/courier/CourierBookingFailure.java)). 같은 409라도 오류 코드에 따라 처리가 갈리기 때문입니다.

```java
// CourierBookingFailure.java L14-26
static CourierBookingFailure of(int status, String code) {
    if (status == 409 && "ORDER_ALREADY_CANCELLED".equals(code)) {
        return ALREADY_CANCELLED;
    }
    if (status == 401 || status == 404) {
        return CONFIG_ERROR;
    }
    if (status == 400 || status == 409) {
        return PERMANENT;
    }
    // 5xx · 408 · 429와 그 밖에 계약에 없는 응답은 단정하지 않고 다시 시도한다
    return TEMPORARY;
}
```

큐는 이 종류로 다음 행동을 정합니다([`bookClaimed`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L86-L123), [`stopBooking`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L125-L148), [`logBookingFailure`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L188-L202)).

| 실패 종류 | 택배사 응답 | 로그 | 큐 동작 |
| --- | --- | --- | --- |
| `TEMPORARY` | 5xx · 408 · 429 · 시간 초과 · 연결 실패 · 본문 읽기 실패 | `warn` | `READY`로 두고 다시 시도합니다. |
| `CONFIG_ERROR` | 401 `UNAUTHORIZED` · 404 | `error` 「택배사 설정 확인 필요」 | `READY`로 두고 다시 시도합니다. 설정을 고치면 다음 시도에 성공합니다. |
| `PERMANENT` | 400(`INVALID_FIELD_ERROR` 등) · 409 `IDEMPOTENCY_KEY_REUSED` | `error` 「확인 필요로 멈춤」 | 최신 행이 `READY`면 `REVIEW_REQUIRED`로 바꾸고 다시 시도하지 않습니다. |
| `ALREADY_CANCELLED` | 409 `ORDER_ALREADY_CANCELLED` | 상태에 따라 | 최신 행이 `READY`면 `REVIEW_REQUIRED`, 이미 `CANCEL_PENDING`이면 그대로 둡니다(§6). |
| (택배사 밖의 오류) | 주문 정보 조회 실패 등 | `error` | `READY`로 두고 다시 시도합니다. |
| (판매자 기본 배송지 없음) | `SellerAddressUnavailableException` | `warn` | 예약을 보류하고 `READY`로 둡니다. 본문을 저장하지 않으므로 다음 시도에서 새로 만듭니다. |

`REVIEW_REQUIRED`는 `ShipmentStatus.publicName()`으로 화면 · 주문 모듈에 `READY`로 나갑니다([ShipmentStatus.java#L7-L26](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/ShipmentStatus.java#L7-L26)). 그래서 프론트와 주문 취소 검사를 바꾸지 않았고, 구매자가 취소하면 `CANCEL_PENDING`으로 넘어가 택배 취소 큐가 처리합니다.

### 5.5 첫 요청 본문 고정

첫 시도라면 본문을 만들어 `CourierBookingRequestCodec`으로 암호화하고, 짧은 트랜잭션으로 `booking_request`에 저장 · 커밋한 뒤 택배사를 부릅니다. 재시도라면 저장한 값을 복호화해 그대로 보냅니다([`bookClaimed`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L86-L123), [`pinBookingRequest`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L150-L164), [`Shipment.pinBookingRequest`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/Shipment.java#L124-L132)).

```java
// ShipmentService.java L93-103
CourierBookingRequest request;
if (shipment.getBookingRequest() != null) {
    // 재시도: 처음 보낸 본문 그대로 (#672). 그사이 판매자 배송지가 바뀌어도 같은 멱등 키에 같은 본문
    request = bookingRequestCodec.decode(shipment.getBookingRequest());
} else {
    request = bookingRequest(shipment, orderInfo);
    shipment = pinBookingRequest(shipment, request);
    if (shipment == null) {
        return; // 저장하는 사이 배송이 바뀜(취소 등) → 택배사를 부르지 않는다
    }
}
```

암호화는 market 전용 키(`custom.courier.booking-request-cipher`, 환경변수 `MARKET_BOOKING_REQUEST_KEY`, 키 버전 `b1`)로 합니다. 처음(#685)에는 판매자 배송지 키를 같이 썼는데, 이 키는 member도 받아 member가 예약 본문을 풀 수 있어 #689에서 나눴습니다. #689 배포 전에 판매자 배송지 키(`k1`)로 저장된 값은 한동안 그 키로도 읽었는데, 운영에 그런 값이 0건인 것을 확인하고(2026-11-27) 그 코드를 지웠습니다(#690). 지금은 market 전용 키로만 읽습니다. 키가 없으면 market이 시작하지 않고, 복호화에 실패하면 원문이 로그에 남지 않도록 원인 예외를 붙이지 않습니다([CourierBookingRequestCodec.java](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/infrastructure/courier/CourierBookingRequestCodec.java)).

### 5.6 오래 남은 배송 · 확인 필요 지표

큐가 일시적 실패는 포기하지 않으므로 실패를 건마다 알리지 않습니다. 대신 `StuckShipmentMetrics`가 게이지 `replant.shipment.stuck`(Prometheus 이름 `replant_shipment_stuck`)을 상태 라벨별로 노출합니다. DB를 읽지 못하면 0 대신 `NaN`을 반환해 알림이 잘못 꺼지지 않게 합니다([StuckShipmentMetrics.java#L13-L67](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/infrastructure/metrics/StuckShipmentMetrics.java#L13-L67)).

| 라벨 | 세는 것 | 언제부터 | 추가 |
| --- | --- | --- | --- |
| `status="READY"` | 예약 안 된 배송 | 만든 지 10분 뒤 | PR #505 |
| `status="CANCEL_PENDING"` | 택배사 취소 결과를 못 받은 배송 | 취소를 누른 지 10분 뒤 | PR #505 |
| `status="REVIEW_REQUIRED"` | 택배사가 거절해 멈춘 배송 | 바로 (큐가 더 시도하지 않아 기다려도 줄지 않음) | PR #684 |

Grafana 알림 「배송 예약 · 취소 지연」은 `max by (status) (replant_shipment_stuck) > 0`이라 새 라벨도 별도 알림으로 잡습니다. 요약 문구에 확인 필요 처리 문서 위치를 넣었습니다([rules.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/deploy/observability/grafana/provisioning/alerting/rules.yml)).

## 6. 예외 처리 및 엣지 케이스

확보와 저장 사이에 택배사를 호출하므로, 그 사이에 같은 배송이 다른 경로로 바뀔 수 있습니다. 배송 엔티티의 `@Version`으로 늦게 저장하는 쪽을 실패시키고, 실패한 쪽은 최신 행을 다시 읽어 처리합니다.

| 상황 | 처리 | 근거 |
| --- | --- | --- |
| 두 파드가 같은 순간 큐를 실행 | 잠긴 행은 `SKIP LOCKED`로 건너뛰고, 커밋 뒤에는 임대로 다시 확보하지 않습니다. | [`findNextBookable`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/infrastructure/repository/ShipmentRepository.java#L40-L50), 테스트 S-F07 |
| 택배사 호출 중 파드 종료 | 임대 30초가 지나면 다른 실행이 다시 확보해 같은 `courierOrderNo`와 저장된 본문으로 요청합니다. | [`lease`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/Shipment.java#L111-L115) (테스트 없음) |
| 첫 시도 시간 초과 뒤 판매자 배송지 변경 | 택배사에는 첫 본문이 저장됐을 수 있습니다. 재시도는 저장한 첫 본문을 보내므로 409 없이 같은 예약을 돌려받습니다. | [`pinBookingRequest`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L150-L164), 테스트 S-F15 |
| 본문 저장 중 배송이 바뀜(취소 등) | 저장이 `@Version`에 밀리면 택배사를 부르지 않고 끝냅니다. | [`pinBookingRequest`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L150-L164) |
| 예약 저장보다 택배사 웹훅이 먼저 반영됨 | 판매자가 집하점 2km 안이면 택배사가 예약 직후 `CANCEL_LOCKED` 웹훅을 보냅니다. 이때 상태는 유지하고 송장번호 · 예약 시각만 채운 뒤 판매자 알림용 `BOOKED` 이벤트를 발행합니다. | [`recoverBookingConflict`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L166-L186), [`fillMissedBooking`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/Shipment.java#L203-L218) |
| 예약 중 구매자가 취소(`CANCEL_PENDING`) | 예약 결과로 덮어쓰지 않습니다. 택배사에 생긴 예약은 택배 취소 큐가 주문번호로 취소합니다. | 같은 코드, [ADR 0026](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/decisions/0026-courier-cancel-queue-and-distance-judgment.md) |
| 예약 중 구매자가 취소해 택배사가 409 `ORDER_ALREADY_CANCELLED` | 배송은 이미 `CANCEL_PENDING`이라 그대로 두고 실패로도 기록하지 않습니다. 택배 취소 큐가 택배사에서 「취소됨」을 받아 `CANCELLED`로 맞춥니다. | [`stopBooking`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L125-L148), 테스트 S-F14 |
| market은 취소하지 않았는데(`READY`) 409 `ORDER_ALREADY_CANCELLED` | 배송만 `CANCELLED`로 바꾸면 주문 취소 · 환불이 따라오지 않으므로 `REVIEW_REQUIRED`로 멈춥니다. | 같은 코드, 테스트 S-F14 |
| 확인 필요 배송을 구매자가 취소 | `READY`처럼 `CANCEL_PENDING`으로 넘어갑니다. 택배사에 예약이 없으므로 취소 큐가 「취소됨」을 받습니다. | [`requestCancel`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/Shipment.java#L152-L166) |
| 충돌 복구 중 다시 충돌 | 이번 예약 알림은 보내지 않고 `warn` 로그를 남깁니다. 배송 상태는 웹훅이 반영합니다. | [ShipmentService.java#L182-L185](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L182-L185) |
| 실패 기록 전에 상태가 바뀜 | 최신 행이 아직 `READY`일 때만 실패 · 확인 필요를 기록합니다. | [`recordAttemptFailure`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L204-L214), [`stopBooking`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/application/ShipmentService.java#L125-L148) |
| 한 배송이 계속 실패 | 그 배송만 뒤로 미루거나 멈추고, 같은 실행에서 다른 배송을 이어서 예약합니다. | 테스트 「한 배송이 실패해도 다른 배송은 이어서 예약한다」 |
| 수락 트랜잭션 롤백 | 같은 트랜잭션이라 배송 행도 남지 않습니다. | 테스트 S-F01 |

## 7. 테스트 및 검증 결과

### 7.1 자동 테스트

`83db4572`(#685 머지)에서 배송 큐 관련 테스트 클래스 6개를 직접 실행했습니다(#689는 큐 코드를 바꾸지 않았습니다). 2026-11-27 로컬 Windows 11 환경에서 Docker(Testcontainers `SharedPostgres`, 기본 이미지 `postgres:17-alpine`)를 사용했고, `./gradlew :services:market:test --tests <클래스>` 결과 68건이 모두 통과했습니다(실패 0 · 건너뜀 0). 택배사 호출은 대부분 `@MockitoBean`으로 대신했고, `CourierClientTest`와 `ShipmentBookingRequestPinningIntegrationTest`는 가짜 HTTP 서버(WireMock)에 실제 `CourierClient`로 요청했습니다. 실제 404-express는 호출하지 않았습니다.

| 시나리오 | 환경·확인 방법 | 결과 | 근거 |
| --- | --- | --- | --- |
| 큐가 `READY`를 예약해 `BOOKED` · 송장번호를 저장하고 같은 멱등 키를 사용합니다. | Testcontainers PostgreSQL | 통과 | [ShipmentBookingQueueIntegrationTest#L102-L115](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L102-L115) |
| [S-F02] 실패하면 `READY`로 남고 10초 안에는 다시 호출하지 않습니다. | 〃 | 통과 | [#L117-L133](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L117-L133) |
| [S-F02] 시도 시각이 지나면 같은 키로 다시 예약하고 간격이 30초로 늘어납니다. | 〃 | 통과 | [#L135-L151](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L135-L151) |
| 판매자 주소를 읽지 못하면 `READY`로 남깁니다. | 〃 | 통과 | [#L153-L165](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L153-L165) |
| `CANCEL_LOCKED` 웹훅이 예약 저장보다 먼저 와도 송장번호 · 예약 시각을 채우고 `BOOKED` 알림을 보냅니다. | 〃 | 통과 | [#L167-L189](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L167-L189) |
| 한 배송이 거절돼도 다른 배송은 예약합니다. | 〃 | 통과 | [#L191-L204](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L191-L204) |
| [S-F13] 400 · 멱등 키 409면 `REVIEW_REQUIRED`로 멈추고 시각이 지나도 다시 부르지 않습니다. | 〃 | 통과 | [#L206-L223](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L206-L223) |
| 운영 SQL로 `READY`로 되돌리면 큐가 다시 예약합니다. | 〃 | 통과 | [#L225-L243](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L225-L243) |
| [S-F13] 설정 문제(401 · 404)는 `READY`로 다시 시도합니다. | 〃 | 통과 | [#L245-L257](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L245-L257) |
| [S-F14] `READY`인데 `ORDER_ALREADY_CANCELLED`면 확인 필요로 멈춥니다. | 〃 | 통과 | [#L259-L271](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L259-L271) |
| [S-F14] 예약 중 구매자가 취소해 `ORDER_ALREADY_CANCELLED`가 오면 `CANCEL_PENDING`을 유지하고, 택배 취소 큐가 `CANCELLED`로 맞춥니다. | 〃, 취소 큐 함께 실행 | 통과 | [#L273-L291](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L273-L291) |
| [S-F07] 인스턴스 A가 택배사를 기다리는 동안 B가 큐를 실행해도 같은 배송을 다시 확보하지 않습니다. | 〃, 스레드 2개와 래치 | 통과 | [#L293-L345](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingQueueIntegrationTest.java#L293-L345) |
| [S-F15] 첫 시도 시간 초과(택배사는 저장) → 판매자 배송지 변경 → 재시도에 첫 주소가 그대로 가서 409 없이 `BOOKED`, 저장 값은 평문이 아니고 예약 뒤 비웁니다. | Testcontainers PostgreSQL + WireMock(같은 키 · 다른 본문이면 409), 실제 `CourierClient` | 통과 | [ShipmentBookingRequestPinningIntegrationTest#L94-L129](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingRequestPinningIntegrationTest.java#L94-L129) |
| 첫 시도 전에는 본문을 저장하지 않고, 판매자 주소를 못 읽으면 저장 없이 다음에 다시 만듭니다. | 〃 | 통과 | [#L131-L141](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentBookingRequestPinningIntegrationTest.java#L131-L141) |
| [S-F08] 택배사가 3초 늦어도 수락 쪽 배송 생성은 1초 안에 끝나고, 예약은 큐가 완료합니다. | Testcontainers PostgreSQL | 통과 | [ShipmentCreateIntegrationTest#L117-L142](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentCreateIntegrationTest.java#L117-L142) |
| [S-F01] 수락이 커밋돼도 택배사를 호출하지 않고 `READY`만 남기며, 롤백되면 행을 남기지 않습니다. | 〃 | 통과 | [ShipmentCreateIntegrationTest#L79-L115](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/application/ShipmentCreateIntegrationTest.java#L79-L115) |
| 임대 30초, 재시도 10초 → 30초 → 1분 고정, 실패 원인 500자 제한, 성공 시 기록 초기화를 확인합니다. | 단위 테스트 | 통과 | [ShipmentTest#L168-L234](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/domain/ShipmentTest.java#L168-L234) |
| 확인 필요 전환 · 화면 이름 `READY`, 본문은 한 번만 저장하고 예약 · 취소 때 비움, 확인 필요 배송 취소를 확인합니다. | 단위 테스트 | 통과 | [ShipmentTest#L256-L300](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/domain/ShipmentTest.java#L256-L300) |
| 택배사 응답 10가지(500 · 503 · 408 · 429 · 401 · 404 · 400 두 종류 · 409 두 종류)와 JSON이 아닌 본문, 응답 5초 초과를 실패 종류로 나눕니다. | 단위 테스트(WireMock) | 통과 | [CourierClientTest#L71-L120](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/infrastructure/courier/CourierClientTest.java#L71-L120) |
| 예약 성공 때 `Idempotency-Key` · `X-Api-Key` 헤더를 보냅니다. | 〃 | 통과 | [CourierClientTest#L45-L68](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/infrastructure/courier/CourierClientTest.java#L45-L68) |
| 오래 남은 배송 수와 확인 필요 배송 수를 세고, DB 오류 때 `NaN`을 반환합니다. | Testcontainers PostgreSQL | 통과 | `StuckShipmentMetricsTest` |
| 본문을 market 전용 키(`v1.b1:`)로 암호화해 판매자 배송지 키로는 풀리지 않고, `k1` 값 · 깨진 값은 원문 없이 실패하며, 키가 비면 생성에 실패합니다. | 단위 테스트, #690 브랜치에서 market 전체 테스트와 함께 실행 | 통과 | [CourierBookingRequestCodecTest](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/test/java/com/justcommit/backend/market/shipment/infrastructure/courier/CourierBookingRequestCodecTest.java) |
| PR #684 · #685 · #689 · #690 CI | GitHub Actions `build` | 통과 | [PR #684](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/684) · [PR #685](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/685) · [PR #689](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/689) · [PR #690](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/690) 체크 |
| 운영에 옛 키(`k1`)로 저장된 본문이 남았는지 | 데이터 서버 `market_db` 읽기 전용 조회 | 0건 | 2026-11-27 `booking_request like 'v1.k1:%'` 0 (저장 본문 0 · `READY` 0 · `REVIEW_REQUIRED` 0) |
| #689 운영 배포 뒤 market이 새 키로 시작하는지 | 앱 서버 `kubectl rollout status` · 파드 로그 | 통과 | 2026-11-27 market 파드 2개 `Started MarketApplication`, 롤아웃 성공 |
| 운영 파드 2개에서 중복 예약이 없는지 | 운영 관찰 | 미실행 | 운영 DB · 로그를 대조한 기록이 없습니다. |
| 운영 Grafana에서 `REVIEW_REQUIRED` 알림이 울리는지 | 운영 관찰 | 미실행 | 배포 뒤 확인 기록이 없습니다. |

### 7.2 부하 측정 (참고)

세미 측정과 MSA 운영 측정은 같은 k6 시나리오와 판정 기준(p95 2초 또는 에러 5%)을 사용했습니다.

| 측정 | 조건 | 주문 · 결제 한계 | 근거 |
| --- | --- | --- | --- |
| 세미 모놀리스 | t3.medium 1대, 커넥션 풀 10, 택배 가짜 서버 | 5건/초(커넥션 풀 교착) | [PR #398](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/398) |
| MSA 운영 | 앱 서버 t3.large(K3s) + 데이터 서버 t3.medium | 10건/초(p95 198ms), 20건/초에서 앱 서버 CPU 100% | [PR #629](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/629) |

MSA 측정의 주문 시나리오([`perf/k6/order.js`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/perf/k6/order.js#L68-L71): 장바구니 담기 → 주문)는 배송을 만들지 않습니다. 정리 기준 커밋에서는 판매자 수락 때 배송을 만들기 때문입니다. 따라서 5건/초에서 10건/초로의 개선은 예약 큐만의 효과가 아니라 서비스 분리, 서버 구성, 배송 생성 시점 변경이 함께 반영된 결과입니다. 예약 큐 자체의 부하 측정은 실행하지 않았습니다.

## 8. 트러블슈팅

| 문제 | 원인 | 해결 | 근거 |
| --- | --- | --- | --- |
| 세미 주문 교착이 택배 지연 0초에서는 가끔만 재현됩니다. | 경쟁 구간이 짧아 풀 고갈이 확률적으로만 발생합니다. | 택배 가짜 서버에 1초 지연을 넣어 결정적으로 재현했습니다. 서버 JRE에 `jstack`이 없어 `SIGQUIT`으로 스레드 덤프를 남겼습니다. | [PR #398](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/398) 「To Reviewers」 |
| 처음 작성한 동시성 테스트가 임대 코드를 지워도 통과했습니다. | 두 스레드가 같은 지연으로 함께 진행해 경쟁 구간이 생기지 않았습니다. | 래치로 「A가 택배사를 기다리는 동안 B가 큐를 한 번 모두 실행한다」는 순서를 강제했고, 임대를 빼면 테스트가 실패하는 것을 확인했습니다. | [PR #478](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/478) 「To Reviewers」, 테스트 S-F07 |
| 응답이 5초를 넘는 테스트에서 시간 초과가 `ResourceAccessException`이 아니라 `RestClientException`(본문 읽기 실패)으로 왔습니다. | 상태 줄 · 헤더가 먼저 오고 본문을 읽다 시간이 초과되면 Spring `RestClient`가 다른 예외로 감쌉니다. 그대로였다면 분류 없이 새어 나갔습니다. | `book`에서 `RestClientException`도 잡아 `TEMPORARY`로 분류했습니다. | [PR #684](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/684) 「To Reviewers」, [CourierClient.java#L93-L98](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/infrastructure/courier/CourierClient.java#L93-L98) |
| 새 상태 `REVIEW_REQUIRED`를 그대로 내보내면 프론트 주문 목록이 「알 수 없음」이 되고 취소 버튼 조건에서 빠집니다. | 배송 상태가 문자열 그대로 주문 응답의 `shipmentStatus`로 나갑니다. | 모듈 경계에서 `publicName()`으로 `READY`로 내보내, 프론트 · 주문 모듈 수정 없이 취소도 받게 했습니다. | [ShipmentStatus.java#L7-L26](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/services/market/src/main/java/com/justcommit/backend/market/shipment/domain/ShipmentStatus.java#L7-L26) |
| WireMock에서 JSON 안의 문자열 값을 `matchingJsonPath(..., equalToJson("\"...\""))`로 비교하면 같은 값인데 맞지 않았습니다. | JSON 경로로 뽑은 값은 JSON 문서가 아니라 일반 문자열로 비교됩니다. | `equalTo("...")`로 비교했습니다. | [PR #685](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/685) 「To Reviewers」 |
| #689를 운영 키 생성보다 먼저 머지했습니다. 키가 없으면 새 market 파드가 시작하지 못합니다. | CD가 머지 즉시 새 이미지로 롤아웃하는데, 새 키는 앱 서버에서 `make-env.sh`를 실행해야 생깁니다(CD에서 실행하는 #665 전). | CD가 앞선 배포를 기다리는 사이 `make-env.sh`를 최신본으로 바꿔 실행하고 market을 재시작했습니다. market은 `maxUnavailable: 0`이라 그동안 옛 파드가 계속 응답했고, 새 파드 2개가 새 키로 시작했습니다. | [PR #689](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/689) 「To Reviewers」 |
| #684 위에 쌓은 #685가 #684 squash 머지 뒤 충돌했습니다. | squash 머지는 새 커밋 하나라, #685가 들고 있던 원래 커밋과 이어지지 않습니다. | develop을 병합하고, develop 대비 변경이 #672 변경과 같은지 비교해 확인했습니다. squash 머지 레포에서는 PR을 쌓지 않고 아래 PR 머지 뒤 새로 따는 편이 안전합니다. | [PR #685](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/685) |

## 9. 한계 및 개선 사항

2026-11-27 기준 상태입니다.

| 한계 | 현재 동작 | 개선 계획 |
| --- | --- | --- |
| 설정 오류 때 큐 계속 호출 | API 키 · 주소 설정이 틀리면(401 · 404) 모든 예약이 같이 실패하는데, 고치기 전까지 1분마다 택배사를 호출합니다. `error` 로그와 10분 `READY` 지연 알림으로만 드러납니다. | [#670](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/670) 범위 밖(Should): 설정 오류 때 큐 일시 정지 |
| 확인 필요 처리가 수동 | 관리 API 없이 운영자가 원인을 확인하고 SQL로 `READY`로 되돌립니다. 구매자 · 판매자 화면에는 「픽업 대기」로 보여 멈춘 것을 모릅니다. | 처리 순서는 [확인 필요 배송 처리](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/infra/shipment-review-runbook.md)에 둡니다. 관리 화면은 계획 없음 |
| 예약 지연 | 수락 뒤 최대 한 주기(10초)는 예약 전이고, 실패가 이어지면 1분 간격으로 시도합니다. | 설계상 허용합니다(§3). |
| 큐 자체의 부하 측정 없음 | §7.2를 참고합니다. | — |

## 10. 참고 자료

- 설계: [스케줄러 표](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/reference/schedulers.md) · [resilience](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/conventions/resilience.md) · [market 서비스 카드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/services/market.md) · [확인 필요 배송 처리](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/infra/shipment-review-runbook.md) · [관측 「알림 규칙」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/infra/observability.md)
- ADR: [0011 서킷 브레이커 미사용](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/decisions/0011-no-circuit-breaker.md) · [0013 판매자 수락 후 배송](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/decisions/0013-shipment-after-seller-accept.md) · [0014 market 파드 2개](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/decisions/0014-gateway-market-k3s-two-pods.md) · [0026 택배 취소 큐](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/34519184bff5e5b235977c5e12aa73b43423e332/docs/decisions/0026-courier-cancel-queue-and-distance-judgment.md)
- 측정: [세미 측정 PR #398](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/398) · [MSA 운영 측정 PR #629](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/629)
- 구현 커밋: [`aa508bb`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/aa508bb963bd7f655f1dc9636eca1feb221286fd)(PR #478 스쿼시 머지) · [`6ef1f275`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/6ef1f2752332b451204053cf39d867fe8cf06c4e)(PR #684) · [`83db4572`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/83db4572411a81b8be2fa3bab42013646c6bd9c1)(PR #685) · [`d8f4cdb6`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/d8f4cdb690ae3e7155e89b007d35649fc190cd57)(PR #689) · [`34519184`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/34519184bff5e5b235977c5e12aa73b43423e332)(PR #690)
