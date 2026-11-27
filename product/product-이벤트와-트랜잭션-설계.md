> **담당 범위:** 설계 · 구현 · 테스트
>
> **대상 서비스·모듈:** `services/product` (`ProductEventPublisher`, `ImageReviewService`, `ProductSearchService`), 공통 `common/common-messaging-outbox`
>
> **관련 Issue·PR:** #293(상품 버전 · payload) · #338(product 이벤트) · [#451](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/451)(검수 트랜잭션 분리) · [#541](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/541) · [#547](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/547)
>
> **정리 기준:** [`0b25d9e4`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/0b25d9e4246a0eab7e27c0d3f20802858729b579) (develop, 2026-11-27)
>
> **정리 기준일:** 2026.11.27

## 목차

1. [도입 배경과 범위](#1-도입-배경과-범위)
2. [설계와 서비스 경계](#2-설계와-서비스-경계)
3. [처리 흐름과 전환 절차](#3-처리-흐름과-전환-절차)
4. [검증 및 남은 작업](#4-검증-및-남은-작업)
5. [참고 자료](#5-참고-자료)

---

## 1. 도입 배경과 범위

세미 프로젝트(모놀리스)에서 MSA로 나누면서 product는 상품 변경을 다른 서비스(ai · notification)와 자기 검색 색인에 알려야 했고, 외부 API(OpenAI · Haiku · OpenSearch)를 부르는 일이 늘었습니다.

| 세미의 제약 | 이 문서의 결정 |
|---|---|
| 커밋 후 바로 Kafka로 보내 그 사이에 앱이 죽으면 이벤트가 사라집니다 | 모든 이벤트를 Outbox로 |
| 이벤트가 중복 · 순서가 바뀌면 오래된 값이 최신 값을 덮을 수 있습니다 | 상품 `version`으로 순서 판단 |
| 수 초 걸리는 외부 호출을 트랜잭션 안에서 하면 DB 연결을 붙잡습니다 | 외부 호출은 트랜잭션 밖 |
| 판매 완료 · 해제를 REST로 지휘하면 호출하는 쪽에 재시도 스케줄러가 필요합니다 | 예약만 REST, 나머지는 이벤트 |

## 2. 설계와 서비스 경계

### 2-1. 모든 이벤트는 Outbox ([ADR 0002](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0002-outbox-all-events-no-inbox.md))

| 결정 | 이유 | 검토한 대안 |
|---|---|---|
| 상품 행과 `OUTBOX_EVENT` 행을 한 트랜잭션에 | 롤백되면 둘 다 사라지고 커밋되면 둘 다 남습니다 | — |
| 커밋 후 바로 발행 + 재전송 스케줄러 | 평소에는 지연 없이 보내고, 실패분은 스케줄러가 다시 보냅니다 | — |
| 알림용 이벤트도 Outbox | 경로를 하나로 통일 (`common-messaging-outbox`) | 알림은 바로 발행: 경로가 둘이 되고 유실될 수 있습니다 |
| Inbox 표를 두지 않음 | 받는 쪽이 업무 키로 멱등 처리합니다 | Inbox 표: 서비스마다 표 · 정리 작업이 늘어납니다 |

### 2-2. 순서 · 중복은 상품 버전으로 ([ADR 0021](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0021-product-event-payload-ai-snapshot.md))

| 결정 | 내용 |
|---|---|
| 상품 `version` | 상품 행을 바꾸는 모든 UPDATE에서 1씩 올립니다. 엔티티 수정은 `@PreUpdate`가, 일괄 UPDATE는 쿼리가 직접 올립니다 (`@PreUpdate`는 일괄 UPDATE에서 돌지 않음) |
| JPA `@Version`을 쓰지 않음 | 낙관적 잠금 실패(예외)가 새로 생기기 때문. 상품 변경은 행 잠금으로 줄을 세웁니다 (코드 주석) |
| Kafka Key = `productId` | 같은 상품의 이벤트는 한 파티션에 순서대로 쌓입니다 |
| 받는 쪽 | OpenSearch는 외부 버전으로, ai 스냅샷은 `productVersion`이 저장된 값보다 클 때만 반영합니다 |
| 봉투 `occurredAt` | 로그용, 순서 판단에 쓰지 않습니다 |

### 2-3. ai는 product를 부르지 않음 (ADR 0021 · [0031](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0031-chatbot-rag-product-document-payload-v3.md))

| 결정 | 이유 | 검토한 대안 |
|---|---|---|
| 상품 이벤트 payload에 품종 · 판매자 · 상태 · 숨김 · 버전(v2), 챗봇용 제목 · 가격 · 설명 · 키우기 메모 · 크기(v3) | ai가 자기 스냅샷만으로 추천 · 챗봇을 처리합니다 | ai가 이벤트마다 product를 조회 (ADR 0021 배경) |
| 스냅샷은 모든 상태 저장 | 최근 구매 상품(`SOLD_OUT`)도 품종으로 바꿔야 합니다 | — |

### 2-4. 예약만 REST, 나머지는 이벤트 ([ADR 0016](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0016-product-sale-events-from-market.md))

| 호출 | 방식 | 이유 |
|---|---|---|
| market → product 예약 | 내부 REST | 주문을 만들려면 예약 성공과 가격 변경(409 `PRICE_CHANGED`)을 바로 알아야 합니다 |
| 판매 완료 · 결제 전 해제 · 판매 재개 | `market.<이름>.v1` 이벤트 | 결과를 기다릴 필요가 없고, Outbox · 재시도 · DLT 공통 방식을 씁니다. 대안(REST + market 재시도 스케줄러)은 늦게 커밋된 예약을 막을 수 없습니다 |
| 처리 기준 | `orderId` | 다른 주문이 잡은 상품은 건드리지 않습니다. 바뀐 행이 0건이어도 정상으로 봅니다 |

### 2-5. 외부 호출은 트랜잭션 밖 (`TransactionTemplate`)

| 사용처 | 방식 |
|---|---|
| 사진 검수 | 트랜잭션 1(검수할 상품 읽기) → 외부 호출(Moderation · Haiku) → 트랜잭션 2(조건부 UPDATE) |
| 상품 검색 | OpenSearch를 기다리는 동안 DB 연결을 잡지 않고, DB 재조회 부분만 읽기 전용 트랜잭션으로 묶습니다 |
| 색인 | 색인 서비스 전체를 트랜잭션으로 묶지 않습니다 (#541) |

`@Transactional`은 메서드 경계 단위라 중간의 외부 호출만 빼기 어렵습니다. `TransactionTemplate`으로 트랜잭션 구간을 코드에서 직접 정했습니다. 사진 검수의 선택 이유를 적은 별도 결정 기록은 없고, 위 내용은 코드와 PR 설명 기준입니다.

## 3. 처리 흐름과 전환 절차

```mermaid
sequenceDiagram
    participant S as ProductService
    participant DB as PostgreSQL
    participant R as OutboxRelay
    participant SC as OutboxScheduler
    participant K as Kafka
    S->>DB: 상품 UPDATE (version +1)
    S->>DB: OUTBOX_EVENT INSERT (같은 트랜잭션, MANDATORY)
    Note over S,DB: 커밋
    S->>R: afterCommit → 바로 발행
    R->>K: product.events.v1 (Key = productId)
    SC->>DB: 10초마다 발행 못 한 행
    SC->>K: 다시 발행
```

```mermaid
sequenceDiagram
    participant L as 검수 리스너
    participant DB as PostgreSQL
    participant X as OpenAI · Haiku
    L->>DB: 트랜잭션 1 — 검수할 상품 읽기
    Note over L,DB: 커밋, 연결 반납
    L->>X: 외부 호출 (수 초, DB 연결 없음)
    L->>DB: 트랜잭션 2 — 검수 버전 · 상태 조건 UPDATE (0건이면 STALE)
```

| 코드 | 위치 |
|---|---|
| Outbox 저장 · 커밋 후 발행 (트랜잭션 밖이면 예외) | [`OutboxPublisher.java#L36-L58`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/OutboxPublisher.java#L36-L58) |
| 재전송 스케줄러 (10초) | [`OutboxScheduler.java#L46-L47`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/OutboxScheduler.java#L46-L47) |
| product 발행 입구 (`Propagation.MANDATORY`) | [`ProductEventPublisher.java#L23-L51`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/product/application/ProductEventPublisher.java#L23-L51) |
| 상품 `version` · `@Version`을 쓰지 않는 이유 | [`Product.java#L93-L96`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/product/domain/Product.java#L93-L96) |
| 일괄 UPDATE도 `version + 1` 규칙 | [`ProductRepository.java#L19`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/product/infrastructure/ProductRepository.java#L19) |
| 검수 트랜잭션 분리 | [`ImageReviewService.java#L167-L174`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/review/application/ImageReviewService.java#L167-L174) |
| 검색 읽기 전용 `TransactionTemplate` | [`ProductSearchService.java#L51-L60`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/search/application/ProductSearchService.java#L51-L60) |

```java
// OutboxPublisher: 트랜잭션 밖에서 부르면 저장과 발행이 따로 놀아 유실 · 유령 이벤트 → 바로 막음
if (!TransactionSynchronizationManager.isActualTransactionActive()) {
    throw new IllegalStateException("Outbox 발행은 업무 트랜잭션(@Transactional) 안에서 해야 합니다: …");
}
entityManager.persist(outboxEvent);
TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
    @Override
    public void afterCommit() {   // 커밋이 성공한 뒤에만 (롤백되면 호출되지 않음)
        relay.publishAfterCommit(outboxEvent);
    }
});
```

## 4. 검증 및 남은 작업

| 시나리오 | 환경·확인 방법 | 결과 | 근거 |
|---|---|---|---|
| 예약 · 판매 완료 · 예약 해제 · 판매자 탈퇴 뒤 Outbox payload에 새 `status` · 올라간 상품 버전, 예약 · 검수 반영이 롤백되면 Outbox 행도 남지 않음 | [`ProductOutboxIntegrationTest`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/test/java/com/justcommit/backend/product/product/application/ProductOutboxIntegrationTest.java) (Testcontainers), 기준 커밋 로컬 | 통과 (9개) | `./gradlew :services:product:test`, 2026-11-27 |
| 등록 0, 수정 · 검수 반영 · 숨김 · 예약 · 해제 · 판매 완료 · 판매 재개 · 탈퇴 정리마다 버전 +1 | `ProductVersionIntegrationTest` | 통과 (2개) | 위와 같습니다 |
| 검수 중 수정하면 결과를 버리기(`STALE`) | `ImageReviewServiceIntegrationTest`, 기준 커밋 로컬 | 통과 (30개 중 포함) | `./gradlew :services:product:test`, 2026-11-27 |
| 색인 외부 버전 · 중복 이벤트 | `ProductIndexServiceTest` · `ProductSearchIndexListenerTest` | 통과 | 위와 같습니다 |
| ai 스냅샷: 거꾸로 · 섞어서 · 중복으로 받아도 최신 버전만 남기기 | `ProductSnapshotIntegrationTest` | 통과 (9개) | `./gradlew :services:ai:test`, 2026-11-27 |

| 남은 작업 | 상태 |
|---|---|
| 「전체 상품 이벤트 재발행」 운영 API (ai DB를 잃었을 때 재구축) | ⬜ 미구현 (#293 뒤 별도 Task) |

## 5. 참고 자료

- [이벤트 규칙](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/conventions/events.md) · [Kafka 토픽 표](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/reference/kafka-topics.md)
- [ADR 0002](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0002-outbox-all-events-no-inbox.md) · [ADR 0016](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0016-product-sale-events-from-market.md) · [ADR 0017 블로킹 재시도 · DLT](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0017-blocking-retry-dlt.md) · [ADR 0021](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0021-product-event-payload-ai-snapshot.md)
- [[product-상품-검색-OpenSearch-설계-및-구현]] · [[product-상품-사진-자동-검수-설계-및-구현]]
