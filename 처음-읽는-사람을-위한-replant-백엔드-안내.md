> **대상:** 이 프로젝트를 처음 보는 팀원 · 멘토 · 리뷰어
>
> **읽는 시간:** 10분 안팎. 다 읽으면 전체 구조를 알고, 다음에 무엇을 읽을지 고를 수 있습니다.
>
> **기준:** develop 브랜치의 `docs/` (2026.12.02)

## 1. replant는 무엇인가

replant는 직접 키운 식물을 사고파는 C2C 식물 마켓입니다. 세미 프로젝트에서는 Spring Modulith 모놀리스 하나로 만들었고, 최종 프로젝트에서 서비스 8개로 나눴습니다. 서비스마다 DB를 따로 쓰고, 서비스끼리는 REST와 Kafka 이벤트로 주고받습니다.

## 2. 한눈에 보는 구성

서버는 2대입니다. 앱 서버(t3.large)에 Nginx · Gateway · 서비스가 있고, 데이터 서버(t3.medium)에 DB · Kafka · 검색 · 관측 도구가 있습니다.

```mermaid
flowchart LR
    B[브라우저] -->|HTTPS · HTTP/2| N[Nginx]
    subgraph APP[앱 서버 t3.large]
        N --> G[Gateway<br/>K3s 파드 2개]
        G --> MK[market<br/>K3s 파드 2개]
        G --> AI[ai<br/>K3s 1~2개]
        G --> CS[member · product · payment<br/>settlement · notification<br/>compose]
        RD[(Redis)]
        AL[Alloy<br/>로그 · 지표 · 추적 수집]
        EX[404-express 모의 택배사<br/>503-bank 모의 은행]
    end
    subgraph DATA[데이터 서버 t3.medium]
        PG[(PostgreSQL<br/>서비스별 DB + pgvector)]
        KF[(Kafka)]
        OS[(OpenSearch)]
        OBS[Loki · Prometheus · Tempo<br/>→ Grafana]
    end
    G -.토큰 폐기 확인 · 요청 수 제한.-> RD
    MK --> PG
    CS --> PG
    AI --> PG
    AI <--> KF
    MK <--> KF
    CS <--> KF
    CS -->|상품 검색| OS
    MK --> EX
    AL --> OBS
```

- **K3s와 compose:** 여러 개 띄워야 하는 Gateway · market과 부하에 따라 늘리는 ai는 K3s(가벼운 쿠버네티스)로, 나머지 5개는 docker compose로 띄웁니다.
- **DB:** PostgreSQL 인스턴스 하나 안에서 서비스마다 DB와 계정을 따로 씁니다(`member_db` · `market_db` 등). 다른 서비스의 DB를 직접 읽지 않습니다.
- **Grafana:** `https://replant.kro.kr/grafana/` 로 엽니다. 로그인이 필요합니다.

## 3. 서비스 8개

| 서비스 | 맡는 일 | 먼저 읽을 곳 |
| --- | --- | --- |
| gateway | 모든 외부 요청의 입구. 라우팅 · 1차 인증 · 요청 수 제한 · 장애 격리 | [[Gateway 설계 및 구현|gateway-Gateway-설계-및-구현]] |
| member | 회원 · 로그인 · 토큰 발급 · 회원 이벤트 | [[Spring Security · JWT 인증인가 설계|Spring-Security-·-JWT-인증인가-설계]] |
| product | 상품 · 품종 · 검색(OpenSearch) · 사진 자동 검수 | [[product 서비스 개요|product-서비스-개요]] |
| market | 장바구니 · 주문 · 배송 · 반품 · 리뷰. 주문 Saga를 지휘 | [[택배 예약 큐|market-택배-예약-큐-설계-및-구현]], [market 카드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/services/market.md) |
| payment | 예치금(토스로 충전) · 결제 · 환불 · 정산금 지급 | [payment 카드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/services/payment.md) |
| settlement | 판매자 정산 · 매일 정산 대사 | [settlement 카드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/services/settlement.md) |
| notification | 알림 저장 · SSE로 실시간 전달 | [notification 카드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/services/notification.md) |
| ai | 품종 의미 검색 · 추천 · 챗봇 | [[품종 의미 검색 · 챗봇 (RAG)|ai-품종-의미-검색-및-챗봇-RAG-설계-및-구현]] |

