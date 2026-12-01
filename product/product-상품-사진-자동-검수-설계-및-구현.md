> **담당 범위:** 설계 · 구현 · 테스트
>
> **대상 서비스·모듈:** `services/product` (`product.review`, `product.messaging.ProductReviewListener`, `product.image`), 외부 OpenAI Moderation · Claude Haiku · Pl@ntNet
>
> **관련 Issue·PR:** #340(Feature) · [#451](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/451)(#343 자동 검수) · [#458](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/458)(#343 실판매 실측 반영) · [#471](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/471)(#344 관리자 확인 · 기한) · [#473](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/473)(#467 이의 신청 · 재검수 2회) · [#597](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/597)(#594 7.5MB · 4xx) · [#703](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/703)(#619 재처리 테스트) · [#705](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/705)(#677 · #704 관리자 확인 줄이기)
>
> **정리 기준:** [`19e98bcc`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/19e98bcc472d82351095e74b0d629e96903b40ae) (develop, 2026-12-01)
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

replant는 개인이 키운 식물을 파는 C2C 마켓입니다. 국내법(야생생물법 멸종위기 Ⅰ · Ⅱ급, 마약류관리법, 생물다양성법 생태계교란 생물)으로 팔 수 없는 식물이 있고, 씨앗 · 삽수 · 구근처럼 심지 않은 형태도 팔지 않습니다. 모든 등록을 사람이 볼 수 없으므로 엔진이 먼저 판정하고, 애매한 것만 관리자가 봅니다.

| 작업 | PR |
|---|---|
| Moderation(유해) + Haiku(식물 식별) 자동 검수, 판정, 엔진 오류 재처리 | #451 |
| 실판매 사진 실측으로 판정 규칙 3개 조정 | #458 |
| 관리자 확인 API, 24시간 기한 자동 반려 | #471 |
| 이의 신청, 재검수 2회, 판매자 검수 기록 조회, 기한 초과 재요청 | #473 |
| 업로드 7.5MB 제한, 외부 API 4xx는 재처리하지 않기 | #597 → [[product-트러블슈팅-큰-사진의-검수-실패]] |
| 엔진 오류 재처리 테스트 보강 (사진 읽기 실패 · 검수 시간 상한) | #703 |
| 관리자 확인 줄이기: 2 · 3순위 후보 일치, 천남성과 일치, Pl@ntNet 2차 확인 (정상 상품 관리자 확인 34% → 15.1%) | #705 → [[product-사진-검수-관리자-확인-비율-줄이기-실험]] |

## 2. 요구사항 및 정책

| 항목 | 규칙 |
|---|---|
| 검수 시점 | 등록 · 사진 수정 때 비동기로 검수합니다. 상품은 `REVIEW_PENDING`이 되고 검수 버전(`review_version`)이 1 오릅니다 |
| 판매 중 상품의 글만 수정 | 사진 검수 없이 글 Moderation · 금지어 대조만 합니다. 판매는 유지하고, 걸리면 `REJECTED`, 관리자 확인이면 `REVIEW_PENDING`이 됩니다 |
| 외부 API 장애 | 자동 통과 · 자동 반려는 하지 않습니다. 5분 간격으로 최대 3회 재처리한 뒤 관리자 확인으로 넘깁니다 |
| 관리자 확인 기한 | 12시간 「지연」 표시 · 관리자 알림, 24시간 `REVIEW_EXPIRED` 자동 반려 (자동 승인 없음) |
| 재검수 · 이의 신청 | 재검수는 2회까지, 자동 반려는 수정 없이 이의 신청을 1회(메모 200자) 할 수 있습니다 |
| 비용 보호 | 판매자당 검수 중 동시 5개 · 하루 등록 20건 · 하루 사진 검수 30회, 최근 7일 반려 5건 이상이면 외부 API 없이 관리자 확인 |
| 사진 | JPEG · PNG · WebP, 7.5MB(7,864,320B) 이하, 1 ~ 10장 |

