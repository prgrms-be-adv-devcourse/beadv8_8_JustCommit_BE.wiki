> **담당 범위:** 설계 · 구현 · 테스트
>
> **대상 서비스·모듈:** `services/product` (`product.search`, `product.messaging.ProductSearchIndexListener`)
>
> **관련 Issue·PR:** #483(Feature) · [#541](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/541)(#485 색인) · [#547](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/547)(#486 검색 전환) · [#557](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/557)(#487 오타 · 재색인) · [#587](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/587)(#574 무응답 대응)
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

세미 프로젝트의 상품 키워드 검색은 DB `LIKE '%검색어%'`였습니다. 인덱스를 타지 못해 상품이 늘수록 느려지고, 띄어쓰기 · 오타 · 한글/영문 이름이 다르면 찾지 못했습니다. 킥오프 필수 요건에도 검색 엔진이 있어 OpenSearch로 바꿨습니다.

| 작업 | PR |
|---|---|
| 상품 이벤트로 OpenSearch 색인, 관리자 전체 색인 API | #541 |
| `GET /api/v1/products` 키워드 검색을 OpenSearch로, 장애 시 DB `LIKE`로 대체 | #547 |
| 오타 허용 · 설명 검색 · alias 무중단 재색인 API | #557 |
| 응답 없는 OpenSearch에서도 대체가 동작하도록 연결 풀 · 동시 검색 상한 | #587 → [[product-트러블슈팅-OpenSearch-무응답-시-검색-요청-멈춤]] |

전환 전후 성능은 [[product-상품-검색-LIKE에서-OpenSearch로-전환]]에 있습니다.

## 2. 요구사항 및 정책

| 항목 | 규칙 |
|---|---|
| 검색 대상 | `ACTIVE` · `PAYMENT_PENDING` · `SOLD_OUT`이면서 숨김이 아닌 상품 (`onSale=true`면 `ACTIVE`만) |
| 찾는 곳 · 가중치 | 제목 3 > 품종명 · 별칭 · 학명 2 > 설명 1 |
| 정규화 | 띄어쓰기 · 기호 · 대소문자 무시 ("몬 스테라" → 몬스테라). 한글 ↔ 영문은 별칭 · 학명 필드로 찾습니다 |
| 오타 허용 | 1 ~ 2글자 정확히, 3 ~ 5글자 1글자, 6글자 이상 2글자 차이 (`AUTO:3,6`). 오타로 맞으면 가중치 절반. 설명은 오타 허용 안 합니다 |
| 정렬 · 페이지 | 관련도(기본) · 최신 · 가격 낮은순 · 높은순, 기본 20 · 최대 50 |
| DB로 가는 경우 | 키워드가 없거나 판매자 상점(`sellerId`) 조회 |
| 범위 밖 | 사진 검색 · 초성 검색 · 자동완성 |

