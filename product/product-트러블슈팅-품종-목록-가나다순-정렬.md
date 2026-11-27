> **담당 범위:** 원인 분석 · 수정 · 검증
>
> **대상 서비스·모듈:** `services/product` 품종 목록 (`GET /api/v1/species`, `SpeciesSpecifications`)
>
> **관련 Issue·PR:** #608 · [#610](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/610)
>
> **정리 기준:** 수정 [`a661866d`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/a661866d) (#610 머지), 현재 동작 [`0b25d9e4`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/0b25d9e4246a0eab7e27c0d3f20802858729b579)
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

운영 DB에서 품종 목록이 가나다순이 아니라 짧은 이름이 먼저 나왔습니다: 「기타, 남천, 녹영 … 개운죽」.

상품을 등록할 때 품종을 고르는 목록과 품종 키워드 검색 결과의 순서가 모두 영향을 받았습니다.

## 2. 원인 조사

| 확인 | 근거 |
|---|---|
| 코드는 처음부터 `name ASC` | #610 본문 |
| 운영 DB 기본 정렬 규칙(collation)이 `en_US.utf8` | 한글을 자모 단위로 비교해 짧은 이름이 먼저 옵니다 (#610) |
| 테스트로 안 잡힌 이유 | 테스트 컨테이너(`postgres:17-alpine`)는 글자 코드 순이라 우연히 가나다순으로 나옵니다 (#610) |

## 3. 해결 및 재발 방지

| 조치 | 선택 이유 | 코드 |
|---|---|---|
| 쿼리에서 정렬 규칙을 직접 지정 `ko-x-icu` | 운영 · 테스트 이미지 모두에 있는 규칙이라 DB 마이그레이션 없이 해결됩니다 | [`SpeciesSpecifications.java#L23`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/species/infrastructure/SpeciesSpecifications.java#L23) |
| 「기타」(id 218)는 맨 뒤 | 목록에 없는 식물용 선택지라 마지막에 둡니다 | [`SpeciesSpecifications.java#L44-L51`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/species/infrastructure/SpeciesSpecifications.java#L44-L51) |
| `SpeciesSearchRequest.defaultSort()` 삭제 | 남겨 두면 Spring Data가 위 정렬을 덮어씁니다 | — |
| 공통 `PagingRequest`는 그대로 | 다른 서비스에는 영향이 없습니다 | — |

```java
Expression<String> name = ((HibernateCriteriaBuilder) cb).collate(root.get("name"), "\"ko-x-icu\"");
query.orderBy(cb.asc(otherLast), cb.asc(name));   // 「기타」 맨 뒤, 나머지 가나다순
```

## 4. 검증과 남은 영향

| 시나리오 | 결과 | 근거 |
|---|---|---|
| 가나다순 · 「기타」 맨 뒤 · 페이지 요청에서도 순서 유지 | 통과 (`SpeciesSpecificationsTest` 10개, 기준 커밋 로컬 2026-11-27) | `./gradlew :services:product:test` |
| 운영과 같은 `pgvector:pg17` 이미지에서 실제 SQL | 관찰값: 「가울테리아, 개운죽 … 히포에스테스, 기타」 (#610 작성 때 수동 확인) | [#610](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/610) |
| #610 CI | 통과 | PR checks |

| 남은 영향 | 내용 |
|---|---|
| 재발 감지 | 테스트 컨테이너는 원래 가나다순이라 같은 종류의 문제(정렬 규칙에 의존하는 다른 쿼리)가 생겨도 자동 테스트로는 못 잡습니다. 운영 이미지 기준 수동 확인 필요 |
| 다른 정렬 | 상품 · 다른 서비스의 한글 정렬은 이 문서에서 점검하지 않습니다 (확인 필요) |

## 5. 참고 자료

- [외부 API 목록 `species` 행 (정렬 기준)](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/reference/external-apis.md)
- [PostgreSQL 공식 문서 — Collation Support](https://www.postgresql.org/docs/17/collation.html)