원본 → [사진 검수 흐름](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/flows/image-review.md), [product 정책](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/services/product.md#정책)

## 3. 설계 및 기술적 의사결정

기준은 외부 AI가 틀리거나 멈춰도 금지 상품이 팔리지 않게 하는 것이었습니다. 그래서 엔진은 확실한 경우에만 자동으로 통과 · 반려하고, 애매한 경우와 장애는 모두 관리자 확인으로 보냅니다.

기준값과 예외 규칙은 실판매 사진 실측(#458)으로 정했습니다. 정상 상품을 잘못 반려하는 비율을 줄이되, 금지 · 위장 상품은 어떤 규칙에서도 통과하지 않는지를 확인했습니다. 그 뒤 관리자 확인 비율을 줄이는 실험(#677 · #704)으로 품종 불일치 예외 3개를 더했습니다. 실험 과정과 버린 규칙 → [[product-사진-검수-관리자-확인-비율-줄이기-실험]]

| 결정 | 이유 | 검토한 대안 |
|---|---|---|
| 유해 검사 OpenAI Moderation(`omni-moderation-latest`), 식물 식별 Claude Haiku | AWS 승인이 필요 없고, Haiku가 식물 여부 · 판매 형태 · 품종 후보 3개를 한 번에 줍니다 | Rekognition + Plant.id(ADR 0009: AWS 허용 목록 밖 · 크레딧 · 판매 형태 판별 없음), 로컬 LLM(메모리 부족) → [ADR 0012](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0012-review-moderation-haiku.md) |
| 금지 품종은 `banned_species`로 따로 | 품종 목록(판매 가능 215종)과 섞이지 않게 하고, 법령 학명을 속 · 종 · 변종 단위로 대조합니다 | — |
| 비동기(Kafka `product.review.v1`) | 외부 호출이 수 초라 등록 API를 붙잡지 않습니다 | — |
| 외부 호출은 트랜잭션 밖 | 읽기 트랜잭션 → 외부 호출 → 조건부 UPDATE 트랜잭션. 호출 중 DB 연결을 잡지 않습니다 | — → [[product-이벤트와-트랜잭션-설계]] |
| 기준값 0.3 · 0.7 유지 | Haiku 5.5 확신도가 0.8 · 0.85 · 0.93에 몰려 0.7을 옮겨도 금지 · 합법을 가를 수 없습니다 (#458) | 기준값 조정 |
| 같은 속 금지 후보는 관리자 확인 (#458) | 덴드로비움 ↔ 석곡, 아비스 ↔ 파초일엽은 사진으로 가르기 어렵습니다. 정상 상품 잘못 반려가 49 → 32건으로 줄었습니다 | 그대로 반려하고 이의 신청으로 풀기 |
| 2 · 3순위 후보(확신도 0.1 이상)에 판매자 품종이 있으면 일치 (#677) | Haiku가 무늬종 몬스테라를 「스킨답서스 1순위 · 몬스테라 2순위」로 답합니다. 0.1 미만은 습관처럼 붙인 후보라 뺐습니다. 정상 관리자 확인 30% → 27% | 품종 불일치 → 판매자가 다시 고르기 (남은 불일치는 판매자가 맞는 경우라 효과 0) |
| 판매자 품종과 1순위가 둘 다 천남성과면 일치 (#704) | 같은 과에서 헷갈린 25건. 금지 목록에 천남성과 속이 없어 위장 신규 통과 0. 27% → 19.9% | 같은 과 전체 (난초과 위장 3건 통과), 반복 속 조합 (다른 사진으로 확인 못 함) |
| 그래도 불일치면 Pl@ntNet 2차 확인 1회 (#704) | 1순위 속 = 판매자 속이면 통과. 판매자 속에 금지 종이 있으면 상위 5개 금지 종 없음 · 종까지 일치. 19.9% → 15.1%, 위장 신규 통과 0 → [ADR 0034](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0034-review-species-mismatch-second-opinion.md) (🟨 제안) | Plant.id (위장에 금지 종을 내지 않아 금지 종 조건을 못 씀 · 크레딧), 속 일치만 (위장 4건 통과) |
| 재검수 1회 → 2회 | 실측에서 정상 상품 9%가 잘못 반려됐습니다. 1회 제한은 삭제 후 재등록으로 우회돼 막는 효과도 작습니다. 추가 비용은 한 상품에 약 2원입니다 | 1회 유지 |

## 4. 아키텍처 및 처리 흐름

```mermaid
sequenceDiagram
    participant SL as 판매자
    participant PR as product
    participant K as Kafka
    participant OM as OpenAI Moderation
    participant HK as Claude Haiku
    participant PN as Pl@ntNet
    SL->>PR: 상품 등록 · 사진 수정
    PR->>PR: REVIEW_PENDING · review_version +1 · IMAGE_REVIEW(REQUESTED) · Outbox
    PR->>K: ProductReviewRequested (product.review.v1)
    K->>PR: ProductReviewListener
    PR->>PR: 트랜잭션 1: IMAGE_REVIEW가 REQUESTED이고 버전이 같은지 확인
    PR->>OM: 사진마다 · 제목 · 설명 (한 장이라도 유해면 멈춤)
    PR->>HK: 사진 → 식물 여부 · 판매 형태 · 후보 3개 (유해면 부르지 않음)
    PR->>PR: ReviewJudge 판정
    PR-->>PN: 품종 불일치일 때만: 같은 사진 → 후보 5개 (SecondOpinionJudge)
    PR->>PR: 트랜잭션 2: 버전 · 상태 조건 UPDATE (0건이면 STALE)
    PR->>K: ProductStatusChanged · ProductApproved / ProductRejected
```

판정은 위에서부터 처음 맞는 줄에서 정해집니다.

| 순서 | 상황 | 결과 |
|---|---|---|
| 1 · 2 | 사진 · 글이 유해 | 반려 `HARMFUL_IMAGE` · `INAPPROPRIATE_TEXT` |
| 3 · 4 | 식물이 아님 · 씨앗 · 삽수 · 구근 | 반려 `NOT_PLANT` · `PROHIBITED_FORM` |
| 5 | 1순위 금지 품종 확신도 0.7 이상 (판매자 품종과 다른 속) | 반려 `BANNED_SPECIES` |
| 6 | 제목 · 설명에 금지어 | 반려 `BANNED_SPECIES` |
| 7 | 금지 의심(1순위 0.7 미만 · 같은 속 · 2 · 3순위 0.1 이상) · 관리자 확인 단어 | 관리자 확인 |
| 8 | 판매자가 「기타」 품종 선택 | 관리자 확인 |
| 9 | 후보 없음 · 1순위 0.3 미만 | 관리자 확인 |
| 10 | 품종 일치(속까지): 1순위, 2 · 3순위 확신도 0.1 이상, 판매자 · 1순위 둘 다 천남성과 | 통과 `ACTIVE` |
| 11 | 품종 불일치인데 Pl@ntNet 2차 확인이 판매자 품종을 지지 | 통과 `ACTIVE` |
| 11 | 품종 불일치 (2차 확인 실패 · 키 없음 포함) | 관리자 확인 `SPECIES_MISMATCH` |
| 12 | 외부 API 오류 · 해석 불가 | 재처리 또는 관리자 확인 |

## 5. 주요 구현 내용

| 내용 | 코드 |
|---|---|
| 판정 순서 · 기준값 | [`ReviewJudge.java#L17-L98`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/domain/ReviewJudge.java#L17-L98) |
| 2 · 3순위 후보 · 천남성과 일치 | [`ReviewJudge.java#L136-L156`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/domain/ReviewJudge.java#L136-L156) |
| 같은 속 예외 | [`ReviewJudge.java#L158-L167`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/domain/ReviewJudge.java#L158-L167) |
| 속 동의어 Sansevieria = Dracaena | [`SpeciesMatcher.java#L16-L17`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/domain/SpeciesMatcher.java#L16-L17) |
| Pl@ntNet 2차 확인 판정 | [`SecondOpinionJudge.java#L27-L50`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/domain/SecondOpinionJudge.java#L27-L50) |
| 품종 불일치일 때만 2차 확인 | [`ImageReviewService.java#L260-L268`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/application/ImageReviewService.java#L260-L268) · [`#L372-L390`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/application/ImageReviewService.java#L372-L390) |
| 트랜잭션 1 → 외부 호출 → 트랜잭션 2, `STALE` | [`ImageReviewService.java#L130`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/application/ImageReviewService.java#L130) · [`#L288-L320`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/application/ImageReviewService.java#L288-L320) |
| 재처리 간격 · 멈춘 요청 30분 · 검수 시간 상한 2분 | [`ImageReviewService.java#L60-L71`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/application/ImageReviewService.java#L60-L71) |
| Haiku 4xx는 재처리하지 않기 | [`HaikuPlantIdentifier.java#L35`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/infrastructure/HaikuPlantIdentifier.java#L35) · [`#L72-L75`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/infrastructure/HaikuPlantIdentifier.java#L72-L75) |
| Pl@ntNet 호출 | [`PlantNetClient.java#L74-L110`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/infrastructure/PlantNetClient.java#L74-L110) |
| 업로드 7.5MB | [`ProductImageService.java#L23`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/image/application/ProductImageService.java#L23) |

결과 반영은 「그사이 상품이 바뀌지 않았을 때만」입니다.

```java
// 상태가 그대로인 경우도 같은 조건으로 UPDATE해 버전이 그대로인지 확인
if (productRepository.applyReviewResult(target.productId(), target.reviewVersion(), from, to) == 0) {
    review.markStale();   // 외부 호출 사이에 판매자가 수정 · 삭제 · 예약 → 결과를 버림
    return;
}
```

## 6. 예외 처리 및 엣지 케이스

| 상황 | 처리 |
|---|---|
| 같은 검수 요청이 두 번 올 때 | `IMAGE_REVIEW`가 기대한 상태(`REQUESTED`)가 아니면 건너뜁니다 |
| 검수 중 판매자가 수정 · 삭제 | 조건부 UPDATE가 0건이라 `STALE`로 두고, 새 검수 버전이 따로 진행됩니다 |
| 외부 API 5xx · 408 · 429 · 시간 초과 · 해석 불가 | `ENGINE_ERROR`, 5분마다 같은 검수 버전으로 최대 3회 (횟수 · 하루 제한에 세지 않음) |
| 외부 API 4xx(408 · 429 제외) · 키 없음 | 재처리 0회로 바로 관리자 확인, `ERROR` 로그 (모든 상품에 걸릴 수 있는 설정 오류를 알아채려고) |
| Pl@ntNet 키 없음 · 오류 · 하루 한도(429) · 검수 시간 상한 뒤 응답 | 2차 확인 결과를 쓰지 않고 관리자 확인 그대로. 주 엔진은 답했으므로 엔진 오류 재처리는 하지 않습니다 |
| 결과 반영 중 DB 오류로 메시지가 DLT로 갈 때 | 30분 넘게 `REQUESTED`인 건을 재처리 스케줄러가 맡습니다 |
| 두 관리자가 동시에 처리 | 검수 기록 행을 잠가 한 명씩 처리하고, 늦은 쪽은 409 `REVIEW_ALREADY_PROCESSED`를 받습니다 |
| 관리자 처리 전에 판매자가 수정 | 409 `REVIEW_OUTDATED` |
| 24시간이 지났을 때 | `REVIEW_EXPIRED` 자동 반려. 판매자 잘못이 아니라 재검수 · 등록 제한에 세지 않고 같은 내용으로 재요청 가능 |

## 7. 테스트 및 검증 결과

| 시나리오 | 환경·확인 방법 | 결과 | 근거 |
|---|---|---|---|
| 판정 순서 · 같은 속 예외 · 2 · 3순위 0.1 · 천남성과 | `ReviewJudgeTest`, 기준 커밋 로컬 | 통과 (39개) | `./gradlew :services:product:test`, 2026-12-01 |
| Pl@ntNet 2차 확인 판정 (속 일치 · 금지 종 · 종 일치) · 응답 해석 · 404 · webp | `SecondOpinionJudgeTest` · `PlantNetClientTest` | 통과 (8개 · 6개) | 위와 같습니다 |
| 속 동의어 · 한글 이름 일치 | `SpeciesMatcherTest` | 통과 (5개) | 위와 같습니다 |
| 등록 → 검수 → 반영, `STALE`, 엔진 오류 재처리, 4xx 재처리 안 함, 멈춘 요청, 사진 읽기 실패 · 시간 상한 재처리, 2차 확인 통과 · 실패 | `ImageReviewServiceIntegrationTest` (Testcontainers) | 통과 (38개) | 위와 같습니다 |
| 관리자 통과 · 반려 · 동시 처리 · 기한 | `AdminImageReviewServiceIntegrationTest` | 통과 (21개) | 위와 같습니다 |
| 이의 신청 · 재검수 횟수 · 판매자 검수 기록 | `SellerImageReviewServiceIntegrationTest` | 통과 (15개) | 위와 같습니다 |
| Haiku · Moderation 응답 해석, 400 → 재처리 안 함, 5xx → 재처리 | `HaikuPlantIdentifierTest` · `OpenAiModerationClientTest` | 통과 (6개 · 8개) | 위와 같습니다 |
| 7.5MB 경계 (정확히 7.5MB 허용, 1B 넘으면 400) | `ProductImageServiceTest` | 통과 (7개) | 위와 같습니다 |
| product 전체 | 같은 실행 | 572개 중 569 통과 · 3 건너뜀 (아래 실측 테스트 3개) · 실패 0 | macOS · JDK 25 · Docker, 2026-12-01 |
| 실판매 사진 실측 (실제 OpenAI · Haiku 5.5) | `LiveReviewCalibrationTest`, 2026-11-14, 사진 559장 · 라벨 631줄 | 관찰값: 아래 표 | [#458](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/458) |
| 판정 규칙 재판정 · 2차 엔진 비교 | `ReviewReplayTest` · `ReviewEngineExperimentTest`, 2026-11-27 · 29 | 관찰값: 정상 관리자 확인 15.1%, 위장 신규 통과 0 → [[product-사진-검수-관리자-확인-비율-줄이기-실험]] | [#705](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/705) |
| 실측 테스트 (기준 커밋) | 위 세 테스트 | 미실행 (API 키 · 실측 사진 폴더가 있을 때만 돎, 사진은 판매처 사진이라 저장소에 없음) | — |
| PR 머지 시점 CI | GitHub Actions | 통과 (#597 · #703 · #705) · 확인 필요 (#451 · #458 · #471 · #473은 checks 기록 없음) | PR checks |

실판매 실측 (#458, 정상 337 · 금지 142 · 위장 72 · 닮은꼴 80, 엔진 오류 2건은 일시 실패):

| 판정 규칙 | 정상 337 (통과 / 관리자 / 반려) | 금지 · 위장 214 (통과 / 관리자 / 반려) | 닮은꼴 80 (관리자 / 반려) |
|---|---|---|---|
| 조정 전 | 153 / 135 / 49 | 0 / 0 / 214 | 71 / 9 |
| 조정 후 | **192 (57%) / 113 (34%) / 32 (9%)** | **0 / 9 / 205** | 71 / 9 |

표는 같은 엔진 결과에 판정 규칙만 바꿔 다시 판정한 숫자이고, 「조정 전」 시뮬레이션은 실제 결과 631건과 모두 같았습니다 (#458). 이후 11/27 같은 사진으로 다시 재면 정상 관리자 확인이 102건(30%)이었고, #677 · #704 규칙을 더해 51건(15.1%)까지 줄었습니다.

## 8. 트러블슈팅

- [[product-트러블슈팅-큰-사진의-검수-실패]] — base64로 4/3배가 된 사진이 Anthropic 이미지 한도를 넘던 문제 (#597)

## 9. 한계 및 개선 사항

| 한계 | 후속 |
|---|---|
| 정상 상품 관리자 확인 15.1%는 같은 사진 세트의 재판정 값입니다. 위장 표본이 10장이고 신안새우난초 · 산분꽃나무 위장 사진이 없습니다 | 새 위장 사진으로 다시 재기, ADR 0034는 🟨 제안 (#677) |
| 같은 속 금지 의심(아비스 ↔ 파초일엽 등)은 여전히 관리자 확인입니다 | 구분 부위 사진을 더 받는 실험이 다음 후보 |
| 운영에서 Pl@ntNet 2차 확인이 켜졌는지(`PLANTNET_API_KEY`) 로그로 확인한 기록이 없습니다 | 확인 필요 |
| 제목 「석곡」 · 「파초일엽」을 관리자 확인 단어로 내리면 잘못 반려는 32 → 15건이지만 진짜 금지 41건이 관리자 확인으로 갑니다 | 금지 목록 정책 변경 · Flyway 필요, 팀 확인 뒤 (#458) |
| 무늬종 몬스테라를 스킨답서스로 보는 등 Haiku에 한계가 있습니다 | 관리자 확인으로 둡니다 |
| 판매 중 상품 글 검사의 엔진 오류 동안 판매 유지 | 🟨 팀 확인 중 (문서 기준) |
| 검수 전에 사진을 줄이지 않습니다 | 7.5MB 제한으로 대신 (#597) |

## 10. 참고 자료

- [사진 검수 흐름](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/flows/image-review.md)
- [ADR 0034 품종 불일치 2차 확인](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0034-review-species-mismatch-second-opinion.md) · [ADR 0012](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0012-review-moderation-haiku.md) · [ADR 0025 판매자 검수 동의](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0025-seller-review-consent-versioning.md)
- [장애 대응 값 (resilience)](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/conventions/resilience.md)
