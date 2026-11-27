> **담당 범위:** 원인 분석 · 수정 · 검증
>
> **대상 서비스·모듈:** `services/product` 사진 업로드 · 검수 (`ProductImageService`, `HaikuPlantIdentifier`, `OpenAiModerationClient`, `ImageReviewService`)
>
> **관련 Issue·PR:** #594 · [#597](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/597)
>
> **정리 기준:** 수정 [`29c90347`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/29c90347) (#597 머지), 현재 동작 [`0b25d9e4`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/0b25d9e4246a0eab7e27c0d3f20802858729b579)
>
> **정리 기준일:** 2026.11.27

## 목차

1. [증상과 영향 범위](#1-증상과-영향-범위)
2. [원인 조사](#2-원인-조사)
3. [해결 및 재발 방지](#3-해결-및-재발-방지)
4. [검증과 남은 영향](#4-검증과-남은-영향)
5. [참고 자료](#5-참고-자료)

---

## 1. 증상과 영향 범위

업로드 제한(당시 10MB) 안의 사진인데도 Haiku 식물 식별이 항상 400으로 실패했습니다. 로컬에서 9.3MB 사진으로 재현하면 `image exceeds 10 MB maximum` 오류가 납니다.

그래서 약 7.5MB가 넘는 사진을 올린 상품은 자동 검수를 받지 못했습니다. 400은 다시 보내도 같은 결과인데도 엔진 오류 재처리(5분 × 3회)를 돌아, 시간만 쓰고 관리자 확인으로 넘어갔습니다.

## 2. 원인 조사

| 원인 | 근거 |
|---|---|
| Haiku에 사진 원본을 base64로 보내 크기가 4/3배가 됐습니다 | 원본 약 7.5MB × 4/3 ≈ 10MB → Anthropic 이미지 한도(10MB) 초과 (#597) |
| 업로드 제한은 원본 크기(10MB) 기준이었습니다 | Presigned URL 서명 크기 = 업로드 제한 |
| 4xx도 재처리 대상이었습니다 | 400은 다시 보내도 같은 결과인데 5xx · 시간 초과와 똑같이 재처리했습니다 |

## 3. 해결 및 재발 방지

| 조치 | 선택 이유 | 코드 |
|---|---|---|
| 업로드 제한 10MB → 7.5MB (7,864,320B) | 7.5MB × 4/3 = 10MB입니다. 마감 기준 가장 작은 변경이라 검수 전 축소(리사이즈)는 하지 않았습니다 (#597) | [`ProductImageService.java#L23`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/image/application/ProductImageService.java#L23) |
| 외부 API 4xx(408 · 429 제외)는 재처리 0회로 바로 관리자 확인 | 다시 해도 같은 결과 | [`HaikuPlantIdentifier.java#L72-L75`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/review/infrastructure/HaikuPlantIdentifier.java#L72-L75) |
| 재처리하지 않는 이유(4xx · 키 없음 · 횟수 소진)를 로그에 나눠 남기고, 4xx는 `ERROR` | API 키 · 권한 오류처럼 모든 상품에 걸릴 수 있는 설정 오류를 알아채려는 것입니다 (#597 리뷰) | [`ImageReviewService.java#L306-L312`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/review/application/ImageReviewService.java#L306-L312) |
| FE 업로드 안내 · 사전 검사도 7.5MB | FE 저장소에 별도 PR (#597 본문) | — |

## 4. 검증과 남은 영향

| 시나리오 | 결과 | 근거 |
|---|---|---|
| 정확히 7.5MB 허용, 1B 넘으면 `INVALID_IMAGE_FILE` 400 | 통과 (`ProductImageServiceTest` 7개, 기준 커밋 로컬 2026-11-27) | `./gradlew :services:product:test` |
| Haiku 400 → 재처리 안 함, 500 → 재처리 / Moderation 400 → 재처리 안 함, 5xx → 재처리 | 통과 (`HaikuPlantIdentifierTest` 6개 · `OpenAiModerationClientTest` 8개) | 위와 같습니다 |
| 사진 검수 · 판매 중 상품의 글 검사 모두 4xx면 재처리 0회 | 통과 (`ImageReviewServiceIntegrationTest` 30개 중 포함) | 위와 같습니다 |
| #597 CI | 통과 | PR checks |
| 실제 Anthropic API로 7.5MB 사진 검수 | 미실행 (이 문서 작성 때 다시 재지 않음) | — |

| 남은 영향 | 내용 |
|---|---|
| 판매 중 상품의 글 검사가 Moderation 4xx면 | 재처리 없이 관리자 확인(`REVIEW_PENDING`)으로 가서 판매가 멈춥니다 (#597 To Reviewers) |
| 7.5MB 넘는 사진 | 업로드 단계에서 400. 판매자가 줄여서 다시 올려야 합니다 |

## 5. 참고 자료

- [사진 검수 「엔진 오류 재처리」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/flows/image-review.md#엔진-오류-재처리)
- [외부 API 목록 `uploadUrls`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/reference/external-apis.md)
- [[product-상품-사진-자동-검수-설계-및-구현]]