## 4. 요청 한 번이 지나는 길: 식물 하나 사기

구매자가 식물을 사서 판매자가 돈을 받기까지입니다. **REST**는 결과를 바로 받아야 하는 호출이고, **이벤트**는 Kafka로 알리고 받는 쪽이 따로 처리하는 것입니다.

| 단계 | 일어나는 일 | 누가 · 어떻게 |
| --- | --- | --- |
| 1 | 장바구니에 담고 배송지를 고르면 배송비를 미리 계산합니다 | market |
| 2 | 주문을 만들고 상품을 예약합니다(다른 사람이 못 사게 잡아 둠) | market → product **REST** |
| 3 | 예치금에서 결제 금액을 뺍니다 | market → payment **REST** |
| 4 | 결제가 끝나면 상품이 판매 완료되고 판매자에게 「수락해 주세요」 알림이 갑니다 | market **이벤트** → product · notification |
| 5 | 판매자가 수락하면 배송이 만들어지고, 택배 예약 큐가 택배사에 수거를 예약합니다 (24시간 무응답이면 자동 거절 · 환불) | market → 404-express |
| 6 | 배송 단계는 택배사가 웹훅으로 알려 주고, 배송 완료가 됩니다 | 404-express → market |
| 7 | 구매자가 구매 확정합니다 (안 하면 배송 완료 72시간 뒤 자동) | market **이벤트** `PurchaseConfirmed` |
| 8 | 정산이 만들어지고, 10초 주기 정산 지급 큐가 판매자 예치금으로 보냅니다 | settlement → payment **REST**, 알림 **이벤트** |

중간에 실패하면 앞 단계를 되돌립니다(Saga). 예를 들어 결제가 거절되면 상품 예약을 풀고, 판매자가 거절하면 환불한 뒤 상품을 다시 팝니다. 자세한 분기는 [주문 · 결제 흐름](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/flows/order-payment.md)과 [구매 확정 → 정산](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/flows/confirm-settlement.md)에 있습니다.

## 5. 꼭 알아야 할 용어

| 용어 | 뜻 |
| --- | --- |
| Gateway | 외부 요청을 받아 인증하고 알맞은 서비스로 보내는 입구 |
| Saga | 여러 서비스에 걸친 작업을 단계별로 하고, 실패하면 앞 단계를 되돌리는 방식 |
| Outbox | 업무 데이터와 같은 트랜잭션으로 이벤트를 표에 저장해 두고 나중에 발행하는 방식. 이벤트가 사라지지 않게 함 |
| DLT | 재시도해도 처리하지 못한 이벤트가 모이는 토픽(`원래토픽.DLT`). 들어오면 알림이 감 |
| 멱등 키 | 같은 요청이 두 번 와도 한 번만 처리하게 하는 업무 ID(`Idempotency-Key`) |
| 회원 복제본 | 다른 서비스가 회원 이벤트로 채워 두는 회원 정보 사본. member를 매번 부르지 않으려고 둠 |
| 판매자 주문 | 한 주문을 판매자별로 나눈 단위. 배송 · 정산 · 리뷰의 기준 |
| 예치금 | 회원 지갑 잔액. 결제는 예치금으로 하고, 충전은 토스로 함 |
| K3s · 파드 | 가벼운 쿠버네티스와 그 실행 단위. 파드를 여러 개 띄워 하나가 죽어도 응답함 |
| SSE | 서버가 브라우저로 계속 알림을 보내는 연결. 안 읽은 알림 수와 챗봇 답변 스트리밍에 씀 |
| Flyway | DB 표를 버전별 SQL 파일로 만들고 바꾸는 도구. 서비스가 시작할 때 실행됨 |
| ADR | 「왜 이렇게 정했나」를 남긴 설계 결정 기록(`docs/decisions/`) |

