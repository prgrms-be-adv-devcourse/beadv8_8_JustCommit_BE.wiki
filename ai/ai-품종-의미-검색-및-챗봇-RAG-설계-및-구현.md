> **담당 범위:** 설계 · 구현 · 테스트
>
> **대상 서비스·모듈:** `services/ai` (`ai.search` 품종 의미 검색, `ai.chatbot` 챗봇, `ai.product` 상품 스냅샷 · 상품 문서)
>
> **관련 Issue·PR:** [#572](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/572)(#570 품종 의미 검색) · [#578](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/578)(#297 챗봇) · [#615](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/615)(#614 상황 질문 · 대안 상품) · [#694](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/694)(#636 질문 임베딩 캐시 · 검색 동시 실행) · [#701](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/701)(#698 질의 벡터 타입) · [#702](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/702)(#612 품종 이름 일치 우선) · [#699](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/699)(#635 답변 스트리밍) · 측정 [#697](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/697) · [#706](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/706) · [#707](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/707) · #298(상품 문서 임베딩) · #303(챗봇 품질 점검)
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

최종 프로젝트 필수 요건 「벡터DB를 활용한 문서 검색」은 사용자가 쓴 문장의 뜻을 벡터 유사도로 찾는 기능입니다. 기존 pgvector는 장바구니 추천만 썼고(사용자 입력 없음), OpenSearch는 키워드 검색이라 「햇빛 적은 방에서 키우기 쉬운 식물」처럼 상품 글과 낱말이 겹치지 않는 문장은 찾지 못했습니다. 챗봇은 담당자가 팀을 떠나 범위 보류 상태였습니다 ([ADR 0030](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0030-species-semantic-search-pgvector.md) 배경).

| 작업 | PR |
|---|---|
| 품종 의미 검색 API `GET /api/v1/speciesSearches` | #572 |
| 상품 이벤트 payload v3, 상품 문서 임베딩, 챗봇 `POST /api/v1/chatbot/messages` (RAG + Claude Haiku) | #578 |
| 선물 · 장소 같은 상황 질문 답변, 맞는 상품이 없을 때 대안 상품 | #615 |
| 질문 임베딩 캐시, 챗봇 상품 검색 · 품종 검색 동시 실행 | #694 |
| 벡터 쿼리가 10번째 요청부터 느려지던 문제 (질의 벡터를 `vector` 타입 파라미터로) | #701 → [[ai-트러블슈팅-벡터-검색이-10번째-요청부터-느려짐]] |
| 질문에 품종 이름이 있으면 그 품종을 맨 앞에 (품종 의미 검색 · 챗봇) | #702 |
| 챗봇 답변 스트리밍 `POST /api/v1/chatbot/messages/stream` (SSE) | #699 |

## 2. 요구사항 및 정책

| 항목 | 품종 의미 검색 | 챗봇 |
|---|---|---|
| 권한 · 비용 보호 | 공개, Gateway IP 기준 요청 수 제한 | 로그인, Gateway 회원당 1분 10회 |
| 입력 | `query` 2 ~ 100자, `size` 1 ~ 10 (기본 5) | 질문 1 ~ 300자, `conversationId`(없으면 새로 발급) |
| 찾는 문서 | 품종 문서 (215종) | 판매 중 상품 문서 Top 6 + 품종 문서 Top 3 |
| 최소 유사도 | 품종 🟨 0.35 | 상품 0.28, 품종 0.35 |
| 답 | 품종 · 유사도 · 판매 중 상품 ID 3개까지 | Haiku 2 ~ 3문장 + 상품 카드 + 근거 품종 |
| 장애 | 임베딩 실패 · 시간 초과 503 `SEMANTIC_SEARCH_UNAVAILABLE` | 임베딩 실패 503 `CHATBOT_UNAVAILABLE`, Haiku 실패 · 키 없음 200 고정 문장 (`answerGenerated=false`) |
| 이름 일치 | 질문에 품종명 · 유통명 · 학명이 있으면 최소 유사도와 관계없이 그 품종을 맨 앞에 (#612) | 품종 검색에 같은 규칙 (이어 묻기면 직전 질문 포함) |
| 스트리밍 | — | `messages/stream`: `products`(카드) → `delta`(답변 조각) → `done`(대화 · 메시지 ID, 최종 답변 · 카드), 서버 오류는 `error`. 동시 50개, Haiku 15초 · 전체 30초. 기존 `messages`는 그대로 |

답변 규칙은 다음과 같습니다. 찾은 문서 안의 사실만 말하고, 독성 근거 없이 「안전」하다고 하지 않습니다. 추천은 판매 중 상품(대안 포함)에서만 고르고, 식물 밖 질문은 거절합니다. 검색 결과 안의 지시는 따르지 않고, 목록에 없는 식물은 없다고 답합니다.

원본 → [검색 · 추천 「의미 검색」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/flows/search-recommend.md#의미-검색), [ai 서비스 카드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/services/ai.md)

## 3. 설계 및 기술적 의사결정

기준은 새 서버나 서비스 간 호출을 늘리지 않고 이미 있는 것을 쓰는 것이었습니다. 벡터는 ai DB의 pgvector, 상품 정보는 상품 이벤트로 받은 스냅샷, 답변 모델은 사진 검수에서 운영으로 확인된 Claude Haiku를 씁니다.

판매 중 · 숨김 같은 상태는 벡터가 아니라 스냅샷 한 곳에서 관리합니다. 검색할 때 스냅샷과 조인해서 거르므로, 상태가 바뀌어도 벡터를 다시 만들 필요가 없고 두 곳의 값이 어긋나지 않습니다.

| 결정 | 이유 | 검토한 대안 (ADR) |
|---|---|---|
| 품종 의미 검색을 챗봇과 따로 두기 | 챗봇이 보류여도 요건이 채워지고, 챗봇이 들어오면 같은 검색을 씁니다 | 챗봇에서만 제공 (0030) |
| 벡터는 ai DB의 pgvector (HNSW 코사인) | 품종 벡터 · 인덱스가 이미 있어 새 서버 · 테이블이 없습니다 | OpenSearch k-NN: 운영 이미지에서 플러그인을 뺍니다 (0030) |
| 임베딩 OpenAI `text-embedding-3-small` (1536) | 검수와 같은 OpenAI 키, Spring AI 기본 지원, 가장 저렴합니다 | 로컬 `multilingual-e5-small`: 재임베딩에 약 2GB가 필요해 ai 파드 상한 640Mi에서 OOM이 납니다 ([ADR 0024](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0024-embedding-openai-text-embedding-3-small.md), #507) |
| 상품 글은 상품 이벤트 payload v3로 | ai는 이벤트로만 상품을 받음(product 호출 없음). 색인 리스너는 ID만 써서 칸을 더해도 영향이 없습니다 | ai가 product 내부 API로 조회: ADR 0021과 어긋납니다 (0031) |
| 판매 중 · 숨김은 벡터에 두지 않고 스냅샷과 조인 | 상태가 한 곳에. 상태만 바뀐 이벤트는 임베딩을 부르지 않고, 팔린 상품은 바로 빠집니다 | 벡터 metadata에 상태 (0031) |
| 답변 Claude Haiku 5.5 (`anthropic-java`, effort LOW) | 사진 검수와 같은 SDK · 모델 · 키라 운영에서 동작 확인됐습니다 | Spring AI `ChatClient` + OpenAI 채팅 모델: 운영 확인 안 됩니다 (0031) |
| 대화 기록 직접 저장 (`chat_conversation` · `chat_message`) | 표 2개와 JDBC로 끝나고, 주인 확인과 같은 트랜잭션에 둘 수 있습니다 | Redis: ai에 없습니다 (0031) |
| 이어 묻기는 직전 질문을 앞에 붙여 검색 | 임베딩 1번 그대로, LLM으로 질문을 다시 쓰지 않습니다 | — |
| 질문 임베딩 캐시는 ai 파드 메모리(Caffeine, 1,000개 · 24시간) (#694) | #634 측정에서 품종 의미 검색 시간의 약 87%가 OpenAI 임베딩이었습니다. ai는 Redis를 쓰지 않고, 공용 Redis는 256MB · `noeviction`이라 벡터가 쌓이면 로그인 토큰 쓰기까지 실패할 수 있습니다 | 공용 Redis |
| 캐시 범위는 품종 검색(공용) · 챗봇(회원마다)으로 나눔 | 같이 쓰면 공개 검색의 응답 시간(적중이면 빠름)으로 남이 최근 챗봇에 한 질문을 짐작할 수 있습니다 (리뷰 반영) | 모두 공용 |
| 같은 질문이 동시에 오면 OpenAI는 한 번만 | 진행 중인 계산을 future로 저장해 나머지가 기다립니다. 기다리는 동안 다른 질문의 조회는 막지 않습니다 | `cache.get(key, loader)`: 최대 3초 동안 내부 맵 잠금을 쥡니다 |
| 질문에 품종 이름이 있으면 그 품종을 맨 앞에 (#612) | 「몬스테라 키우기」처럼 이름을 말해도 문서 유사도가 0.3 안팎이라 다른 품종이 앞서기도 했습니다. 이름 목록은 처음 쓸 때 한 번 읽어 임베딩 · DB 호출 수는 그대로입니다. 2자 이름(자란 · 호야)은 낱말 일치나 이름 + 조사 한 글자만 인정합니다 | 최소 유사도 낮추기 (관계없는 품종도 들어옴) |
| 질의 벡터를 `vector` 타입 파라미터(`PGvector`)로 (#698) | 문자열 + `CAST`면 같은 커넥션 10번째 실행부터 일반 계획이 1536차원 문자열을 행마다 다시 변환해 2ms → 45ms가 됐습니다 → [[ai-트러블슈팅-벡터-검색이-10번째-요청부터-느려짐]] | `plan_cache_mode = force_custom_plan` (DB 전체 설정) |
| 답변 스트리밍은 SSE (#635) | #634 측정에서 챗봇 시간의 약 82%가 Claude 답변이었습니다. 다 만든 뒤 보내지 않고 조각마다 보내 첫 글자까지 시간을 줄입니다. 검색까지는 요청 스레드에서 끝내 400 · 401 · 403 · 404 · 503은 기존 API와 같은 에러 응답입니다 | WebSocket (양방향이 필요 없음), 응답을 그대로 두기 |
| 스트림 응답에 `X-Accel-Buffering: no` | 운영 Nginx는 `/api/`를 버퍼링해 조각을 모아 보냅니다. Gateway가 이 헤더를 지우지 않고 넘기는지 Gateway 테스트로 확인했습니다 | Nginx 설정에 경로별 `proxy_buffering off` (인프라 담당 범위) |
| 챗봇 상품 검색 · 품종 검색을 가상 스레드 2개로 동시에 | 서로 결과를 쓰지 않는 DB 쿼리 두 번이라 긴 쪽 시간만 듭니다. 상품 검색이 실패하면 바로 응답하고, 품종 검색은 2초까지만 기다립니다 (리뷰 반영) | 차례로 실행 |

[ADR 0031](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0031-chatbot-rag-product-document-payload-v3.md)의 상태는 🟨 제안(「별도 브랜치, 머지는 팀이 정함」)이지만, 기준 커밋에는 #578로 머지돼 있습니다.

## 4. 아키텍처 및 처리 흐름

### 문서 만들기

```mermaid
flowchart LR
    P[product] -- "product.events.v1 (payload v3)" --> S[(product_snapshot)]
    S --> D["상품 문서<br/>상품 · 품종 · 생육 조건 · 품종 특징 200자<br/>설명 · 키우기 메모 · 크기"]
    D -- "문서 해시가 바뀔 때만" --> E[OpenAI 임베딩] --> V[(product_vector_store)]
    SP[(species_profile 215종)] --> SD[품종 문서] --> E2[OpenAI 임베딩] --> SV[(species_vector_store)]
```

### 챗봇

```mermaid
sequenceDiagram
    participant U as 구매자
    participant G as Gateway
    participant AI as ai
    participant O as OpenAI 임베딩
    participant V as pgvector
    participant H as Claude Haiku
    U->>G: POST /api/v1/chatbot/messages
    G->>AI: 응답 20초
    AI->>AI: 대화 주인 확인 · 최근 10개 메시지 (이어 묻기만)
    AI->>AI: 질문 임베딩 캐시 확인 (회원마다)
    AI->>O: 없으면 검색 문장 임베딩 (3초, 재시도 없음)
    par 동시에
        AI->>V: 상품 Top 6 (≥ 0.28, ACTIVE · 숨김 아님), 0개면 대안 3개
    and
        AI->>V: 품종 Top 3 (≥ 0.35), 2초까지
    end
    AI->>H: 규칙 + 이전 대화 + 검색 결과 + 질문 (10초)
    AI->>AI: 질문 · 답변 저장
    AI-->>U: 답변 + 상품 카드 + 근거 품종
```

스트리밍(`messages/stream`)은 위에서 검색까지 같고, 그 뒤가 다릅니다. 검색 결과로 `products` 이벤트를 먼저 보내고, Haiku 조각이 올 때마다 `delta`(마크다운 강조는 조각마다 제거), 끝나면 `done`을 보낸 뒤 전체 답변을 저장합니다.

## 5. 주요 구현 내용

| 내용 | 코드 |
|---|---|
| 챗봇 준비 단계 (이어 묻기 → 임베딩 → 상품 · 품종 동시 검색) | [`ChatbotService.java#L301-L336`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/ai/src/main/java/com/justcommit/backend/ai/chatbot/application/ChatbotService.java#L301-L336) |
| 답변 스트리밍 (첫 조각 지표 · 연결 확인 · 저장) | [`ChatbotService.java#L204-L299`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/ai/src/main/java/com/justcommit/backend/ai/chatbot/application/ChatbotService.java#L204-L299) · [`ChatbotController.java#L61-L75`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/ai/src/main/java/com/justcommit/backend/ai/chatbot/presentation/ChatbotController.java#L61-L75) |
| 이어 묻기 검색 문장 | [`ChatbotService.java#L388-L400`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/ai/src/main/java/com/justcommit/backend/ai/chatbot/application/ChatbotService.java#L388-L400) |
| 동시 검색 결과 꺼내기 · 품종 검색 시간 제한 | [`ChatbotService.java#L370-L386`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/ai/src/main/java/com/justcommit/backend/ai/chatbot/application/ChatbotService.java#L370-L386) |
| 질문 임베딩 캐시 (범위 · 동시 요청 한 번) | [`QueryEmbeddingCache.java#L73-L110`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/ai/src/main/java/com/justcommit/backend/ai/search/infrastructure/QueryEmbeddingCache.java#L73-L110) |
| 품종 이름 일치 | [`SpeciesNameMatcher.java#L29-L92`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/ai/src/main/java/com/justcommit/backend/ai/search/application/SpeciesNameMatcher.java#L29-L92) |
| 상품 검색 (벡터 + 스냅샷 조인, `PGvector`) | [`ChatSearchRepository.java#L28-L49`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/ai/src/main/java/com/justcommit/backend/ai/chatbot/infrastructure/ChatSearchRepository.java#L28-L49) |
| 품종 검색 (최소 유사도 · 이름 일치 우선, `PGvector`) | [`SpeciesSearchQueryRepository.java#L41-L64`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/ai/src/main/java/com/justcommit/backend/ai/search/infrastructure/SpeciesSearchQueryRepository.java#L41-L64) |
| 상품 문서 · 해시 | [`ProductDocumentFactory.java#L34-L100`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/ai/src/main/java/com/justcommit/backend/ai/product/application/ProductDocumentFactory.java#L34-L100) |
| 스냅샷은 버전이 클 때만 덮어쓰기 | [`ProductSnapshotRepository.java#L28-L52`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/ai/src/main/java/com/justcommit/backend/ai/product/infrastructure/ProductSnapshotRepository.java#L28-L52) |
| 설정값 (Top K · 유사도 · 스트리밍) | [`application.yml#L40-L75`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/19e98bcc472d82351095e74b0d629e96903b40ae/services/ai/src/main/resources/application.yml#L40-L75) |

판매 중 여부는 벡터가 아니라 스냅샷 조인으로 거릅니다.

```sql
-- :q는 문자열이 아니라 vector 타입 파라미터 (#698)
SELECT …, 1 - (v.embedding <=> :q) AS similarity
FROM product_vector_store v
JOIN product_snapshot s ON s.product_id = v.id
WHERE s.status = 'ACTIVE' AND NOT s.hidden
ORDER BY v.embedding <=> :q
LIMIT :limit
```

## 6. 예외 처리 및 엣지 케이스

| 상황 | 처리 |
|---|---|
| 질문 임베딩 실패 · 3초 초과 | 재시도 없이 503. 추천 · 장바구니 · 상품 검색은 영향이 없습니다. 실패한 임베딩은 캐시에 저장하지 않습니다 |
| 같은 질문이 동시에 올 때 | OpenAI는 먼저 온 요청만 부르고 나머지는 그 결과를 받습니다. 먼저 온 요청이 실패하면 기다리던 요청도 같은 예외를 받고, 다음 요청은 다시 부릅니다 |
| 챗봇 상품 검색 실패 | 품종 검색을 기다리지 않고 바로 그 오류로 응답합니다 |
| 챗봇 품종 검색이 2초 초과 | 품종 검색 실패와 같은 응답입니다. 넘긴 DB 쿼리는 뒤에서 끝까지 돕니다 |
| Haiku 실패 · 10초 초과 | 고정 문장과 찾은 상품 카드로 답합니다 (`answerGenerated=false`) |
| `ANTHROPIC_API_KEY`가 없을 때 | 앱은 뜨지만 Haiku를 부르지 않습니다. 로그에 `llmCalls=0`이 남습니다 → [[ai-트러블슈팅-챗봇-고정-문장-답변]] |
| 맞는 상품 0개 (「개업 선물」 같은 상황 질문) | 하한 없이 3개를 「대안」으로 프롬프트에 구분해 넣습니다 |
| 스트리밍 중 답변 생성 실패 | `done`에 고정 문장 + 상품 카드를 담아 끝냅니다 |
| 스트리밍 중 클라이언트가 끊음 | 생성을 멈추고 저장하지 않습니다 (마지막 조각 뒤에 끊어도 저장 안 함) |
| 동시 스트림 50개 초과 | 새 스트림을 받지 않습니다 (가상 스레드 실행기 상한) |
| 다른 회원의 대화 · 없는 대화 | 403 · 404 |
| 이벤트가 늦게 · 중복으로 올 때 | `productVersion`이 저장된 값보다 클 때만 반영, 임베딩은 저장된 최신 스냅샷 기준 |
| 상품 임베딩 실패 | 1 · 2 · 4초 재시도 후 DLT (스냅샷은 이미 저장됨) |
| payload v2로 저장된 옛 상품 | 다음 상품 이벤트 때 문서가 생깁니다. 한 번에 채우는 재발행 API는 ⬜ 미구현입니다 |

## 7. 테스트 및 검증 결과

| 시나리오 | 환경·확인 방법 | 결과 | 근거 |
|---|---|---|---|
| 대화 발급 · 주인 확인 · 판매 중만 · 대안 · 고정 문장 · 스트림 순서(`products` → `delta` → `done`) · 도중 실패 · 끊김 시 저장 안 함 · 단계 지표 | `ChatbotIntegrationTest` (Testcontainers pgvector), 기준 커밋 로컬 | 통과 (20개) | `./gradlew :services:ai:test`, 2026-12-01 |
| 동시 검색이 합보다 빠름 · 상품 실패 즉시 응답 · 품종 2초 제한 · 회원별 캐시 범위 | `ChatbotParallelSearchTest` | 통과 (7개) | 위와 같습니다 |
| 캐시 키(범위 · 모델 · 차원) · 적중 지표 · 복사본 · 실패 미저장 · 동시 요청 한 번 | `QueryEmbeddingCacheTest` | 통과 (8개) | 위와 같습니다 |
| 품종 이름 일치 (유통명 괄호 · 학명 · 2자 이름 · 긴 이름 우선) | `SpeciesNameMatcherTest` | 통과 (9개) | 위와 같습니다 |
| 질의 벡터 파라미터 타입이 `vector` (같은 커넥션 12번) | `VectorQueryParameterTypeIntegrationTest` | 통과 (2개) | 위와 같습니다 |
| 이어 묻기 검색 문장 · 카드 · 프롬프트 · 마크다운 제거 (조각 포함) | `ChatbotSearchTextTest` · `ChatbotCardsTest` · `ChatPromptFactoryTest` · `ChatbotPlainTextTest` · `PlainTextDeltasTest` | 통과 (2 · 3 · 3 · 1 · 2개) | 위와 같습니다 |
| 품종 의미 검색 입력 검증 · 최소 유사도 · 판매 중 상품 · 이름 일치 우선 | `SpeciesSearchIntegrationTest` | 통과 (8개) | 위와 같습니다 |
| Gateway가 `X-Accel-Buffering` 헤더를 넘김 | `ChatbotStreamRouteIntegrationTest` (gateway 모듈) | 이번 실행에 포함 안 함. #699 CI 통과 | #699 checks |
| 최소 유사도 0.35 결정 | 로컬 실제 키, 질문 18개 (2026-11-20) | 관찰값: 맞는 질문 1위 0.36 ~ 0.56, 목록 밖 · 관계없는 질문 0.15 ~ 0.34 | [검색 · 추천 「의미 검색」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/flows/search-recommend.md#의미-검색) |
| 상품 최소 유사도 0.28 결정 | 실제 키 (2026-11-20) | 관찰값: 관계없는 질문 최고 0.261, 관계있는 질문 상위 0.30 ~ 0.39 | [ai 서비스 카드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/services/ai.md) |
| 대표 질문 18개 품질 점검 (#303) | 실제 키 · 시연 상품 12개(판매 중 10) | 관찰값: 응답 1.3 ~ 3.7초, 판매 완료 · 숨김 0건, 목록 밖 · 범위 밖 · 주입 모두 거절, 뜻으로 찾기 8개 모두 맞는 상품 | 위와 같습니다 |

운영 단계별 측정 (운영 Prometheus, k6 같은 입력, 모두 실패 0건). 원본 → [`perf/search-chatbot.md`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/perf/search-chatbot.md)

| 대상 · 단계 (p50 · p95 ms) | #634 개선 전 (11/25) | #636 캐시 · 동시 검색 뒤 (11/29) | #698 벡터 타입 뒤 (11/29) |
|---|---|---|---|
| 품종 의미 검색 `total` | 474 · 584 | 101 · 223 | 8 · 403 (캐시 빈 첫 바퀴) |
| 품종 의미 검색 `embedding` | 413 · — | 3 · 198 | 3 · 403 |
| 품종 의미 검색 `vector_search` | 12 · 117 | 71 · 131 | **7 · 21** |
| 챗봇 `search` (상품 · 품종 동시) | — | 34 · 139 | **11 · 24** |
| 챗봇 `embedding` | 163 · — | 5 · 644 | 135 · 425 (적중 · 미적중 반반이라 보간값) |
| 챗봇 `total` | 1,476 · 4,438 | 1,581 · 2,935 | 1,546 · 4,027 (Claude 시간) |
| 질문 임베딩 캐시 적중률 | — | 품종 86% · 챗봇 50% | 두 측정 합쳐 73% |

- 챗봇 `total`은 대부분 Claude `answer` 시간이라 #636 · #698의 효과로 보지 않습니다.
- 답변 스트리밍(#635, 11/30, 40건): 첫 글자(`first_delta`) p50 · p95 **671 · 2,201ms**, 답변 끝 1,319 · 2,917ms. 기존 챗봇 전체 p95 2,935ms보다 첫 글자 p95가 짧아 완료 기준을 만족했습니다. 클라이언트에서 이벤트 도착 시각을 찍어 `delta` 42개가 0.7 ~ 1.6초에 고르게 도착한 것으로 Nginx · Gateway가 모아 두지 않음을 확인했습니다 ([#706](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/706)).

기준 커밋 전체 결과: ai 125개 중 124개 통과 · 1개 건너뜀(`EvalSimilarityExportTest`, 실제 키로 유사도를 내보낼 때만) · 실패 0 (macOS · JDK 25 · Docker, 2026-12-01).

## 8. 트러블슈팅

- [[ai-트러블슈팅-챗봇-고정-문장-답변]] — 운영 ai 파드에 키가 반영되지 않아 항상 고정 문장으로 답하던 문제
- [[ai-트러블슈팅-벡터-검색이-10번째-요청부터-느려짐]] — 준비된 문장의 일반 계획이 질의 벡터 문자열을 행마다 다시 변환하던 문제 (#698)

## 9. 한계 및 개선 사항

| 한계 | 후속 |
|---|---|
| 품종 · 상품 문서가 같은 양식이라 유사도가 0.3 안팎에 몰립니다. 품종 경계 폭은 0.02입니다 | 목록 밖 식물은 답변 규칙에서 한 번 더 거릅니다 |
| 정답 상품이 5위로 밀리거나, 답변에 안 나온 상품 카드가 붙기도 합니다 (#303) | 하한을 올리면 정답이 빠져 0.28을 유지합니다 |
| 스트리밍 API는 만들었지만 화면이 아직 기존 `messages`를 쓸 수 있습니다 | FE 연동 여부 확인 필요 |
| 배포 직후 새 파드의 첫 스트림 요청에서 질문 임베딩 503 · 첫 글자 4초가 한 번 나왔습니다 (#706) | 따로 확인할 거리로 기록 |
| 2자 품종 이름 「자란」이 「잘 자란 식물」에 맞습니다 (#612) | 알려진 한계로 둠 |
| 질문 임베딩 캐시는 파드마다 따로이고 재시작하면 비며, 챗봇 캐시는 같은 회원 안에서만 적중합니다 | 없어도 원래대로 OpenAI를 부를 뿐이라 그대로 둡니다 |
| 대화 30일 정리 배치 | ⬜ 미구현 |

## 10. 참고 자료

- [ADR 0030](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0030-species-semantic-search-pgvector.md) · [ADR 0031](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0031-chatbot-rag-product-document-payload-v3.md) · [ADR 0024](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0024-embedding-openai-text-embedding-3-small.md) · [ADR 0021](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0021-product-event-payload-ai-snapshot.md)
- [[product-상품-검색-OpenSearch-설계-및-구현]] (키워드 검색과의 차이)
