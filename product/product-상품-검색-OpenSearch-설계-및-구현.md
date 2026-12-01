> **담당 범위:** 설계 · 구현 · 테스트
>
> **대상 서비스·모듈:** `services/product` (`product.search`, `product.messaging.ProductSearchIndexListener`)
>
> **관련 Issue·PR:** #483(Feature) · [#541](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/541)(#485 색인) · [#547](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/547)(#486 검색 전환) · [#557](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/557)(#487 오타 · 재색인) · [#587](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/587)(#574 무응답 대응) · [#695](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/695)(#563 비동기 재색인 · 서버 간 잠금) · [#700](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/700)(#637 정합성 점검 배치)
>
> **정리 기준:** [`2392eb4e`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf) (develop, 2026-11-29). 정합성 점검(#700)은 [`19e98bcc`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/19e98bcc472d82351095e74b0d629e96903b40ae) (develop, 2026-12-01)
>
> **정리 기준일:** 2026.12.01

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
| 무중단 재색인을 비동기(202 + 작업 조회)로, 작업 기록 · 서버 간 잠금 · 멈춘 작업 정리 | #695 |
| 매일 04시 DB와 검색 문서 버전을 비교해 빠진 · 옛 문서를 고치는 정합성 점검 배치 | #700 |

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
| 재색인은 202로 바로 응답하고 별도 실행자에서 (#695) | 상품이 많으면 요청 시간이 Gateway 응답 제한을 넘습니다. 진행은 작업 조회로 봅니다 | 요청 스레드에서 끝까지 실행 |
| 서버 간 잠금은 작업 행 + 부분 유니크 인덱스(`finished_at is null`) | 끝나지 않은 작업 행이 하나뿐이라 다른 서버의 요청은 INSERT에서 409가 됩니다. 잠금을 쥔 동안 DB 연결을 잡지 않습니다 | Postgres advisory lock: 세션 잠금이라 작업 내내 연결 하나를 잡아야 합니다 |
| 멈춘 작업은 하트비트 2분으로 판단 | 배치마다 · 단계마다 갱신하고, 끊기면 다음 요청 · 정리 스케줄러가 조건부 UPDATE로 실패 처리해 잠금을 풉니다 | 잠금 만료 시간만 두기 |
| 새 인덱스 이름에 작업 ID (`products_v{n+1}_j{작업 ID}`) | 멈춘 작업의 인덱스를 정리해 번호가 다시 비어도 이름은 작업마다 달라, 늦게 깨어난 실행의 쓰기가 새 작업 인덱스에 섞이지 않습니다 (리뷰 반영) | 가장 큰 번호 +1만 쓰기 |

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

요청은 작업 행(`QUEUED`)만 남기고 `202` + `Location: …/searchIndex/jobs/{jobId}`로 바로 응답합니다. 실제 재색인은 별도 실행자(스레드 1개)에서 돌고, 단계 · 처리 수 · 하트비트를 작업 행에 남깁니다.

```mermaid
flowchart LR
    R["요청"] --> Q["작업 행 QUEUED<br/>(끝나지 않은 행은 하나만, 아니면 409)"] --> A["products_v(n+1)_j(작업 ID) 생성<br/>(alias 없이)"]
    A --> B["DB 전체 bulk · refresh<br/>FILLING"]
    B -- 실패 --> X[새 인덱스 삭제 · 중단]
    B --> K{"작업이 아직<br/>실패 처리 전?"}
    K -- 아니오 --> Z[alias를 옮기지 않고 멈춤]
    K -- 예 --> D["alias 이동<br/>SWITCHING_ALIAS"] --> E["따라잡기 전체 색인<br/>CATCHING_UP"]
    E -- 실패 있음 --> Y["옛 인덱스 남김<br/>previousDeleted=false"]
    E --> F["옛 인덱스 삭제<br/>CLEANING_UP → COMPLETED"]
```

### 정합성 점검 (매일 04시, #637)

이벤트 색인이 DLT로 빠졌거나 Outbox 발행을 포기하면 문서가 DB와 어긋난 채 남습니다. 이를 매일 한 번 찾아 고칩니다. 작업 행 · 잠금은 재색인과 같은 것을 써서, 재색인 · 전체 색인이 돌고 있으면 이번 회차는 건너뜁니다.

```mermaid
flowchart LR
    S["스케줄러 04시<br/>(회차 = scheduled_for)"] --> J{"작업 행 등록<br/>다른 색인 작업 · 같은 회차 있음?"}
    J -- 예 --> N[이번 회차 건너뜀]
    J -- 아니오 --> A["DB 상품 500개씩 읽기<br/>+ 같은 id 문서 버전 mget 1번"]
    A --> B{"문서 없음 · 옛 버전?"} -- 예 --> R[다시 색인]
    A --> C{"삭제 상품인데 문서 있음?"} -- 예 --> D[문서 삭제]
    A --> E["문서를 id 순서로 훑기<br/>DB에 행 없는 문서 삭제 (정상이면 0)"]
    R & D & E --> M["고친 상품 id 경고 로그 · 지표<br/>못 고친 건 있으면 FAILED"]
```

맞는 문서는 쓰지 않고, 고치는 쓰기도 외부 버전이라 점검과 이벤트 색인이 겹쳐도 옛 값이 새 값을 덮지 않습니다.

하트비트가 2분 넘게 끊긴 작업은 다음 요청 · 정리 스케줄러(1분)가 `FAILED`로 바꿉니다. `FILLING`에서 멈췄으면 새 인덱스도 지우고, `SWITCHING_ALIAS`부터는 실행이 깨어나 alias를 옮겼을 수 있어 지우지 않습니다.

## 5. 주요 구현 내용

| 내용 | 코드 |
|---|---|
| 색인 리스너 (상품 ID만 읽음) | [`ProductSearchIndexListener.java#L21-L39`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/services/product/src/main/java/com/justcommit/backend/product/messaging/ProductSearchIndexListener.java#L21-L39) |
| DB에서 읽어 저장 · 삭제 | [`ProductIndexService.java#L45-L63`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/services/product/src/main/java/com/justcommit/backend/product/search/application/ProductIndexService.java#L45-L63) |
| 외부 버전 · `require_alias` 쓰기 | [`OpenSearchProductIndex.java#L43-L69`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/services/product/src/main/java/com/justcommit/backend/product/search/infrastructure/OpenSearchProductIndex.java#L43-L69) |
| 무중단 재색인 | [`ProductIndexService.java#L79-L139`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/services/product/src/main/java/com/justcommit/backend/product/search/application/ProductIndexService.java#L79-L139) |
| 재색인 요청 · 작업 행으로 잠금 | [`SearchIndexJobService.java#L72-L85`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/services/product/src/main/java/com/justcommit/backend/product/search/application/SearchIndexJobService.java#L72-L85), [`V15__create_search_index_job.sql#L29`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/services/product/src/main/resources/db/migration/V15__create_search_index_job.sql#L29) |
| 실행 · 시작 단계 오류 기록 | [`SearchIndexJobService.java#L137-L159`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/services/product/src/main/java/com/justcommit/backend/product/search/application/SearchIndexJobService.java#L137-L159) |
| 멈춘 작업 정리 · 새 인덱스 삭제 (`FILLING`만) | [`SearchIndexJobService.java#L112-L127`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/services/product/src/main/java/com/justcommit/backend/product/search/application/SearchIndexJobService.java#L112-L127), [`#L161-L177`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/services/product/src/main/java/com/justcommit/backend/product/search/application/SearchIndexJobService.java#L161-L177) |
| 진행 기록 · 실패 처리된 실행 멈추기 | [`SearchIndexJobTracker.java#L79-L133`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/services/product/src/main/java/com/justcommit/backend/product/search/application/SearchIndexJobTracker.java#L79-L133) |
| 작업 ID를 붙인 새 인덱스 이름 | [`ProductIndexAdmin.java#L64-L72`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/services/product/src/main/java/com/justcommit/backend/product/search/infrastructure/ProductIndexAdmin.java#L64-L72) |
| 분석기 · 하위 필드 · `strict` 매핑 | [`products.json#L24-L55`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/services/product/src/main/resources/opensearch/products.json#L24-L55) |
| 가중치 · 오타 상수 | [`OpenSearchProductSearch.java#L62-L68`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/services/product/src/main/java/com/justcommit/backend/product/search/infrastructure/OpenSearchProductSearch.java#L62-L68) |
| 검색 쿼리 (`should` 13개) | [`OpenSearchProductSearch.java#L185-L198`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/services/product/src/main/java/com/justcommit/backend/product/search/infrastructure/OpenSearchProductSearch.java#L185-L198) |
| 분기 · LIKE 대체 | [`ProductSearchService.java#L63-L91`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/services/product/src/main/java/com/justcommit/backend/product/search/application/ProductSearchService.java#L63-L91) |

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

정합성 점검(#637)은 아래 코드입니다.

| 내용 | 코드 |
|---|---|
| 정합성 점검 (버전 비교 · 고치기 · 고아 문서) | [`ProductIndexService.java#L150-L247`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/search/application/ProductIndexService.java#L150-L247) (#700 기준 커밋) |
| 정합성 점검 스케줄 · 회차 중복 막기 | [`SearchIndexConsistencyScheduler.java#L38-L49`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/search/application/SearchIndexConsistencyScheduler.java#L38-L49) · [`SearchIndexJobService.java#L97-L110`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/search/application/SearchIndexJobService.java#L97-L110) (#700 기준 커밋) |

## 6. 예외 처리 및 엣지 케이스

| 상황 | 처리 |
|---|---|
| 같은 이벤트가 두 번 올 때 | 문서 ID = 상품 ID, DB 최신 값으로 덮어써 결과가 같습니다 |
| 전체 색인이 옛 버전을 늦게 쓸 때 | 외부 버전 409 → 건너뜁니다 (성공으로 봅니다) |
| 삭제 뒤 옛 버전 쓰기가 늦게 올 때 | 외부 버전 삭제 표시(tombstone)가 잠시 남아 막힙니다 |
| OpenSearch가 늦게 떠서 alias가 없을 때 | `require_alias`로 쓰기 실패 → 소비 재시도(1 · 2 · 4초) → `product.events.v1.DLT`, 전체 색인으로 맞춥니다 |
| 색인 중 OpenSearch 장애 | 상품 저장은 Outbox까지라 등록 · 수정 API는 성공, 색인만 늦어집니다 |
| 검색 중 OpenSearch 장애 | 경고 로그(검색어 원문 대신 길이만)를 남기고 DB `LIKE`(제목 · 품종명, 최신순)로 대체합니다 |
| 전체 색인 · 재색인 동시 요청 | 서버가 여럿이어도 끝나지 않은 작업 행은 하나뿐이라, 나머지는 409 `SEARCH_INDEXING_IN_PROGRESS`를 받습니다 |
| 실행 서버가 죽어 하트비트가 끊길 때 | 2분 뒤 다음 요청 · 정리 스케줄러가 `FAILED`로 바꿔 잠금을 풉니다. 여러 서버가 동시에 돌아도 조건부 UPDATE에 성공한 한 곳만 처리합니다 |
| 실패 처리된 뒤 실행이 늦게 깨어날 때 | 다음 진행 기록(배치 · 단계 전환)에서 멈춥니다. alias 이동 바로 앞에도 한 번 확인해, 실패 처리된 작업은 alias를 옮기지 않습니다 (리뷰 반영) |
| alias 이동 직전(`SWITCHING_ALIAS`)에 멈춘 작업 | 새 인덱스를 지우지 않고 실패 이유에 「alias가 가리키는 쪽을 확인해 안 쓰는 인덱스를 직접 지움」을 남깁니다 (지우면 방금 옮긴 인덱스가 사라질 수 있음) |
| 시작 단계(상품 수 세기 · 시작 기록) DB 오류 | `QUEUED`로 남기지 않고 바로 `FAILED`로 기록해 다음 요청이 막히지 않습니다 (리뷰 반영) |
| 정합성 점검 회차가 두 파드에서 동시에 깰 때 | 예정 실행 시각 `scheduled_for` 부분 유니크(`uk_search_index_job_scheduled`, Flyway `V17`)로 한 파드만 등록하고, 늦게 깬 쪽은 409로 건너뜁니다 |
| 점검 중 고치지 못한 문서 | 작업을 `FAILED`로 남기고, 고친 · 못 고친 수를 `product_search_consistency_documents_total{result}`로 셉니다 |
| 상품 DB를 비우고 다시 시작 | 남은 문서의 버전이 더 커서 건너뜁니다. 인덱스(`products_v*`)도 지운 뒤 앱을 다시 띄웁니다 |

## 7. 테스트 및 검증 결과

| 시나리오 | 환경·확인 방법 | 결과 | 근거 |
|---|---|---|---|
| "몬 스테라" 관련도순 · "몬스테러" 오타 허용 · 검수 중 · 숨김 · 삭제 제외 · 필터 · 가격 정렬 · 판매자 상점 · 깊은 페이지 · 응답 없음 대체 · 동시에 몰릴 때 0.2초 뒤 대체 · 재색인 중에도 검색 응답 | `ProductSearchIntegrationTest` (Testcontainers PostgreSQL + OpenSearch), 기준 커밋 로컬 실행 | 통과 (12개) | `./gradlew :services:product:test`, 2026-11-29 |
| 연결 거부 · 연결 시간 초과는 2번, 읽기 시간 초과 · 풀 대기 초과는 1번 시도, 상한이 차면 0.2초 뒤 대체 | `OpenSearchProductSearchTest`, 기준 커밋 로컬 | 통과 (6개) | 위와 같습니다 |
| 색인 · 삭제 · 전체 색인 · 재색인 실패 시 중단 · alias 이동 직전 확인 | `ProductIndexServiceTest`, `ProductSearchIndexListenerTest` | 통과 (9개 · 6개) | 위와 같습니다 |
| 작업 기록 · 서버 두 대 동시 요청 409 · 멈춘 작업 정리(`FILLING` · `SWITCHING_ALIAS` · alias 이동 뒤) · 시작 오류 기록 | `SearchIndexJobServiceTest` (Testcontainers PostgreSQL, 서버 두 대 흉내) | 통과 (12개) | 위와 같습니다 |
| 정합성 점검: 빠진 · 옛 문서 다시 색인, 삭제 상품 · 고아 문서 삭제, 맞는 문서 쓰지 않음, 같은 회차 한 번만, 다른 작업 중이면 건너뜀 | `ProductIndexServiceTest` · `SearchIndexJobServiceTest` · `ProductSearchIntegrationTest` (#700 기준 커밋 로컬) | 통과 (10 · 17 · 14개) | `./gradlew :services:product:test`, 2026-12-01 |
| 작업 ID를 붙인 새 인덱스 이름 | `ProductIndexAdminTest` | 통과 (4개) | 위와 같습니다 |
| 숨김 → 검색 제외 → 해제 → 다시 노출 (S-C02) | `ProductSearchIndexScenarioTest` | 통과 (6개) | 위와 같습니다 |
| PR 머지 시점 CI | GitHub Actions `build` · `JUnit Test Report` | 통과 | #541 · #547 · #557 · #587 · #695 checks |
| 상품 10만 개 검색 p95, 80 rps 검색 중 재색인 | 로컬 k6, [[product-상품-검색-LIKE에서-OpenSearch로-전환]] | 관찰값: p95 18ms(40 rps) · 재색인 중 오류 0 | [`perf/README.md`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/perf/README.md) |
| 운영 검색 단계별 p50 · p95 (#634) | 운영 Prometheus | 관찰값: 상품 키워드 검색 p50 11 · p95 33ms, 가장 느린 단계 `opensearch` 22ms (2026-11-25, 599건) | [`perf/search-chatbot.md`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/2392eb4ecf90c6dd36fabd50c234d3b9ff2f93cf/perf/search-chatbot.md) (#693) |

기준 커밋 전체 결과: product 530개 중 529개 통과 · 1개 건너뜀(실측용 `LiveReviewCalibrationTest`, 키 · 사진 필요) · 실패 0 (#695 · #696을 합친 상태에서 로컬 실행). `19e98bcc`(#700 포함): product 572개 중 569개 통과 · 3개 건너뜀(실측용) · 실패 0 (2026-12-01).

## 8. 트러블슈팅

- [[product-트러블슈팅-OpenSearch-무응답-시-검색-요청-멈춤]] — 연결은 되고 응답이 없을 때 `LIKE` 대체가 동작하지 않던 문제 (#587)

## 9. 한계 및 개선 사항

| 한계 | 후속 |
|---|---|
| 재색인은 비동기가 됐지만 여전히 DB 전체를 두 번(채우기 · 따라잡기) 읽습니다 | 상품이 많아지면 따라잡기를 변경분만 반영하도록 바꿉니다 |
| alias 이동 직전에 멈춘 작업은 새 · 옛 인덱스 중 하나가 남습니다 | 실패 이유의 안내대로 직접 지웁니다 |
| 배포로 서버를 내리면 실행 중이던 재색인은 2분 뒤 실패로 정리됩니다 | 배포 전에 작업 조회로 진행 중인 작업이 없는지 봅니다 |
| 정합성 점검은 상품 버전으로만 비교해, 품종명 · 별칭 · 학명만 바뀐 경우는 찾지 못합니다 | 그때는 무중단 재색인으로 맞춥니다 |
| 점검 결과 Slack 알림(#638)은 없습니다 | 작업 조회 · 로그 · 지표로 확인 (Sprint 4에서 제외) |
| `LIKE` 대체에는 관련도 · 오타 · 한국어 분석이 없습니다 | 장애 중 품질 저하를 감수합니다 |
| 동시 검색 상한 20을 넘는 순간 부하에는 `LIKE` 결과가 나갑니다 | 바꾸려면 `custom.search.opensearch.max-connections` 한 값만 고칩니다 |

## 10. 참고 자료

- [검색 · 추천 흐름](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/flows/search-recommend.md)
- [ADR 0005](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0005-opensearch-pgvector-external-embedding.md)
- [장애 대응 값 (resilience)](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/conventions/resilience.md)
- [[product-이벤트와-트랜잭션-설계]]
