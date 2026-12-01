> **담당 범위:** 실험 설계 · 측정 · 판정 규칙 구현
>
> **대상 서비스·모듈:** `services/product` 사진 검수 판정 (`product.review.domain.ReviewJudge` · `SecondOpinionJudge`, `product.review.infrastructure.PlantNetClient`)
>
> **관련 Issue·PR:** [#677](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/677)(관리자 확인 비율 줄이기) · [#704](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/704)(품종 불일치 2차 확인) · [#705](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/705)(둘 다 구현) · 이전 실측 [#458](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/458)
>
> **정리 기준:** [`19e98bcc`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/19e98bcc472d82351095e74b0d629e96903b40ae) (develop, 2026-12-01). 실험은 2026-11-27 · 11-29
>
> **정리 기준일:** 2026.12.01

## 목차

1. [문제와 목표](#1-문제와-목표)
2. [실험 방법](#2-실험-방법)
3. [단계별 결과](#3-단계별-결과)
4. [넣지 않은 규칙과 이유](#4-넣지-않은-규칙과-이유)
5. [채택한 규칙과 구현](#5-채택한-규칙과-구현)
6. [미검증 범위 · 한계](#6-미검증-범위--한계)
7. [참고 자료](#7-참고-자료)

---

## 1. 문제와 목표

사진 자동 검수(Moderation + Claude Haiku)는 확실한 경우만 자동으로 통과 · 반려하고 애매한 것은 관리자에게 넘깁니다. 11/14 실판매 사진 실측(#458)에서 **정상 상품 337건 중 113건(34%)이 관리자 확인**으로 갔습니다. 관리자 부담이 크고, 판매자는 최대 24시간을 기다립니다.

| 항목 | 내용 |
|---|---|
| 목표 | 정상 상품 관리자 확인 **15% 이하** |
| 지킬 것 | 금지 · 위장 상품 통과 **0건** (제목에 금지어를 쓰지 않는 위장 포함) |
| 건드리지 않을 것 | 금지 의심(같은 속 금지 · 2 · 3순위 금지 후보 · 금지 확신도 0.7 미만) 판정 |
| 하지 않을 것 | 품종 불일치를 그냥 통과로 바꾸기 (틀린 품종이 검색 · 추천 품질을 떨어뜨림, #458에서 보류) |

검수 설계 전체 → [[product-상품-사진-자동-검수-설계-및-구현]]

## 2. 실험 방법

외부 AI 호출은 돈이 들고 답이 조금씩 흔들립니다. 그래서 **엔진 결과를 한 번 저장하고, 판정 규칙만 바꿔 다시 판정**하는 방식으로 비교했습니다.

| 단계 | 내용 |
|---|---|
| 사진 세트 | 실판매 사진 631건: 정상 337 · 금지 142 · 위장 72 · 닮은꼴 80 (라벨 CSV). 판매처 사진이라 저장소에 넣지 않음 |
| 엔진 실측 | `LiveReviewCalibrationTest`로 실제 OpenAI Moderation · Haiku 5.5 호출 (11/27, Haiku 1회 약 $0.8) → 결과를 JSONL로 저장 |
| 재판정 | `ReviewReplayTest`: 저장한 결과에 바뀐 `ReviewJudge`를 다시 적용. 이전 규칙 재판정이 실측 631건과 모두 같음을 먼저 확인 |
| 위장 강화 | `REVIEW_REPLAY_DROP_TITLE`: 제목을 비우고 재판정 (위장 판매자가 제목에 금지어를 쓰지 않는 경우) |
| 엔진 실험 | `ReviewEngineExperimentTest`: 프롬프트 변경 · 재질문 등 엔진 자체를 바꾼 경우 |
| 2차 엔진 | 남은 불일치 사진만 Pl@ntNet(76회, 무료 한도 안) · Plant.id(38크레딧)에 보내고 응답을 저장해 같은 방식으로 계산 |

세 테스트 모두 환경변수(API 키 · 사진 폴더)가 있을 때만 돌고, CI에서는 건너뜁니다.

## 3. 단계별 결과

정상 상품 337건 중 관리자 확인 건수입니다. 모든 단계에서 금지 상품 · 닮은꼴 통과는 0건입니다.

| 단계 | 정상 관리자 확인 | 제목 없는 위장 신규 통과 | 근거 |
|---|---|---|---|
| 11/14 실측 (#458) | 113 (34%) | — | 사유를 남기지 않아 분해 불가 |
| 11/27 같은 사진 재실측 | 102 (30%) | 0 | 사유별 분해의 출발점 |
| + 규칙 A: 판매자 품종이 2 · 3순위(확신도 0.1 이상) | 92 (27.3%) | 0 | #677 |
| + 천남성과 일치 | 67 (19.9%) | 0 | #704 |
| + Pl@ntNet 2차 확인 (금지 속은 종 일치까지) | **51 (15.1%)** | **0** | #704 |
| 위 + `ENGINE_ERROR` 2건을 운영 재처리로 제외 | 49 (14.5%) | 0 | |

### 관리자 확인 사유 분해 (11/27, 102건)

먼저 무엇 때문에 관리자에게 가는지를 나눴습니다. 금지 의심 37건은 사진으로 가를 수 없는 같은 속 금지 · 합법이라 그대로 두고, **품종 불일치 63건**을 줄이는 데 집중했습니다.

| 사유 | 건수 | 주요 원인 |
|---|---|---|
| `SPECIES_MISMATCH` | 63 | 몬스테라 → 스킨답서스 15, 새우난초 → 엽란 · 비비추 등 11, 분꽃나무 → 고무나무 등 6, 아비스 → 고사리류 6 |
| `BANNED_SUSPECTED` | 37 | 아비스 → 파초일엽 15, 덴드로비움 → 석곡 9 (같은 속 금지 · 합법, 규칙 그대로) |
| `ENGINE_ERROR` | 2 | 일시 실패, 운영에서는 재처리 |

### 규칙 A — 2 · 3순위 후보 (#677)

Haiku는 무늬종 몬스테라를 「스킨답서스 1순위 · 몬스테라 2순위」처럼 답합니다. 판매자 품종이 2 · 3순위에 있던 15건 중 10건이 0.1 이상(0.1 · 0.25 · 0.3), 5건이 0.04 ~ 0.08이었습니다. 0.1 미만은 습관처럼 붙인 후보로 보고 인정하지 않았습니다. 결과는 102 → 92건(27%)으로, **이 규칙만으로는 15%에 닿지 않았습니다.** 남은 불일치는 판매자가 맞고 Haiku가 0.6 ~ 0.85로 높게 틀린 경우였습니다.

### 천남성과 일치 (#704)

남은 불일치를 판매자 품종과 Haiku 1순위의 「과」로 묶어 보니, 같은 과 안에서 헷갈린 경우가 많았습니다. 과 단위 예외를 여러 가지로 비교했습니다.

| 예외 규칙 | 정상 관리자 확인 | 제목 없는 위장 신규 통과 |
|---|---|---|
| 같은 과면 통과 | 62 (18.4%) | **3** (모두 난초과: 호접란 → 카틀레야 등) |
| 같은 과면 통과 (금지 과 제외) | 67 (19.9%) | 0 |
| 2건 이상 반복된 속 조합이면 통과 | 61 (18.1%) | 0 |
| 같은 과(금지 과 제외) 또는 반복 속 조합 | 56 (16.6%) | 0 |

금지 과(금지 목록에 속이 있는 과: 난초과 · 꼬리고사리과 · `Viburnaceae` · 봉의꼬리과)를 빼면 남는 과 일치는 **천남성과 25건뿐**이었습니다(몬스테라 → 스킨답서스 · 필로덴드론, 알로카시아 → 싱고니움 등). 반복 속 조합은 11/27 데이터에서 고른 조합이라 다른 사진으로 안전성을 확인할 수 없어 버렸습니다. 그래서 「판매자 품종과 1순위가 둘 다 천남성과면 통과」 하나만 넣었습니다 (92 → 67건).

### 2차 엔진 비교 (#704)

천남성과 예외 뒤에도 남는 불일치(정상 28건)와 제목 없는 위장 10건을 다른 근거로 다시 봤습니다.

| 근거 | 금지 속 제외 | 정상 28 중 통과 | 정상 관리자 확인 | 위장 신규 통과 |
|---|---|---|---|---|
| Haiku 2 · 3순위에 판매자 속 | 아니오 | 1 | 66 (19.6%) | 0 |
| Pl@ntNet(`all`) 1순위 속 = 판매자 속 | 아니오 | 20 | 47 (13.9%) | **4** |
| Pl@ntNet(`all`) 1순위 속 = 판매자 속 | 예 | 7 | 60 (17.8%) | 0 |
| Pl@ntNet(`useful`) 1순위 속 = 판매자 속 | 아니오 | 10 | 57 (16.9%) | 4 |
| Plant.id 1순위 속 = 판매자 속 | 아니오 | 12 | 55 (16.3%) | 3 |
| Plant.id 1순위 속 = 판매자 속 | 예 | 2 | 65 (19.3%) | 0 |

- 속 일치만 보면 위장이 샙니다. 파초일엽 위장 사진을 Pl@ntNet은 `Asplenium nidus`(아비스, 합법), Plant.id도 같은 속으로 봅니다. 같은 속 안의 금지 · 합법은 어느 엔진도 가르지 못했습니다.
- 금지 속을 통째로 빼면 안전하지만 17.8%에서 멈춥니다. 남은 차이는 새우난초처럼 **금지 종이 있는 속의 합법 품종**이었습니다.

그래서 금지 속을 고른 판매자에게도 Haiku 판정과 같은 기준(후보의 금지 종을 봄)을 적용해 봤습니다.

| 금지 속 판매자의 통과 조건 | 정상 28 중 통과 | 정상 관리자 확인 | 위장 신규 통과 |
|---|---|---|---|
| 통과 안 함 | 7 | 60 (17.8%) | 0 |
| 1순위 합법 종 + 상위 5개에 금지 종 없음 | 20 | 47 (13.9%) | 2 |
| 위 조건 + 판매자가 종까지 골랐으면 1순위 종 일치 | 16 | **51 (15.1%)** | **0** |

- 신규 통과 2건은 1순위가 판매자와 다른 합법 종(석곡 위장 → `Dendrobium speciosum`, 파초일엽 위장 → `Asplenium scolopendrium`)이라 종 일치 조건으로 막혔습니다.
- Pl@ntNet은 파초일엽 위장 3장 중 2장의 상위 5개에 금지 종 `Asplenium antiquum`을 냈습니다. 그래서 「상위 5개에 금지 종 없음」 조건이 실제로 동작합니다. Plant.id는 위장 사진에 금지 종을 내지 않아 이 조건을 쓸 수 없었습니다.

## 4. 넣지 않은 규칙과 이유

같은 저장 결과로 재판정했습니다 (위장 통과는 「제목 있음 / 없음」).

| 규칙 | 정상 관리자 확인 | 위장 통과 | 넣지 않은 이유 |
|---|---|---|---|
| 품종 불일치를 통과로 | 39 (12%) | 0 / 22 | 위장 10건이 더 통과, 틀린 품종이 추천 품질을 떨어뜨림 |
| 1순위가 판매자 품종(0.7 이상)이면 2 · 3순위 금지 후보 0.2 미만 무시 | 84 (25%) | 0 / 15 | 위장 3건이 더 통과 |
| 확신도 낮음 → 「사진 다시 찍기」 안내 | 92 | 0 / 12 | 해당 0건 |
| 품종 불일치 → 판매자가 품종 다시 고르기 | 92 | 0 / 12 | 남은 불일치는 판매자가 맞는 경우라 효과 0 |
| 엔진: 품종 불일치만 Haiku에 한 번 더 묻기 (0.9 이상) | 84 (25%) | 0 / 12 | 8건 줄고 호출이 늘어남. 기준을 0.5 ~ 0.8로 내리면 위장 4건 통과 |
| 엔진: 프롬프트에 「2 · 3순위를 다른 속으로」 | 88 (26%) | 0 / 12 | 한 번 잰 값이라 Haiku 답 흔들림과 구분 못 함 |
| 엔진: 상품 사진을 한 번에 보냄 (운영 방식) | 27% | 0 / 7 | 한 장씩 잰 결과와 비율이 같음 |
| 같은 과 전체 통과 | 62 (18.4%) | 0 / 15 | 난초과 위장 3건 통과 |
| Plant.id 2차 확인 | — | — | 판매자 속 일치 12건(Pl@ntNet 20건), 금지 종 조건을 쓸 수 없음, 크레딧 과금 |

제목을 비우면 위장 72건 중 12건은 **어떤 규칙에서도** 통과합니다. 판매자가 같은 속의 합법 품종을 고른 경우(나도풍란 → 호접란 8, 파초일엽 → 아비스 3, 한란 → 심비디움 1)라 사진으로 가를 수 없습니다. 이번 실험은 이 12건에 새 통과를 더하지 않는 것을 기준으로 삼았습니다.

## 5. 채택한 규칙과 구현

판정 순서에서 금지 의심 · 금지어보다 **뒤**, 품종 불일치 바로 앞에만 들어갑니다. 그래서 금지 후보가 있는 사진은 이 규칙까지 오지 않습니다.

```mermaid
flowchart TD
    A[Haiku 판정] --> B{금지 · 유해 · 금지 의심?}
    B -- 예 --> R[반려 또는 관리자 확인<br/>기존 규칙 그대로]
    B -- 아니오 --> C{1순위 속 = 판매자 속?}
    C -- 예 --> OK[통과]
    C -- 아니오 --> D{2 · 3순위 0.1 이상에 판매자 속?<br/>규칙 A}
    D -- 예 --> OK
    D -- 아니오 --> E{판매자 · 1순위 둘 다 천남성과?}
    E -- 예 --> OK
    E -- 아니오 --> F[Pl@ntNet 2차 확인<br/>불일치일 때만 1회]
    F --> G{1순위 속 = 판매자 속?}
    G -- 아니오 --> M[관리자 확인 SPECIES_MISMATCH]
    G -- 예 --> H{판매자 속에 금지 종 있음?}
    H -- 아니오 --> OK
    H -- 예 --> I{상위 5개 금지 종 없음<br/>· 1순위가 종까지<br/>· 판매자 종과 같음}
    I -- 예 --> OK
    I -- 아니오 --> M
```

| 내용 | 코드 |
|---|---|
| 규칙 A 기준 0.1 · 천남성과 속 목록 | [`ReviewJudge.java#L20-L29`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/domain/ReviewJudge.java#L20-L29) |
| 품종 일치 판정 (1순위 · 규칙 A · 천남성과) | [`ReviewJudge.java#L92-L97`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/domain/ReviewJudge.java#L92-L97) · [`#L136-L156`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/domain/ReviewJudge.java#L136-L156) |
| 2차 확인 판정 | [`SecondOpinionJudge.java#L27-L50`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/domain/SecondOpinionJudge.java#L27-L50) |
| 불일치일 때만 호출 · 실패면 관리자 확인 그대로 | [`ImageReviewService.java#L260-L268`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/application/ImageReviewService.java#L260-L268) · [`#L372-L390`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/application/ImageReviewService.java#L372-L390) |
| Pl@ntNet 호출 (사진 최대 5장 · jpg · png, 재시도 없음) | [`PlantNetClient.java#L74-L110`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/product/src/main/java/com/justcommit/backend/product/review/infrastructure/PlantNetClient.java#L74-L110) |

2차 확인은 「보조 의견」이라 실패해도 검수를 망치지 않게 했습니다.

| 상황 | 처리 |
|---|---|
| `PLANTNET_API_KEY` 없음 | 부르지 않고 관리자 확인 그대로 (지금까지와 같음) |
| 오류 · 하루 한도 초과(429) · 해석 불가 | 관리자 확인 그대로, **엔진 오류 재처리 안 함** (주 엔진은 이미 답했으므로) |
| 검수 시간 상한(2분) 뒤에 응답 | 결과를 버림 (늦은 결과로 자동 통과시키지 않음) |
| 404 "Species not found" · 보낼 사진 없음(webp만) | 후보 없음 → 관리자 확인 |
| 후보 기록 | `engine_result.secondOpinion`에 남겨 관리자가 봄 |

호출 수는 품종 불일치일 때만이라 사진 검수 100건당 1 ~ 2회이고 Pl@ntNet 무료 한도 안입니다. 결정 기록 → [ADR 0034](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0034-review-species-mismatch-second-opinion.md) (🟨 제안, 팀 확인 전)

## 6. 미검증 범위 · 한계

| 항목 | 상태 |
|---|---|
| 15.1%는 같은 사진 세트의 재판정 값 | 관찰값. 운영 사진에서 다시 잰 값은 없음 (확인 필요) |
| 위장 표본 10장, 신안새우난초 · 산분꽃나무 위장 사진 없음 | 종 일치 조건은 이 데이터에서 위장이 새는 것을 보고 더함 → 새 위장 사진으로 다시 재야 확정. ADR을 🟨로 둔 이유 |
| 천남성과 부분 | `ReviewReplayTest`로 67건 확인. Pl@ntNet 부분은 저장한 응답으로 계산 (규칙 코드로 재판정은 안 함) |
| 같은 속 금지 의심 35건 (아비스 ↔ 파초일엽 등) | 사진으로 가를 수 없어 그대로 관리자 확인. 줄이려면 구분 부위 사진(식물지 기준)을 더 받는 실험이 다음 |
| 제목 없는 위장 12건 | 어떤 규칙에서도 통과. 규칙이 아니라 금지 목록 · 정책 쪽 논의 거리 |
| 운영 적용 | 운영 비밀 파일에 `PLANTNET_API_KEY`가 있어야 켜짐. 운영에서 2차 확인 호출 로그를 확인한 기록은 아직 없음 (확인 필요) |
| 판매자 대기 시간 | 비율 대신 「관리자 확인까지 걸린 시간」을 지표로 보자는 제안만 있고 측정은 안 함 |

#677의 규칙 B(판매자가 품종 다시 고르기) · 규칙 C(사진 다시 찍기)는 실험에서 효과가 0이라 범위에서 뺐습니다 (12/1).

## 7. 참고 자료

- [사진 검수 흐름 「판정 규칙 실측」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/flows/image-review.md#판정-규칙-실측) — 이 페이지 숫자의 원본
- [ADR 0034 품종 불일치 2차 확인](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0034-review-species-mismatch-second-opinion.md) · [ADR 0012 Moderation + Haiku](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0012-review-moderation-haiku.md)
- [장애 대응 값 (Pl@ntNet 3초 / 15초)](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/conventions/resilience.md)
