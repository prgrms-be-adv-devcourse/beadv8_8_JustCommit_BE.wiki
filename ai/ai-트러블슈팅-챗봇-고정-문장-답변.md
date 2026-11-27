> **담당 범위:** 원인 분석 · 수정 · 검증
>
> **대상 서비스·모듈:** `services/ai` 챗봇 (`ChatbotService`), 운영 ai 파드(K3s) 환경변수
>
> **관련 Issue·PR:** [#578](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/578)(#297 챗봇) · [#649](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/649)(#634 단계별 지표)
>
> **정리 기준:** [`0b25d9e4`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/0b25d9e4246a0eab7e27c0d3f20802858729b579) (develop, 2026-11-27)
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

2026-11-21 운영 사이트 동작을 확인하던 중, 챗봇이 상품 카드는 주지만 답변은 항상 고정 문장 「지금은 답변을 만들지 못했어요 …」(`answerGenerated=false`)으로 하는 것을 발견했습니다.

검색과 상품 카드는 동작했지만, 챗봇의 답변 생성 기능 전체가 쓰이지 않는 상태였습니다.

## 2. 원인 조사

설계상 Haiku 답변이 실패해도 고정 문장 + 상품 카드로 답하므로(우아한 실패), 사용자 화면만으로는 키가 없는지 · 호출이 실패하는지 구분되지 않습니다. 메시지마다 남기는 로그로 가릅니다.

| 로그 (`챗봇 메시지: … llmCalls=…, answerGenerated=…`) | 뜻 |
|---|---|
| `llmCalls=0` | `ANTHROPIC_API_KEY`가 없어 Haiku를 부르지 않습니다 |
| `llmCalls=1`, `answerGenerated=false` | Haiku 호출 실패 · 10초 초과 (같은 시각 `챗봇 답변 생성 실패` 경고 로그) |

| 진단 가설 | 근거 |
|---|---|
| 운영 ai 파드에 `ANTHROPIC_API_KEY`가 들어가지 않았습니다 | `llmCalls=0`. 환경 파일에 키가 있어도 쿠버네티스 시크릿을 갱신하고 파드를 재시작하기 전에는 반영되지 않습니다 (운영 점검 메모, 2026-11-21) |

키 없음을 정상 동작으로 둔 것은 설계입니다: [환경변수](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/reference/env-vars.md)에 「없어도 앱은 뜨고 챗봇은 고정 문장 + 상품 카드로 답함」.

## 3. 해결 및 재발 방지

| 조치 | 선택 이유 | 코드 |
|---|---|---|
| 시크릿 갱신 → ai 파드 재시작 → 로그에서 `llmCalls=1` 확인 | 키는 시크릿으로만 넣고 문서 · 저장소에는 값을 적지 않습니다 | — |
| 메시지마다 임베딩 · 모델 호출 수 로그 | 우아한 실패가 원인을 가리지 않게 합니다 | [`ChatbotService.java#L134-L164`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/ai/src/main/java/com/justcommit/backend/ai/chatbot/application/ChatbotService.java#L134-L164) |
| 단계별 지표 `ai_chatbot_stage_seconds{stage="answer"}` | 키가 없으면 `answer` 단계가 0건이라 대시보드에서 바로 보입니다 (#649) | [`perf/README.md` 단계별 지표](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/perf/README.md) |

```java
int llmCalls = 0;
if (answerGenerator.isConfigured()) {   // 키가 없으면 false → Haiku를 부르지 않음
    llmCalls = 1;
    // … 실패하면 경고 로그, answer = null
}
// …
log.info("챗봇 메시지: …, embeddingCalls=1, llmCalls={}, answerGenerated={}, …", llmCalls, generated);
```

## 4. 검증과 남은 영향

| 시나리오 | 결과 | 근거 |
|---|---|---|
| LLM 실패면 200 고정 문장 + 찾은 상품 카드 (키 없음은 같은 고정 문장 경로지만 별도 테스트 이름은 확인하지 않음) | 통과 (`ChatbotIntegrationTest` 11개, 기준 커밋 로컬 2026-11-27) | `./gradlew :services:ai:test` |
| 운영에서 시크릿 갱신 뒤 `llmCalls=1` · 실제 답변 | **확인 필요** — 조치 후 운영 로그를 이 문서에서 다시 확인하지 않습니다 | 운영 ai 로그 |
| 운영 `answer` 단계 지표 | 미실행 (#634 운영 측정 진행 중) | [#649](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/649) |

| 남은 영향 | 내용 |
|---|---|
| 같은 종류의 문제 | product의 사진 검수도 `ANTHROPIC_API_KEY`가 없으면 검수가 관리자 확인으로 갑니다 → 4xx · 키 없음은 `ERROR` 로그로 남깁니다 ([[product-트러블슈팅-큰-사진의-검수-실패]]) |
| 배포 절차 | 키를 바꾸면 시크릿 갱신 + 재시작이 필요하다는 점을 배포 문서에 적었는지 확인 필요 |

## 5. 참고 자료

- [ai 서비스 카드 「장애 시」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/services/ai.md)
- [환경변수](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/reference/env-vars.md)
- [[ai-품종-의미-검색-및-챗봇-RAG-설계-및-구현]]
