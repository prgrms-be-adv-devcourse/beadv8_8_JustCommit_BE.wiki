> **담당 범위:** 설계 · 구현 · 운영 반영
>
> **대상:** `gateway` 모듈, `deploy/k3s/gateway.yaml`
>
> **관련 Issue·PR:** [#229](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/229) · [#320](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/320)(Gateway 구성 · JWT 1차 검증) · [#551](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/551)(X-Forwarded 헤더) · [#645](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/645)(리뷰 라우트) · [#675](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/675)(힙 · 연결 풀 상한) · [#699](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/699)(챗봇 스트리밍) · [#765](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/765)(중복 확인 요청 수 제한)
>
> **정리 기준:** [`a53b5e4a`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/a53b5e4a89f7a2773b8daf5fea98179bf219a48c) (develop, 2026-12-02)
>
> **정리 기준일:** 2026.12.02

## 목차

1. [구현 배경 및 주요 작업](#1-구현-배경-및-주요-작업)
2. [요구사항 및 정책](#2-요구사항-및-정책)
3. [설계 및 기술적 의사결정](#3-설계-및-기술적-의사결정)
4. [아키텍처 및 처리 흐름](#4-아키텍처-및-처리-흐름)
5. [주요 구현 내용](#5-주요-구현-내용)
6. [예외 처리 및 엣지 케이스](#6-예외-처리-및-엣지-케이스)
7. [테스트 및 검증 결과](#7-테스트-및-검증-결과)
8. [한계 및 개선 사항](#8-한계-및-개선-사항)
9. [참고 자료](#9-참고-자료)

---

## 1. 구현 배경 및 주요 작업

### Gateway가 하는 일

브라우저가 보낸 API 요청은 모두 Gateway를 한 번 거친 뒤 담당 서비스로 갑니다. 요청 하나가 Gateway에서 겪는 일은 아래와 같습니다.

- **경로를 보고 담당 서비스 찾기:** `/api/v1/products/**`는 product, `/api/v1/orders/**`는 market처럼 경로 앞부분으로 서비스를 고릅니다.
- **로그인 확인(1차):** 공개 경로가 아니면 Access 토큰의 서명 · 만료와 로그아웃 여부를 확인하고, 통과하지 못하면 서비스에 보내지 않고 401로 끝냅니다.
- **요청 수 제한:** 로그인 · 인증번호 발송처럼 남용되기 쉬운 경로와 외부 AI 비용이 드는 경로는 같은 IP · 같은 회원의 요청 수를 셉니다.
- **서비스로 전달:** 토큰은 바꾸지 않고 그대로 넘기며, 서비스가 다시 한 번 토큰을 확인합니다(2차).
- **기다릴 시간 정하기:** 서비스가 응답하지 않으면 정해진 시간 뒤 끊고, 원인에 따라 503 · 504 · 502로 답합니다.
- **같은 모양의 오류 응답:** Gateway가 막은 오류도 서비스 오류와 같은 `ApiResponse` JSON으로 돌려줘, 프론트가 한 가지 방식으로 처리합니다.

Gateway는 **Spring Cloud Gateway**(SCG, 경로 규칙과 필터를 설정 파일로 선언하는 스프링의 API Gateway)로 만들었습니다. SCG는 **WebFlux**(스프링의 논블로킹 웹 방식) 위에서 **Netty**(요청마다 스레드를 붙잡지 않는 네트워크 서버)로 동작해, 느린 서비스를 기다리는 요청이 많아도 스레드가 모자라지 않습니다. Gateway는 DB가 없고 Redis만 읽습니다.

### 주요 작업

| 시점 | 작업 | PR |
| --- | --- | --- |
| 2026-11-09 | Gateway 구성, 라우트, JWT 1차 검증, 요청 수 제한, 실패 응답 | [#320](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/320) |
| 2026-11-19 | Nginx가 붙인 `X-Forwarded-*`를 믿고 서비스까지 넘김 (카카오 로그인 redirect 주소가 내부 주소로 나가던 문제) | [#551](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/551) |
| 2026-11-27 | 과부하 OOMKilled 대응: 힙 45% · 연결 풀 상한 100 · 자리 대기 초과 503 | [#675](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/675) |
| 2026-11 ~ 12 | 서비스 기능에 맞춘 라우트 · 공개 경로 추가 (탈퇴 20초, 카카오 연결 해제 웹훅, 품종 의미 검색 · 챗봇 요청 수 제한, 리뷰, 챗봇 스트리밍) | [#530](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/530) · [#566](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/566) · [#572](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/572) · [#578](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/578) · [#645](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/645) · [#699](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/699) |
| 2026-12-02 | 닉네임 · 휴대폰 중복 확인에 IP당 요청 수 제한, 카카오 로그인 시작은 제한 없음으로 확정 (member 담당과 합의) | [#765](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/765) |

## 2. 요구사항 및 정책

| 정책 | 내용 |
| --- | --- |
| 외부에 여는 경로 | `/api/v1/**`와 카카오 로그인(`/oauth2/**` · `/login/oauth2/**`)만 라우팅합니다. 서비스끼리 부르는 `/internal/**`은 일부러 등록하지 않아 밖에서 부르면 404입니다. |
| 토큰 검증 | Gateway 1차 + 각 서비스 2차, 두 번 검증합니다([ADR 0001](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docs/decisions/0001-scg-rs256-double-validation.md)). 토큰은 바꾸지 않고 넘기며 `X-User-*` 같은 회원 정보 헤더는 만들지 않습니다. |
| 재시도 | 하지 않습니다. POST를 다시 보내면 주문 · 결제가 두 번 될 수 있기 때문입니다. |
| 서킷 브레이커 | 쓰지 않습니다([ADR 0011](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docs/decisions/0011-no-circuit-breaker.md)). 죽은 파드는 K3s가 요청 분배에서 빼고, 모두 죽으면 연결이 바로 거절되어 503이 됩니다. |
| 오류 응답 | 401 · 403 · 404 · 429 · 500 · 502 · 503 · 504 모두 `ApiResponse` 형식입니다. 401 · 403의 `code`는 서비스와 같은 이름을 씁니다. |

값의 원본은 레포 문서입니다: [gateway 서비스 카드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docs/services/gateway.md), [인증 규칙](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docs/conventions/auth.md), [장애 처리 값](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docs/conventions/resilience.md).

## 3. 설계 및 기술적 의사결정

| 결정 | 이유 | 대안과 버린 이유 |
| --- | --- | --- |
| 토큰을 Gateway · 서비스에서 두 번 검증 | 서비스 포트가 실수로 열려도 위조 요청이 통과하지 않습니다. 공개키만 나눠 주면 되어 서비스가 서명 키를 갖지 않습니다. | Gateway만 검증하고 회원 정보를 헤더로 넘기면, Gateway를 우회해 헤더를 꾸민 요청이 통과합니다. |
| 로그아웃 · 탈퇴 확인을 Redis로 (fail-closed) | 만료 전 토큰도 로그아웃 · 비밀번호 변경 · 탈퇴 뒤에는 막아야 합니다. Redis를 못 읽으면 확인 못 한 토큰을 통과시키지 않고 503으로 끝냅니다. | 통과시키면(fail-open) Redis 장애 동안 로그아웃한 토큰이 살아납니다. |
| 연결 풀 상한 100 + 자리 대기 1초 | 서비스가 느려질 때 붙잡힌 요청이 힙에 끝없이 쌓여 Gateway 파드가 둘 다 죽었습니다(#661). 상한을 두면 넘치는 요청은 1초 뒤 503으로 빨리 끝납니다. | 기본(elastic)은 상한이 없습니다. 메모리만 늘리면 쌓이는 시점만 늦춥니다. |
| 파드 2개 · 롤링 배포 | 배포 중에도 항상 하나 이상이 응답하게 합니다([ADR 0014](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docs/decisions/0014-gateway-market-k3s-two-pods.md)). | 1개면 배포 · 재시작 때마다 사이트 전체가 끊깁니다. |

## 4. 아키텍처 및 처리 흐름

```mermaid
flowchart LR
    B[브라우저] -->|HTTPS| N[Nginx]
    N -->|NodePort 30080| G[Gateway 파드 2개]
    G -->|토큰 폐기 확인 · 요청 수 세기| R[(Redis)]
    G -->|토큰 그대로| S1[member · product · payment<br/>settlement · notification<br/>compose]
    G -->|토큰 그대로| S2[market · ai<br/>K3s Service]
```

**NodePort**는 K3s가 서버의 포트(30080)를 열어 그 포트로 들어온 요청을 살아 있는 파드에 나눠 주는 방식입니다. 인터넷에는 Nginx의 443만 열려 있고 30080은 보안 그룹으로 막혀 있습니다.

요청 하나는 Gateway 안에서 이 순서로 처리됩니다.

1. **인증 필터** ([JwtAuthenticationFilter L42-L77](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/gateway/src/main/java/com/justcommit/backend/gateway/auth/JwtAuthenticationFilter.java#L42-L77)): 공개 경로면 그냥 통과합니다. 아니면 ① 서명 · 만료 · 토큰 종류(Access인지) → ② Redis에서 로그아웃 · 회원 단위 폐기 확인 → ③ `/api/v1/admin/**`이면 ADMIN 권한 순서로 봅니다. 통과하면 회원 ID를 요청에 기록해 둡니다(회원당 요청 수 제한에 씀).
2. **라우트 고르기:** 설정 파일의 라우트를 위에서부터 보고 처음 맞는 하나를 씁니다.
3. **라우트 필터:** 요청 수 제한이 걸린 라우트면 Redis에서 남은 횟수를 확인합니다.
4. **서비스 호출:** 연결 풀에서 자리를 얻어 서비스로 보냅니다. 타임아웃 · 연결 실패가 나면 오류 처리기가 상태 코드를 정합니다.

## 5. 주요 구현 내용

### 5.1 라우트

라우트는 모두 [application.yml L46-L181](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/gateway/src/main/resources/application.yml#L46-L181)에 있습니다. 경로 전체 목록의 원본은 [외부 API 목록](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docs/reference/external-apis.md)입니다.

| 경로 | 서비스 | 다른 점 |
| --- | --- | --- |
| `POST /api/v1/auth/login` · `auth/email/send` · `auth/accountReminders` | member | IP당 요청 수 제한 |
| `GET /api/v1/users/nicknameAvailability` · `users/phoneAvailability` | member | IP당 요청 수 제한 (#765) |
| `POST /api/v1/users/me/withdrawal` | member | 응답 20초 (탈퇴는 여러 서비스 확인 · 카카오 연결 해제가 이어짐) |
| `/api/v1/auth/**` · `users/**` · `sellers/**` · `/oauth2/**` · `/login/oauth2/**` | member | |
| `/api/v1/products/**` · `species/**` · `admin/imageReviews/**` · `admin/products/**` | product | |
| `/api/v1/webhooks/kakao/unlink` | member | 응답 5초, market 웹훅 라우트보다 위 |
| `/api/v1/webhooks/courier` | market | 응답 5초 |
| `/api/v1/cart/**` · `orders/**` · `webhooks/**` · `reviews/**` | market | |
| `/api/v1/wallet/charges/*/confirm` | payment | 응답 65초 (토스 결제 승인 대기) |
| `/api/v1/wallet/**` | payment | |
| `/api/v1/settlements/**` | settlement | |
| `GET /api/v1/speciesSearches` | ai | IP당 요청 수 제한 |
| `/api/v1/chatbot/**` | ai | 응답 20초, 회원당 요청 수 제한 |
| `/api/v1/notifications/subscribe` | notification | 응답 타임아웃 끔 (SSE) |
| `/api/v1/notifications/**` | notification | |

**순서 규칙:** SCG는 위에서부터 처음 맞는 라우트 하나만 씁니다. 그래서 타임아웃이 다른 좁은 경로(탈퇴 · 결제 승인 · 웹훅 · SSE)를 같은 서비스의 넓은 경로보다 위에 둡니다. 순서를 바꾸면 좁은 경로가 넓은 경로의 기본값(10초)으로 처리됩니다.

### 5.2 인증 (1차 검증)

| 단계 | 실패하면 | 코드 |
| --- | --- | --- |
| `Authorization: Bearer` 헤더가 없음 | 401 `UNAUTHORIZED` | [필터](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/gateway/src/main/java/com/justcommit/backend/gateway/auth/JwtAuthenticationFilter.java#L42-L77) |
| 서명이 틀림 · Access가 아닌 토큰(가입 토큰 등) | 401 `INVALID_TOKEN` | 〃 |
| 만료됨 | 401 `TOKEN_EXPIRED` (프론트가 재발급을 시도) | 〃 |
| 로그아웃한 토큰 · 비밀번호 변경 · 탈퇴 전에 발급된 토큰 | 401 `INVALID_TOKEN` (재발급으로 살릴 수 없음, 다시 로그인) | [TokenRevocationChecker L27-L35](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/gateway/src/main/java/com/justcommit/backend/gateway/auth/TokenRevocationChecker.java#L27-L35) |
| Redis를 못 읽음 | 503 `SERVICE_UNAVAILABLE` | 〃 |
| `/api/v1/admin/**`인데 ADMIN이 아님 | 403 `FORBIDDEN` | [필터](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/gateway/src/main/java/com/justcommit/backend/gateway/auth/JwtAuthenticationFilter.java#L42-L77) |

토큰 없이 통과하는 **공개 경로**는 [PublicPaths L27-L55](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/gateway/src/main/java/com/justcommit/backend/gateway/auth/PublicPaths.java#L27-L55)에 메서드와 함께 적혀 있습니다(상품 목록 · 상세, 품종, 로그인 · 가입 계열, 판매자 공개 정보, 리뷰 목록 · 집계, 품종 의미 검색, 택배 · 카카오 웹훅 등). 상세 · 판매자 경로는 숫자 id만 공개라 `products/me` · `sellers/me` 같은 경로는 로그인이 필요합니다. **각 서비스의 Security 설정에도 같은 목록이 있어야 합니다.** 한쪽만 바꾸면 401이 나거나 검사 없이 통과합니다.

서비스 쪽 2차 검증과 토큰 발급 · 재발급은 [[Spring Security · JWT 인증인가 설계|Spring-Security-·-JWT-인증인가-설계]]에서 다룹니다.

### 5.3 요청 수 제한

SCG의 `RequestRateLimiter`는 **토큰 통** 방식입니다. 통에 「요청할 수 있는 몫」이 1초에 1개씩 차고(최대 60개), 요청 한 번이 정해진 개수를 꺼내 씁니다. 몫이 모자라면 429로 막습니다. 세는 값은 Redis에 둡니다.

| 대상 | 무엇으로 셈 | 사람 말로 |
| --- | --- | --- |
| 로그인 · 인증번호 발송 · 가입 계정 안내 (경로마다 따로) | IP | 처음 5번은 연속으로 되고, 그 뒤로는 12초마다 1번 (요청 1번에 12개) |
| 품종 의미 검색 (부를 때마다 OpenAI 임베딩 비용) | IP | 처음 10번 연속, 그 뒤 6초마다 1번 (요청 1번에 6개) |
| 닉네임 · 휴대폰 중복 확인 (경로마다 따로, #765) | IP | 품종 의미 검색과 같음. 가입된 번호 · 닉네임을 대입해 알아내는 것을 막고, 입력 중에 여러 번 부르므로 로그인보다 넉넉하게 |
| 챗봇 (외부 AI 비용) | 회원 ID | 처음 10번 연속, 그 뒤 6초마다 1번. 같은 IP여도 회원마다 따로 |

- **IP는 Nginx가 정한 값만 씁니다** ([ClientIpKeyResolver](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/gateway/src/main/java/com/justcommit/backend/gateway/ratelimit/ClientIpKeyResolver.java#L23-L31)). Nginx가 `X-Forwarded-For`를 실제 접속 IP 하나로 덮어써서 넘기므로, 사용자가 헤더를 꾸며도 다른 IP로 세지 않습니다.
- **회원 ID는 인증 필터가 기록한 값입니다** ([MemberKeyResolver](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/gateway/src/main/java/com/justcommit/backend/gateway/ratelimit/MemberKeyResolver.java#L18-L21)).
- **카카오 로그인 시작(`/oauth2/authorization/kakao`)은 일부러 제한하지 않습니다.** 카카오 인증 화면으로 보내기만 해서 우리 쪽 비용이 거의 없고, 브라우저가 페이지를 이동하는 흐름이라 429가 나면 사용자에게 JSON 오류 화면이 그대로 보입니다.
- 위 경로 밖에는 기본 제한이 없습니다.

### 5.4 타임아웃과 연결 풀

| 항목 | 값 | 설정 |
| --- | --- | --- |
| 서비스 연결 | 1초 | [application.yml L32-L42](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/gateway/src/main/resources/application.yml#L32-L42) |
| 응답 (기본) | 10초 | 〃 |
| 응답 (경로별) | 탈퇴 20초 · 챗봇 20초 · 결제 승인 65초 · 웹훅 5초 · 알림 SSE 끔 | 라우트의 `metadata.response-timeout` |
| 연결 풀 | 서비스 주소마다 · 파드마다 100개, 자리가 없으면 1초 기다린 뒤 503 | `pool.type: fixed` |

알림 SSE(`notifications/subscribe`)는 연결을 계속 열어 두므로 notification 쪽 풀 자리를 하나씩 차지합니다. 파드가 2개라 동시 구독은 최대 200입니다.

챗봇의 20초는 **응답 헤더가 올 때까지**만 잽니다. 스트리밍(`chatbot/messages/stream`)은 검색이 끝나면 헤더를 먼저 보내므로, 그 뒤 답변이 흘러나오는 시간은 ai 서비스의 스트림 제한이 정합니다. SSE 조각은 Gateway가 모으지 않고 받는 대로 넘기며, Nginx 버퍼링을 끄는 `X-Accel-Buffering` 헤더도 그대로 전달합니다.

### 5.5 CORS와 X-Forwarded 헤더

- **CORS**는 Gateway에서만 처리합니다([application.yml L22-L30](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/gateway/src/main/resources/application.yml#L22-L30)). 지금 프론트는 같은 출처(운영 Nginx · 로컬 Vite 프록시)라 실제로 쓰이지 않지만, 프론트 주소가 갈라지면 `CORS_ALLOWED_ORIGINS`만 바꾸면 됩니다. 401 응답에도 허용 헤더가 붙어 브라우저가 오류 본문을 읽을 수 있습니다.
- **X-Forwarded-Proto · Host · Port**는 믿는 프록시(같은 서버의 Nginx)가 보낸 것만 서비스까지 넘깁니다(`trusted-proxies`, [L19](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/gateway/src/main/resources/application.yml#L19)). 이것이 없으면 member가 카카오 로그인 redirect 주소를 내부 주소로 만들었습니다(#551).

### 5.6 배포와 메모리

| 항목 | 값 |
| --- | --- |
| 실행 | K3s Deployment 파드 2개, 롤링 배포(새 파드가 준비된 뒤 옛 파드를 내림) ([gateway.yaml L10](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/deploy/k3s/gateway.yaml#L10)) |
| 메모리 | 컨테이너 한도 512Mi, 힙 최대 45%(약 230MiB), Netty 다이렉트 메모리 64MiB ([gateway.yaml L45-L52](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/deploy/k3s/gateway.yaml#L45-L52)) |
| 배포 | CD가 `kubectl set image`로 커밋 태그 이미지로 바꿉니다 → [[서버 구성 · 배포|infra-서버-구성-및-배포]] |

힙을 45%로 둔 이유는 과부하 때 두 파드가 같이 OOMKilled된 일 때문입니다 → [[트러블슈팅: Gateway 과부하 OOMKilled|infra-트러블슈팅-Gateway-과부하-OOMKilled]].

## 6. 예외 처리 및 엣지 케이스

라우팅 중 생긴 오류는 [GatewayExceptionHandler L56-L85](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/gateway/src/main/java/com/justcommit/backend/gateway/error/GatewayExceptionHandler.java#L56-L85)가 상태 코드를 정합니다.

| 상황 | 응답 | 프론트가 할 일 |
| --- | --- | --- |
| 서비스가 꺼져 연결 못 함 · 연결 1초 초과 | 503 `SERVICE_UNAVAILABLE` | 요청이 서비스에 안 갔으니 다시 시도해도 안전 |
| 연결 풀 자리 대기 1초 초과 | 503 `SERVICE_UNAVAILABLE` | 같음 |
| 응답 시간 초과 | 504 `GATEWAY_TIMEOUT` | 서비스가 처리했을 수도 있음 → 다시 보내지 말고 처리 내역 확인 |
| 응답 받는 중 연결 끊김 | 502 `BAD_GATEWAY` | 결과 불명 → 처리 내역 확인 |
| 등록 안 된 경로(`/internal/**` 포함) | 404 `RESOURCE_NOT_FOUND` | |
| 요청 수 초과 | 429 `TOO_MANY_REQUESTS` | 잠시 뒤 다시 |
| 그 밖 | 500 `INTERNAL_ERROR` + 에러 로그 | |

응답 형식은 서비스 오류와 같습니다.

```json
{
  "status": 504,
  "code": "GATEWAY_TIMEOUT",
  "message": "처리 결과를 확인하지 못했습니다. 잠시 후 처리 내역을 확인해 주세요."
}
```

- 연결 풀 자리 대기 초과는 내부적으로 「시간 초과」 예외의 한 종류라, 그대로 두면 504로 분류됩니다. 요청이 서비스에 가지 않았으므로 503이 맞아 클래스 이름으로 먼저 걸러 냅니다(#661).
- SSE처럼 응답을 이미 보내기 시작한 뒤 끊기면 상태 코드를 바꿀 수 없어 연결만 끝냅니다.
- 요청 수 제한용 Redis를 못 읽으면 SCG 기본대로 제한 없이 통과합니다. 토큰 폐기 확인(503, fail-closed)과 반대입니다.

## 7. 테스트 및 검증 결과

통합 테스트는 실제 Gateway를 띄우고, 뒤의 서비스는 WireMock(정해 둔 응답을 돌려주는 가짜 HTTP 서버)으로, Redis는 Testcontainers(테스트 때 Docker 컨테이너를 띄우는 도구)로 띄워 확인합니다.

| 테스트 | 확인하는 것 |
| --- | --- |
| `JwtAuthenticationIntegrationTest` | 정상 · 없음 · 만료 · 위조 · 가입 토큰, 로그아웃 · 탈퇴 후 토큰, `/internal/**` 404, ADMIN 403, 공개 경로 |
| `RedisDownIntegrationTest` | Redis 장애 때 보호 경로 503, 공개 경로는 통과 |
| `RateLimitAndCorsIntegrationTest` | 로그인 · 인증번호 · 가입 계정 안내 IP 제한, 챗봇 회원 제한, CORS |
| `ServiceFailureIntegrationTest` | 503 · 504 · 502 분류, 탈퇴 20초 라우트 |
| `ConnectionPoolFullIntegrationTest` | 풀이 차면 503, 서비스에 안 감 |
| `ForwardedHeadersIntegrationTest` · `UntrustedProxyIntegrationTest` | 믿는 프록시의 X-Forwarded만 전달 |
| `KakaoUnlinkWebhookRouteIntegrationTest` · `ReviewRouteIntegrationTest` · `ChatbotStreamRouteIntegrationTest` | 웹훅 · 리뷰 공개 경로, SSE 조각 즉시 전달 |

| 시나리오 | 환경 · 방법 | 결과 | 근거 |
| --- | --- | --- | --- |
| Gateway 테스트 전체 | 정리 기준 커밋, 로컬 `./gradlew :gateway:test` (Docker) | 통과 (48개, 실패 0) | 이 문서 작성 때 실행 |
| 과부하 재측정 | 운영, 둘러보기 160 rps · 섞어서 40 (2026-11-27) | 통과 (OOMKilled 0, 넘치는 요청은 503) | [[트러블슈팅: Gateway 과부하 OOMKilled|infra-트러블슈팅-Gateway-과부하-OOMKilled]] |

## 8. 한계 및 개선 사항

| 한계 | 내용 |
| --- | --- |
| 공개 경로를 두 곳에서 관리 | Gateway `PublicPaths`와 각 서비스 Security 설정이 같아야 합니다. 한쪽만 바꾸면 401이 나거나 검사 없이 통과합니다. 서로 같은지 자동으로 확인하는 장치는 없습니다. |
| 알림 SSE가 연결 풀을 차지 | 동시 구독이 200을 넘으면 notification 쪽 요청도 503이 날 수 있습니다. 구독이 늘면 풀 크기를 경로별로 나누는 것을 검토합니다. |
| 기본 요청 수 제한 없음 | 위 일곱 경로 밖에는 제한이 없습니다. 카카오 로그인 시작은 브라우저 이동 흐름이라 일부러 제한하지 않았습니다(#765). |
| 준비 확인이 포트만 봄 | K3s readiness가 8080이 열렸는지만 봅니다. actuator 헬스 경로로 바꿀 수 있습니다. |

## 9. 참고 자료

- 레포 문서: [gateway 서비스 카드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docs/services/gateway.md) · [인증 규칙](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docs/conventions/auth.md) · [장애 처리 값](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docs/conventions/resilience.md) · [외부 API 목록](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docs/reference/external-apis.md)
- 결정: [ADR 0001 SCG + RS256 이중 검증](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docs/decisions/0001-scg-rs256-double-validation.md) · [ADR 0011 서킷 브레이커 미사용](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docs/decisions/0011-no-circuit-breaker.md) · [ADR 0014 Gateway · market 파드 2개](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docs/decisions/0014-gateway-market-k3s-two-pods.md)
- 관련 Wiki: [[Spring Security · JWT 인증인가 설계|Spring-Security-·-JWT-인증인가-설계]] · [[서버 구성 · 배포|infra-서버-구성-및-배포]] · [[트러블슈팅: Gateway 과부하 OOMKilled|infra-트러블슈팅-Gateway-과부하-OOMKilled]]
- 공식 문서: [Spring Cloud Gateway (Server WebFlux)](https://docs.spring.io/spring-cloud-gateway/reference/spring-cloud-gateway-server-webflux.html)