원본 → [검색 · 추천 흐름 「검색 색인」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/flows/search-recommend.md#검색-색인)

## 3. 설계 및 기술적 의사결정

핵심 판단은 상품 저장과 검색을 떼어 놓는 것이었습니다. 원본은 PostgreSQL에 두고, OpenSearch는 상품 이벤트로 채우는 복사본으로 두었습니다. 그래서 OpenSearch가 멈추거나 느려져도 상품 저장과 다른 API는 영향을 받지 않고, 검색만 DB `LIKE`로 낮춰 응답합니다.

검색 품질(띄어쓰기 · 오타 · 한글/영문 이름)은 매핑과 쿼리로 해결했습니다. 매핑을 바꿀 때는 alias를 옮기는 방식으로 검색을 멈추지 않게 했습니다.

| 결정 | 이유 | 검토한 대안 |
|---|---|---|
| 검색은 OpenSearch | 킥오프 필수 요건이고, Elasticsearch는 라이선스 · 메모리 부담이 있습니다 | Elasticsearch ([ADR 0005](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0005-opensearch-pgvector-external-embedding.md)) |
| 색인은 이벤트(`product.events.v1`)로 | 저장할 때 직접 색인하면 OpenSearch 장애가 상품 저장 실패로 번집니다 | 저장할 때 직접 색인 (ADR 0005) |
| 리스너는 상품 ID만 쓰고 DB에서 다시 읽기 | 중복 · 순서가 바뀐 이벤트도 결과가 같습니다 | payload 값으로 색인 |
| 외부 버전(`version_type=external`) = 상품 `version` | 전체 색인과 이벤트 색인이 겹쳐도 옛 값이 새 값을 덮지 않습니다 | — |
| OpenSearch에서는 ID · 개수만, 화면 값은 DB에서 | 응답 형식이 DB 조회와 같고, 색인 지연 중 숨김 · 상태가 바뀐 상품을 한 번 더 거릅니다 | 문서 값을 그대로 응답 |
| 판매자 상점은 DB 조회 | 시안에 상점 안 검색창이 없고, 판매 완료 개수가 정확해야 합니다. 매핑에 판매자를 넣지 않아 재색인이 필요 없었습니다 (#547) | 문서에 `sellerId` 색인 |
| 오타는 `.word` 하위 필드에서 | nori가 모르는 단어를 다르게 자릅니다("몬스테러" → 몬스 + 테러). 그래서 공백으로만 자른 필드에서 비교합니다 (#557) | 본 필드에 `fuzziness` |
| alias `products` → `products_v{n}` | 매핑을 바꿀 때 새 인덱스를 채운 뒤 alias만 옮겨 검색을 멈추지 않습니다 | 인덱스를 지우고 다시 만들기 |

트레이드오프: 색인은 비동기라 반영까지 몇 초 걸릴 수 있습니다. 대신 상품 저장은 OpenSearch 상태와 관계없이 성공합니다.

## 4. 아키텍처 및 처리 흐름

### 색인

```mermaid
sequenceDiagram
    participant S as 판매자
    participant P as product API
    participant DB as PostgreSQL
    participant K as Kafka
    participant L as ProductSearchIndexListener
    participant OS as OpenSearch
    S->>P: 상품 등록 · 수정 · 숨김 · 삭제
    P->>DB: 상품 행 + OUTBOX_EVENT (같은 트랜잭션)
    P->>K: product.events.v1 (커밋 후)
    K->>L: ProductRegistered · ProductUpdated · ProductStatusChanged
    L->>DB: 최신 상품 · 품종명 · 별칭 · 학명
    alt DELETED
        L->>OS: 문서 삭제 (외부 버전)
    else 그 밖의 상태
        L->>OS: 문서 덮어쓰기 (문서 ID = 상품 ID, 외부 버전, require_alias)
    end
```

`ProductApproved` · `ProductRejected`는 알림용이라 건너뜁니다. 상태는 함께 나가는 `ProductStatusChanged`로 반영됩니다.

### 검색

```mermaid
flowchart TD
    A["GET /api/v1/products"] --> B{"keyword 있음<br/>그리고 sellerId 없음?"}
    B -- 아니오 --> DB1[DB 조회]
    B -- 예 --> C{"동시 검색 자리<br/>(20개, 0.2초 대기)"}
    C -- 없음 --> F[DB LIKE 대체]
    C -- 있음 --> D[OpenSearch 검색]
    D -- "연결 실패" --> D2[1번 더] -- 실패 --> F
    D -- "읽기 시간 초과 · 오류 응답 · 풀 대기 초과" --> F
    D -- 성공 --> E[상품 ID · 개수] --> DB2[DB에서 화면 값 재조회]
```

### 무중단 재색인 (`POST /api/v1/admin/products/searchIndex/rebuilds`)

```mermaid
flowchart LR
    A["products_v(n+1) 생성<br/>(alias 없이)"] --> B[DB 전체 bulk]
    B -- 실패 --> X[새 인덱스 삭제 · 중단]
    B --> C[refresh] --> D[alias 이동] --> E[따라잡기 전체 색인]
    E -- 실패 있음 --> Y["옛 인덱스 남김<br/>previousDeleted=false"]
    E --> F[옛 인덱스 삭제]
```

## 5. 주요 구현 내용

| 내용 | 코드 |
|---|---|
| 색인 리스너 (상품 ID만 읽음) | [`ProductSearchIndexListener.java#L21-L39`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/messaging/ProductSearchIndexListener.java#L21-L39) |
| DB에서 읽어 저장 · 삭제 | [`ProductIndexService.java#L49-L70`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/search/application/ProductIndexService.java#L49-L70) |
| 외부 버전 · `require_alias` 쓰기 | [`OpenSearchProductIndex.java#L43-L69`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/search/infrastructure/OpenSearchProductIndex.java#L43-L69) |
| 무중단 재색인 | [`ProductIndexService.java#L96-L139`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/search/application/ProductIndexService.java#L96-L139) |
| 분석기 · 하위 필드 · `strict` 매핑 | [`products.json#L24-L55`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/resources/opensearch/products.json#L24-L55) |
| 가중치 · 오타 상수 | [`OpenSearchProductSearch.java#L62-L68`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/search/infrastructure/OpenSearchProductSearch.java#L62-L68) |
| 검색 쿼리 (`should` 13개) | [`OpenSearchProductSearch.java#L185-L198`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/search/infrastructure/OpenSearchProductSearch.java#L185-L198) |
| 분기 · LIKE 대체 | [`ProductSearchService.java#L63-L91`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/search/application/ProductSearchService.java#L63-L91) |

검색 쿼리의 핵심은 같은 필드를 세 번(본 필드 · `.compact` · `.word` 오타) 묻고 점수를 합치는 것입니다.

```java
List<Query> should = List.of(
        match("title", keyword, TITLE_BOOST),
        match("title.compact", keyword, TITLE_BOOST),
        // … 품종명 · 별칭 · 학명도 같은 모양, SPECIES_BOOST
        match("description", keyword, DESCRIPTION_BOOST),
        typo("title.word", keyword, TITLE_BOOST),   // fuzziness AUTO:3,6, 가중치 × 0.5
        // … 품종명 · 별칭 · 학명 .word
);
```

외부 버전 쓰기는 저장된 버전보다 클 때만 반영되고, 같거나 작으면 409를 성공으로 봅니다.

```java
client.index(request -> request
        .index(ProductIndexInitializer.ALIAS)       // alias products
        .id(String.valueOf(document.productId()))
        .document(document)
        .versionType(VersionType.External)
        .version(version)                           // 상품 version
        .requireAlias(true));                       // alias가 없으면 실패 (매핑 없는 인덱스 자동 생성 방지)
```

## 6. 예외 처리 및 엣지 케이스

| 상황 | 처리 |
|---|---|
| 같은 이벤트가 두 번 올 때 | 문서 ID = 상품 ID, DB 최신 값으로 덮어써 결과가 같습니다 |
| 전체 색인이 옛 버전을 늦게 쓸 때 | 외부 버전 409 → 건너뜁니다 (성공으로 봅니다) |
| 삭제 뒤 옛 버전 쓰기가 늦게 올 때 | 외부 버전 삭제 표시(tombstone)가 잠시 남아 막힙니다 |
| OpenSearch가 늦게 떠서 alias가 없을 때 | `require_alias`로 쓰기 실패 → 소비 재시도(1 · 2 · 4초) → `product.events.v1.DLT`, 전체 색인으로 맞춥니다 |
| 색인 중 OpenSearch 장애 | 상품 저장은 Outbox까지라 등록 · 수정 API는 성공, 색인만 늦어집니다 |
| 검색 중 OpenSearch 장애 | 경고 로그(검색어 원문 대신 길이만)를 남기고 DB `LIKE`(제목 · 품종명, 최신순)로 대체합니다 |
| 전체 색인 · 재색인 동시 요청 | 한 서버 안에서 하나만 실행하고, 진행 중이면 409 `SEARCH_INDEXING_IN_PROGRESS`를 줍니다 |
| 상품 DB를 비우고 다시 시작 | 남은 문서의 버전이 더 커서 건너뜁니다. 인덱스(`products_v*`)도 지운 뒤 앱을 다시 띄웁니다 |

## 7. 테스트 및 검증 결과

| 시나리오 | 환경·확인 방법 | 결과 | 근거 |
|---|---|---|---|
| "몬 스테라" 관련도순 · "몬스테러" 오타 허용 · 검수 중 · 숨김 · 삭제 제외 · 필터 · 가격 정렬 · 판매자 상점 · 깊은 페이지 · 응답 없음 대체 · 동시에 몰릴 때 0.2초 뒤 대체 · 재색인 중에도 검색 응답 | `ProductSearchIntegrationTest` (Testcontainers PostgreSQL + OpenSearch), 기준 커밋 로컬 실행 | 통과 (10개) | `./gradlew :services:product:test`, 2026-11-27 |
| 연결 거부 · 연결 시간 초과는 2번, 읽기 시간 초과 · 풀 대기 초과는 1번 시도, 상한이 차면 0.2초 뒤 대체 | `OpenSearchProductSearchTest`, 기준 커밋 로컬 | 통과 (6개) | 위와 같습니다 |
| 색인 · 삭제 · 전체 색인 · 재색인 실패 시 중단 | `ProductIndexServiceTest`, `ProductSearchIndexListenerTest` | 통과 (7개 · 6개) | 위와 같습니다 |
| 숨김 → 검색 제외 → 해제 → 다시 노출 (S-C02) | `ProductSearchIndexScenarioTest` | 통과 (6개) | 위와 같습니다 |
| PR 머지 시점 CI | GitHub Actions `build` · `JUnit Test Report` | 통과 | #541 · #547 · #557 · #587 checks |
| 상품 10만 개 검색 p95, 80 rps 검색 중 재색인 | 로컬 k6, [[product-상품-검색-LIKE에서-OpenSearch로-전환]] | 관찰값: p95 18ms(40 rps) · 재색인 중 오류 0 | [`perf/README.md`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/perf/README.md) |
| 운영 검색 단계별 p50 · p95 (#634) | 운영 Prometheus | 미실행 (지표 · 스크립트만 머지, 측정은 이슈 진행 중) | [#649](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/649) |

기준 커밋 전체 결과: product 484개 중 483개 통과 · 1개 건너뜀(실측용 `LiveReviewCalibrationTest`, 키 · 사진 필요) · 실패 0.

## 8. 트러블슈팅

- [[product-트러블슈팅-OpenSearch-무응답-시-검색-요청-멈춤]] — 연결은 되고 응답이 없을 때 `LIKE` 대체가 동작하지 않던 문제 (#587)

## 9. 한계 및 개선 사항

| 한계 | 후속 |
|---|---|
| 재색인이 동기 실행이라 DB 전체를 두 번 읽습니다 | 상품이 많아지면 비동기 · 변경분 반영을 검토합니다 (문서에 기록) |
| 서버가 여럿이면 다른 서버의 전체 색인과 재색인이 겹치는 것을 막지 못합니다 | 운영 절차: 재색인 중에는 전체 색인을 부르지 않습니다 |
| `LIKE` 대체에는 관련도 · 오타 · 한국어 분석이 없습니다 | 장애 중 품질 저하를 감수합니다 |
| 동시 검색 상한 20을 넘는 순간 부하에는 `LIKE` 결과가 나갑니다 | 바꾸려면 `custom.search.opensearch.max-connections` 한 값만 고칩니다 |

## 10. 참고 자료

- [검색 · 추천 흐름](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/flows/search-recommend.md)
- [ADR 0005](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0005-opensearch-pgvector-external-embedding.md)
- [장애 대응 값 (resilience)](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/conventions/resilience.md)
- [[product-이벤트와-트랜잭션-설계]]