더 많은 용어와 별칭은 [용어집](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/glossary.md)에 있습니다.

## 6. 목적별 읽는 순서

| 알고 싶은 것 | 읽는 순서 |
| --- | --- |
| 전체 구조 | 이 페이지 → [[서버 구성 · 배포|infra-서버-구성-및-배포]] 1~2절 → [[모노레포 구성 기록|모노레포(Gradle-멀티-프로젝트)-구성-기록]] |
| 요청이 들어오는 입구 | [[Gateway 설계 및 구현|gateway-Gateway-설계-및-구현]] |
| 로그인 · 인증 | [[Spring Security · JWT 인증인가 설계|Spring-Security-·-JWT-인증인가-설계]] 1~3절 → [[카카오 소셜 로그인|카카오-소셜-로그인-및-연결-해제-웹훅-구현-기록]] 1~2절 |
| 회원 탈퇴 · 계좌 변경 · 인증 메일 | 페이지가 길어(1,300~2,200줄) 「1. 구현 배경」과 「2. 전체 처리 흐름」 절만 먼저 읽고, 필요한 절로 갑니다: [[회원 탈퇴|회원-탈퇴-및-개인정보-익명화-·-재가입-제한]] · [[계좌 변경|계좌-변경-및-HMAC-기반-중복-검증]] · [[인증 메일 비동기 발송|인증-메일-비동기-발송-설계-및-구현]] |
| 거래 · 배송 | 위 4절 → [[택배 예약 큐|market-택배-예약-큐-설계-및-구현]] → [[거래 리뷰|market‐거래-리뷰-설계-및-구현]] |
| 이벤트 · 데이터 정합성 | [[공통 Outbox 모듈 코드 리뷰|공통-Outbox-모듈-멘토링-코드-리뷰]] → [[product 이벤트와 트랜잭션 설계|product-이벤트와-트랜잭션-설계]] |
| 검색 · 사진 검수 · AI | [[product 서비스 개요|product-서비스-개요]] → [[상품 검색 (OpenSearch)|product-상품-검색-OpenSearch-설계-및-구현]] → [[사진 자동 검수|product-상품-사진-자동-검수-설계-및-구현]] → [[품종 의미 검색 · 챗봇|ai-품종-의미-검색-및-챗봇-RAG-설계-및-구현]] |
| 운영 · 장애 대응 | [[관측 구성|infra-관측-구성-설계-및-구현]] 1~2절 → 트러블슈팅 페이지들 (사이드바 각 묶음의 「트러블슈팅」) |

각 페이지 첫머리의 「범위」나 「목차」를 보고 필요한 절만 읽어도 됩니다. 구현 기록은 근거 링크(커밋 · PR)가 많은데, 처음 읽을 때는 링크를 따라가지 않아도 내용을 이해할 수 있게 썼습니다.

## 7. 팀 노션의 입문 문서

팀 노션에도 처음 보는 사람용 문서가 있습니다(팀원 계정으로만 열립니다).

| 문서 | 내용 |
| --- | --- |
| [배송 흐름 (처음 보는 사람용)](https://app.notion.com/p/d588c1128571483ead7f62557b1402d4) | 배송 상태 · 택배 예약 · 취소 · 반품 흐름 |
| [인프라 안내 (처음 보는 사람용)](https://app.notion.com/p/e1dfd15a9b134d238d79b56ea9ab377e) | 서버 구성 · 요청 경로 · 배포 · 비밀값 · 관측, 첫날 따라 하기 |

## 8. 설계의 원본은 `docs/`

정책 · 설계 · 값(토픽 · 포트 · 타임아웃)의 원본은 레포의 `docs/`입니다. 이 Wiki는 「왜 이렇게 만들었고 어떻게 검증했는지」를 기록하는 곳이고, 지금 규칙이 궁금하면 `docs/`를 봅니다. 할 일에 맞는 문서는 [AGENTS.md 「문서 지도」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/AGENTS.md#문서-지도)에서 찾고, 「왜 이렇게 정했지?」는 [ADR 목록](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions)에서 찾습니다.
