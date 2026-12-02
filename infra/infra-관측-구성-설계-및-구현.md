> **담당 범위:** 설계 · 구현 · 운영 반영
>
> **대상:** `common/common-logging`, `common/common-messaging-outbox`(traceparent), `deploy/observability/`, `.mcp.json` · `.claude/skills/grafana-summary`
>
> **관련 Issue·PR:** [#301](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/301)(CD · 관측) · [#540](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/540)(로그 · 지표 · 알림) · [#565](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/565)(Tempo 분산 추적) · [#678](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/678)(Claude Code AI 요약) · [#682](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/682)(Grafana HTTPS 공개) · [#738](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/738)(추적 꼬리 샘플링) · [#739](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/739) · [#740](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/740)(외부 생존 확인) · [#745](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/745)(관측 설정 자동 반영) · [#747](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/747)(Alloy 메모리 한도)
>
> **정리 기준:** [`a53b5e4a`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/a53b5e4a89f7a2773b8daf5fea98179bf219a48c) (develop, 2026-12-02). 2026-11-27 이전 내용의 근거 링크는 그때 기준 커밋 `ab822eb4`를 그대로 가리킵니다.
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
8. [트러블슈팅](#8-트러블슈팅)
9. [한계 및 개선 사항](#9-한계-및-개선-사항)
10. [참고 자료](#10-참고-자료)

---

## 1. 구현 배경 및 주요 작업

서비스가 8개로 나뉘면서 한 요청의 로그가 여러 서비스와 두 대의 서버에 흩어지게 됐습니다. 장애를 알아채고 원인을 좇으려면 로그 · 지표를 한곳에서 보고, 이상이 생기면 팀 메신저로 알림을 받아야 했습니다. 데이터 서버(t3.medium)에는 PostgreSQL · Kafka · OpenSearch가 이미 올라가 있어 관측 도구에 쓸 수 있는 메모리가 넉넉하지 않았습니다([ADR 0008](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/decisions/0008-observability-loki-prometheus.md#L6-L16)).

그래서 Grafana 계열 도구(Alloy · Loki · Prometheus · Grafana)로 로그 · 지표 · 알림을 먼저 구성하고, 부하 테스트에서 구간별 지연을 보여 주기 위해 Tempo 분산 추적을 더했습니다. 이어서 팀원이 Grafana 안에서 AI가 만든 로그 요약을 보고, 서버 키 없이 브라우저로 Grafana에 접속하도록 바꿨습니다. 그 뒤 추적 저장량을 꼬리 샘플링으로 줄이고, 서버 밖에서 공개 주소를 확인하는 외부 생존 확인을 더했습니다.

| 날짜 | 작업 | PR |
| --- | --- | --- |
| 2026-11-19 | Alloy · Loki · Prometheus · Grafana, `common-logging` 모듈, 대시보드 · 알림 규칙 · Slack 연결 | [#540](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/540) |
| 2026-11-20 | Tempo 분산 추적, REST · Kafka(Outbox) `traceparent` 전파, Loki ↔ Tempo 연결 | [#565](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/565) |
| 2026-11-27 | Claude Code + Grafana MCP로 로그 조회 · AI 요약 주석, 대시보드 「AI 요약」 패널 | [#678](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/678) |
| 2026-11-27 | Grafana 12.4.15 업그레이드, `/grafana/` 하위 경로로 HTTPS 공개 | [#682](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/682) |
| 2026-12-02 | 추적을 Alloy 꼬리 샘플링으로 줄임(오류 · 5xx · 느린 요청은 전부, 나머지 10%) | [#738](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/738) |
| 2026-12-02 | 외부 생존 확인: 데이터 서버 blackbox-exporter, 알림 「외부 접속 실패」, 외부 무료 모니터 | [#739](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/739) · [#740](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/740) |
| 2026-12-02 | 관측 설정을 머지 뒤 서버에 자동 반영(「Observability Deploy」, 데이터 서버 러너), 앱 서버 Alloy 메모리 한도 256 → 384Mi | [#745](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/745) · [#747](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/747) |

## 2. 요구사항 및 정책

설계 원본은 [관측 문서](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/observability.md)입니다.

| 도구 | 역할 | 보관 |
| --- | --- | --- |
| Alloy (앱 서버) | 로그 · 지표 · 추적을 수집합니다. | — |
| Loki | 로그를 저장합니다. | 14일 |
| Prometheus | 지표를 저장합니다. | 7일 |
| Tempo | 분산 추적을 저장합니다. 서비스는 모든 요청을 보내고, Alloy가 오류 · 5xx · 500ms 넘는 요청은 전부, 나머지는 10%만 남깁니다([ADR 0036](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/docs/decisions/0036-tail-sampling-alloy.md#L10-L19)). | 3일 |
| Grafana | 대시보드와 알림을 맡고, 알림은 Slack으로 보냅니다. | — |
| blackbox-exporter (데이터 서버) | 공개 주소를 인터넷 쪽에서 30초마다 열어 봅니다. | — |

| 정책 | 내용 |
| --- | --- |
| 로그 형식 | 운영은 JSON(ECS, Spring Boot 내장 structured logging), 로컬은 텍스트로 남깁니다. |
| 로그 금지 값 | 이름 · 전화 · 주소 · 이메일 · 계좌 · 비밀번호 · 토큰 · 결제 키 · 쿼리스트링을 남기지 않습니다 ([관측 「로그」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/observability.md#L31-L42)). |
| 추적 연결 | 로그에 `[traceId-spanId]`를 남기고, Grafana에서 로그 ↔ 추적을 traceId로 오갑니다. |
| 포트 | 앱 서버에는 들어오는 포트를 더 열지 않습니다. 데이터 서버는 인터넷에 공개하는 포트가 없습니다. |
| 접속 | 팀원은 개인 Grafana 계정(Viewer)으로 HTTPS에서 로그인합니다. 익명 접속과 가입은 막습니다. |
| 알림 시간 | 시간과 관계없이 항상 보냅니다. 두 서버가 24시간 켜져 있기 때문입니다([관측 「알림 규칙」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/docs/infra/observability.md#L96)). |

알림 규칙은 23개입니다([관측 「알림 규칙」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/docs/infra/observability.md#L70-L98)).

| 묶음 | 알림 |
| --- | --- |
| 서비스 · 서버 | 서비스 다운, 외부 접속 실패, 5xx 급증, 디스크 80%, 메모리(앱 서버 컨테이너 · 데이터 서버) |
| 메시징 | Outbox 대기, Outbox 발행 포기, DLT 유입 |
| 업무 상태 | 배송 예약 · 취소 지연, 정산 지급 지연, 정산 대사 불일치 · 실행 실패 · 미실행, 판매자 주문 대사 불일치 · 실행 실패 · 미실행, 결제 확인 필요 주문, 인출 확인 필요, 인출 결과 불명 지연, 은행 인증 실패, 카카오 연결 해제 웹훅 저장 실패 · 처리 멈춤 |

판매자 주문 대사 · 인출 · 은행 인증 알림 6개는 develop에 먼저 들어갔지만, 데이터 서버 체크아웃이 갱신되지 않아 2026-12-02에야 운영에서 켜졌습니다([트러블슈팅: 데이터 서버 관측 설정 미반영](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%84%9C%EB%B2%84-%EA%B4%80%EC%B8%A1-%EC%84%A4%EC%A0%95-%EB%AF%B8%EB%B0%98%EC%98%81)).

## 3. 설계 및 기술적 의사결정

### 3.1 로그 저장소는 Loki

로그 저장소로 Loki를 골랐습니다. ELK나 로그용 OpenSearch보다 메모리를 적게 쓰고, traceId만으로도 한 요청을 여러 서비스 로그에서 이어 볼 수 있기 때문입니다([ADR 0008](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/decisions/0008-observability-loki-prometheus.md#L14-L23)). 처음에는 서버 메모리를 아끼려고 분산 추적(Tempo · Zipkin)도 뺐습니다.

### 3.2 분산 추적은 Tempo로 추가

부하 테스트에서 요청 하나가 Gateway · 서비스 · 서비스 간 호출 · DB · 외부 API 중 어느 구간에서 느려지는지 보여 줘야 했고, 로그의 traceId만으로는 구간별 시간을 한눈에 볼 수 없었습니다. 그래서 ADR 0008의 구성은 그대로 두고 Tempo를 더했습니다([ADR 0027](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/decisions/0027-tempo-distributed-tracing.md#L6-L24)).

| 안 | 결과 | 이유 |
| --- | --- | --- |
| Tempo | 채택 | 이미 쓰는 Alloy · Loki · Grafana와 같은 계열이라 수집기를 새로 들이지 않고, Grafana 한 화면에서 지표 → 추적 → 로그로 이어 봅니다. 검색 인덱스를 거의 만들지 않아 가볍습니다. |
| 로그 traceId만 유지 | 제외 | 구간별 지연을 보여 줄 수 없습니다. |
| Jaeger | 제외 | 제대로 쓰려면 Elasticsearch · OpenSearch 저장소가 필요합니다. 상품 검색용 OpenSearch에 넣으면 검색 성능 측정이 흐려집니다. |
| Zipkin | 제외 | 기능이 적고 Grafana · Loki 연결이 약합니다. |

처음에는 트래픽이 적다고 보고 모든 요청을 추적했습니다. 2026-12-02부터는 저장량을 줄이려고 앱 서버 Alloy에서 꼬리 샘플링을 합니다. 추적이 끝난 뒤 결과를 보고 고르므로 오류 · 느린 요청은 빠짐없이 남고, 정상 요청은 10%만 남습니다([ADR 0036](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/docs/decisions/0036-tail-sampling-alloy.md#L6-L31)). 같은 데이터로 잰 결과 Tempo가 받는 span은 절반으로 줄었습니다. 선택 이유와 전후 측정은 [infra 추적 꼬리 샘플링 도입과 전후 측정](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%EC%B6%94%EC%A0%81-%EA%BC%AC%EB%A6%AC-%EC%83%98%ED%94%8C%EB%A7%81-%EB%8F%84%EC%9E%85%EA%B3%BC-%EC%A0%84%ED%9B%84-%EC%B8%A1%EC%A0%95)에 정리했습니다.

### 3.3 앱 서버는 밀어 넣는 방식

앱 서버의 Alloy가 로그 · 지표 · 추적을 모아 데이터 서버로 보냅니다(지표는 Prometheus `remote_write`). Prometheus가 앱 서버를 긁으러 오지 않으므로 앱 서버에 들어오는 포트를 더 열지 않아도 됩니다. 데이터 서버의 exporter(node · postgres · kafka)는 Prometheus가 직접 읽습니다([PR #540](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/540)).

### 3.4 AI 요약은 Claude Code + Grafana MCP

알림이 「원인 후보」까지 알려 주게 하려는 작업(#668)에서, 처음에는 알림이 오면 AI가 요약해 Slack에 붙이려 했습니다. 진행 중에 팀원이 Grafana 안에서 요약을 보고 싶다는 요구와 Claude API 사용료가 부담이라는 조건이 더해져, Claude Code에 Grafana 공식 MCP 서버를 연결하고 요약을 Grafana 주석으로 남기기로 결정했습니다([ADR 0034](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/decisions/0034-grafana-ai-summary-claude-code-mcp.md#L6-L29)).

| 안 | 결과 | 이유 |
| --- | --- | --- |
| Claude Code + Grafana MCP → 주석 | 채택 | Claude 구독 안에서 동작해 API 키 · 별도 결제가 없고, 결과를 Grafana 주석 목록 패널로 봅니다. 플러그인 · 새 컨테이너가 필요 없습니다. |
| 알림 웹훅 → 요약 프로그램(Claude API) → Slack | 제외 | 결과를 Grafana가 아닌 Slack에서 보고, API 사용료가 듭니다. |
| Grafana LLM 플러그인 + Ask O11y | 제외 | Grafana 13 이상이 필요하고(데이터 소스 플러그인마다 프로세스가 떠 메모리가 크게 늘어남), 외부 회사 0.x 플러그인이며 API 사용료가 듭니다. |
| Grafana Assistant | 제외 | Grafana Cloud 전용입니다. |

### 3.5 Grafana는 하위 경로로 HTTPS 공개

Grafana는 처음에 SSH 터널로만 접속했습니다. AI 요약을 팀원이 보게 되면서, 보기만 하려는 팀원도 서버 키와 자기 IP의 SSH 허용이 필요해졌습니다. 그래서 앱 서버 Nginx가 `https://<서비스 도메인>/grafana/`를 데이터 서버 Grafana로 넘기도록 바꿨습니다([ADR 0035](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/decisions/0035-grafana-https-subpath.md#L6-L29)).

| 안 | 결과 | 이유 |
| --- | --- | --- |
| 기존 Nginx의 하위 경로 `/grafana/` | 채택 | 새 도메인 · 인증서 없이 기존 Let's Encrypt 인증서를 쓰고, 데이터 서버에는 여전히 인터넷 공개 포트가 없습니다. |
| SSH 터널 + 팀원 IP 유지 | 제외 | IP가 자주 바뀌어 보안 그룹을 계속 고쳐야 하고, 보기만 할 사람에게 서버 키가 퍼집니다. |
| 새 하위 도메인 | 제외 | DNS · 인증서를 하나 더 관리해야 합니다. |
| 데이터 서버에 Nginx를 두고 443 공개 | 제외 | DB · Kafka가 있는 서버에 인터넷 공개 포트가 생깁니다. |
| AWS Session Manager 포트 포워딩 | 제외 | 허용 서비스 밖이고 팀원마다 IAM · 에이전트 설정이 필요합니다. |

인터넷에 내놓기 전에 Grafana를 12.0.0에서 보안 패치가 이어지는 12.4.15로 올렸습니다. 12.0 계열은 2026-02(12.0.10) 이후 패치가 없기 때문입니다.

### 3.6 외부 생존 확인은 데이터 서버 blackbox + 외부 무료 모니터

기존 「서비스 다운」은 서버 안에서 잰 지표로 판단합니다. 앱 서버가 통째로 죽으면 지표가 끊겨 이 알림도 울리지만, 앱 서버 Nginx · 인증서 · DNS만 망가지면 서비스는 살아 있어 아무 알림도 오지 않습니다. 또 데이터 서버가 죽으면 Grafana도 함께 멈춥니다. 그래서 공개 주소를 밖에서 여는 확인을 두 겹으로 더했습니다([#669](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/669)).

| 안 | 결과 | 이유 |
| --- | --- | --- |
| 데이터 서버 blackbox-exporter → 기존 Grafana 알림 | 채택 | 레포 안 설정만으로 끝나고, 30초 주기라 2~3분 안에 Slack으로 알립니다. 앱 서버와 다른 서버에서 인터넷 쪽으로 열어 DNS · 인증서 · Nginx · Gateway를 함께 확인합니다. |
| 외부 무료 모니터(UptimeRobot) | 채택(예비) | 데이터 서버가 죽어 Grafana가 멈춘 경우만 맡습니다. 무료 플랜은 Slack 연동이 없어(유료 Solo부터) 인프라 담당이 이메일 · 앱 푸시로 받습니다. |
| GitHub Actions 스케줄 | 제외 | 같은 날 다른 정기 워크플로가 5시간 넘게 실행되지 않은 일이 있어, 알림 시간을 보장할 수 없습니다. |

알림은 운영 시간(09~18시)과 관계없이 항상 보냅니다. 계정 지침상 EC2 자동 실행은 09~18시지만, 실제로 두 서버는 24시간 켜져 있습니다.

## 4. 아키텍처 및 처리 흐름

### 4.1 수집 경로

```mermaid
flowchart LR
    subgraph APP[앱 서버]
        S[서비스 8개<br/>compose + K3s 파드]
        AL[Alloy]
        S -->|컨테이너 · 파드 로그| AL
        S -->|/actuator/prometheus| AL
        S -->|OTLP HTTP 추적| AL
        AL -->|cAdvisor · unix exporter| AL
        NG[Nginx /grafana/]
    end
    subgraph DATA[데이터 서버]
        LK[(Loki 14일)]
        PM[(Prometheus 7일)]
        TP[(Tempo 3일)]
        EX[node · postgres · kafka exporter]
        BB[blackbox-exporter]
        GF[Grafana]
    end
    AL -->|로그| LK
    AL -->|remote_write| PM
    AL -->|OTLP, 꼬리 샘플링 뒤| TP
    PM -->|scrape| EX
    PM -->|30초마다 probe| BB
    BB -.->|인터넷 쪽에서 HTTPS| NG
    UR[UptimeRobot 5분] -.->|/grafana/api/health · /| NG
    GF --> LK
    GF --> PM
    GF --> TP
    GF -->|알림| SL[Slack]
    U[팀원 브라우저] -->|HTTPS| NG --> GF
    CC[Claude Code + Grafana MCP] -->|조회 · 주석| NG
```

### 4.2 추적 전파

REST 호출은 Micrometer Tracing이 `traceparent` 헤더를 붙여 넘깁니다. Kafka 이벤트는 Outbox를 거쳐 나중에 발행되므로, 저장하는 순간의 `traceparent`를 Outbox 행에 남겨 두었다가 발행할 때 Kafka 헤더로 붙입니다. 받는 쪽 리스너가 이 헤더를 이어받아 같은 traceId로 처리하므로, Tempo에서 비동기 처리까지 한 줄로 이어집니다([PR #565](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/565)).

```mermaid
sequenceDiagram
    participant G as Gateway
    participant A as 서비스 A
    participant O as Outbox 행
    participant K as Kafka
    participant B as 서비스 B (리스너)
    participant T as Alloy → Tempo
    G->>A: REST (traceparent 헤더)
    A->>O: 이벤트 저장 + 지금의 traceparent
    O->>K: 커밋 직후 · 재전송 때 traceparent를 헤더로 발행
    K->>B: 메시지 + traceparent
    B->>B: 리스너 관측이 같은 traceId로 처리
    G-->>T: span (OTLP)
    A-->>T: span
    B-->>T: span
```

## 5. 주요 구현 내용

### 5.1 공통 모듈 `common-logging`

8개 서비스가 같은 관측 기본값을 쓰도록 `common-logging` 모듈을 만들었습니다. 이 모듈의 설정은 가장 낮은 우선순위로 들어가므로 서비스 `application.yml`에 같은 키가 있으면 서비스 값이 이깁니다([common-logging.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/common/common-logging/src/main/resources/common-logging.yml#L20-L31)).

```yaml
# common-logging.yml L20-31
  # 분산 추적 (ADR 0027 · 0036): 서비스는 모든 요청을 추적해 운영에서만 OTLP로 Alloy에 보내고, 남길지는 Alloy 꼬리 샘플링이 정한다.
  # 로컬은 받을 Alloy가 없어 기본으로 보내지 않음(traceId는 로그에 그대로 찍힘)
  tracing:
    sampling:
      probability: 1.0
    export:
      enabled: ${TRACING_EXPORT_ENABLED:false}
  opentelemetry:
    tracing:
      export:
        otlp:
          endpoint: ${OTLP_TRACING_ENDPOINT:http://localhost:4318/v1/traces}
```

| 설정 | 내용 |
| --- | --- |
| 지표 노출 | `health` · `prometheus`만 노출하고, `application` 태그와 `http.server.requests` 히스토그램(p95 · p99 계산용)을 켭니다. 지표는 API와 같은 8080에 열지만 서비스 포트는 인터넷에 열려 있지 않습니다. |
| 추적 | 서비스는 모든 요청을 추적하고(`probability: 1.0`), 운영에서만 `TRACING_EXPORT_ENABLED`로 OTLP 전송을 켭니다. 로컬은 받을 Alloy가 없어 기본으로 끕니다. 로그의 traceId는 모든 요청에 찍히고, Tempo에 남길지는 Alloy가 정합니다(5.3). |
| OTLP 범위 | OTLP로는 추적만 보냅니다. 지표는 Prometheus, 로그는 Alloy가 컨테이너 로그로 모읍니다. |
| Kafka | `spring.kafka.listener.observation-enabled`로 받은 메시지의 `traceparent`를 이어받습니다. |

### 5.2 Outbox의 traceparent

`CurrentTraceparent`가 지금 요청의 추적 정보를 W3C `traceparent` 형식으로 만들고, `OutboxPublisher`가 이벤트를 저장할 때 이 값을 함께 남깁니다. 스케줄러처럼 진행 중인 추적이 없으면 `null`을 돌려 헤더를 붙이지 않습니다([CurrentTraceparent.java](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/CurrentTraceparent.java#L8-L31), [OutboxAutoConfiguration.java#L43-L46](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/common/common-messaging-outbox/src/main/java/com/justcommit/backend/common/messaging/outbox/OutboxAutoConfiguration.java#L43-L46)).

```java
// CurrentTraceparent.java L22-31
@Override
public String get() {
  Span span = tracer.currentSpan();
  if (span == null) {
    return null;
  }
  TraceContext context = span.context();
  String flags = Boolean.TRUE.equals(context.sampled()) ? "01" : "00";
  return "00-" + context.traceId() + "-" + context.spanId() + "-" + flags;
}
```

### 5.3 앱 서버 수집 (Alloy)

| 대상 | 수집 방법 |
| --- | --- |
| compose · K3s 파드 로그 | 컨테이너 로그를 읽어 Loki로 보냅니다. |
| 서비스 지표 | `/actuator/prometheus`를 긁습니다. K3s 파드는 2개를 각각 파드 IP로 긁습니다. |
| 서버 지표 | Alloy 내장 `prometheus.exporter.unix`로 node-exporter와 같은 지표를 모읍니다. |
| 컨테이너 · 파드 메모리 | Alloy 내장 cAdvisor로 사용량 · 한도를 모읍니다. |
| 추적 | OTLP HTTP로 받아 꼬리 샘플링을 거친 뒤 배치로 묶어 Tempo에 넘깁니다. 첫 span을 받고 10초 기다려 같은 traceId를 모은 다음, span 상태 `ERROR` · 태그 `outcome=SERVER_ERROR` · 추적 전체 500ms 초과 중 하나라도 맞으면 남기고 나머지는 10%만 남깁니다. 판단을 기다리는 추적은 5천 건까지 메모리에 둡니다([config.alloy](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/deploy/observability/alloy/config.alloy#L29-L81)). |

Alloy 설정(`config.alloy`)이 바뀐 develop 머지는 「Observability Deploy」가 앱 서버 러너로 반영합니다. 서버 파일과 다르면 `alloy validate`로 검사하고, 바로 전 설정을 `config.alloy.prev`로 둔 뒤 내용을 덮어쓰고 `replant-alloy`를 재시작합니다([obs-deploy.yml L48-L79](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/.github/workflows/obs-deploy.yml#L48-L79)). Alloy 메모리 한도는 384m + `GOMEMLIMIT=320MiB`입니다([docker-compose.app.yml L156-L158](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docker-compose.app.yml#L156-L158)). 이 compose 파일은 자동 반영 대상이 아니라 바꾸면 서버에서 직접 반영합니다.

### 5.4 알림 규칙을 파일로 등록

알림 규칙 · 보내는 곳 · 정책은 Grafana 화면에서 만들지 않고 `deploy/observability/grafana/provisioning/alerting/`의 파일로 등록합니다. 같은 알림 이름 · 서비스 · 토픽 · 서버 · 상태는 한 메시지로 묶고, 해소되지 않으면 1시간마다 다시 보냅니다([policies.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/deploy/observability/grafana/provisioning/alerting/policies.yml#L8-L11), [rules.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/deploy/observability/grafana/provisioning/alerting/rules.yml)).

큐처럼 끝까지 재시도하는 작업(배송 예약 · 취소, 정산 지급)은 실패를 건마다 알리지 않습니다. 서비스가 「오래 남은 건 수」를 지표로 내고, 이 값이 1 이상인 동안 상태 기준으로 한 번 알린 뒤 1시간마다 반복합니다.

규칙 파일이 바뀐 develop 머지는 「Observability Deploy」가 데이터 서버 러너로 `~/replant`를 pull하고 Grafana를 재시작해 반영합니다([apply.sh](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/deploy/observability/apply.sh)). 이전에는 사람이 데이터 서버에서 `git pull` 뒤 재시작해야 운영에 반영됐습니다.

### 5.5 대시보드

대시보드 「replant MSA 측정」은 서비스 · 서버를 골라 보는 21개 패널로 시작했습니다([PR #540](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/540)). 「서버 CPU」 패널에는 CPU steal을 함께 표시합니다. 측정 중 steal이 오르면 t3 크레딧이 바닥나 AWS가 CPU를 묶은 것이므로 그 측정은 무효로 봅니다. 맨 위에는 AI 요약 주석 목록 패널(최근 20개)을 두었습니다([replant-msa.json](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/deploy/observability/grafana/dashboards/replant-msa.json)).

### 5.6 Claude Code AI 요약

레포의 `.mcp.json`이 Grafana 공식 MCP 서버(`grafana/mcp-grafana:2.3.0`)를 Docker로 띄우고, `/grafana-summary <서비스> <시간 범위>` 스킬이 Loki · Prometheus를 조회해 「무슨 일 · 원인 후보 · 근거」 초안을 만듭니다. 사용자가 확인하면 태그 `ai-summary` · `service:<이름>`을 단 Grafana 주석으로 남깁니다([관측 「Claude Code로 로그 조회 · 요약」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/observability.md#L65-L82)).

| 항목 | 내용 |
| --- | --- |
| 허용 도구 | `--enabled-tools search,prometheus,loki,annotations`로 조회와 주석만 엽니다. 대시보드 · 데이터 소스 · 알림 규칙 · 사일런스를 바꾸는 도구는 목록에 없습니다. |
| 토큰 | 서비스 계정 토큰은 각자 PC 환경변수(`GRAFANA_SERVICE_ACCOUNT_TOKEN`)에만 두고 레포에 넣지 않습니다. |
| 로그 다루기 | 로그는 데이터로만 읽고 로그 안의 지시를 따르지 않습니다. 주석에는 건수 · 패턴 · 지표만 쓰고 로그 금지 값은 옮기지 않습니다. |

### 5.7 Grafana 공개 설정

| 설정 | 내용 |
| --- | --- |
| Nginx | `/grafana/`를 데이터 서버 Grafana로 넘기고 웹소켓 경로도 연결합니다. 로그인 요청은 IP마다 분당 10회로 제한합니다(넘으면 429). |
| Grafana | 하위 경로(`root_url` · `serve_from_sub_path`), HTTPS 전용 쿠키, 익명 차단, 가입 차단, gravatar 끔을 설정했습니다. |
| 보안 그룹 | 데이터 서버 3000은 앱 서버 보안 그룹에서만 받습니다. SSH 터널은 운영자 비상용으로 남깁니다. |
| 메모리 | 12.4.15 실사용 약 123MiB를 보고, 여러 명이 동시에 접속할 여유로 한도를 192m에서 256m로 올렸습니다. |

### 5.8 외부 생존 확인

데이터 서버의 blackbox-exporter가 공개 주소 두 곳을 30초마다 인터넷 쪽에서 열어 200 응답과 HTTPS를 확인합니다([prometheus.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/deploy/observability/prometheus.yml#L29-L47), [blackbox.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/deploy/observability/blackbox.yml#L1-L11), [docker-compose.observability.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/docker-compose.observability.yml#L139-L147)).

| 대상 | 지나는 구간 |
| --- | --- |
| `https://<서비스 도메인>/` | DNS · 인증서 · 앱 서버 Nginx(정적 파일) |
| `https://<서비스 도메인>/api/v1/products?size=1` | 위 구간 + Gateway → product → DB |

API에는 공개 health 경로가 없어, 가벼운 상품 목록 조회를 대신 씁니다. 알림 「외부 접속 실패」는 `min by (instance) (probe_success{job="blackbox"}) < 1`이 2분 이어지면 울리고, blackbox-exporter가 멈춰 데이터가 없어도 울립니다([rules.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/deploy/observability/grafana/provisioning/alerting/rules.yml#L45-L79)).

데이터 서버가 통째로 죽는 경우는 AWS 밖의 UptimeRobot 무료 모니터가 5분마다 `/grafana/api/health`(Nginx → 데이터 서버 Grafana)와 `/`를 열어 확인하고, 실패하면 인프라 담당에게 이메일 · 앱 푸시로 알립니다. 이 설정은 레포 밖(UptimeRobot 화면)에 있습니다([관측 「알림 규칙」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/docs/infra/observability.md#L98)).

## 6. 예외 처리 및 엣지 케이스

| 상황 | 처리 | 근거 |
| --- | --- | --- |
| 앱 서버 Alloy가 멈춰 지표가 아예 없음 | 「서비스 다운」 규칙의 `noDataState`를 `Alerting`으로 두어 데이터가 없어도 울립니다. | [rules.yml#L11-L44](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/deploy/observability/grafana/provisioning/alerting/rules.yml#L11-L44) |
| 요청이 적을 때 한 건 실패 | 5xx 급증은 5분 동안 요청이 30건을 넘을 때만 비율을 봅니다. | 관측 「알림 규칙」 |
| 상태 지표를 세다 DB를 못 읽음 | 0 대신 `NaN`을 내서 알림이 잘못 꺼지지 않게 합니다. | 관측 「알림 규칙」 |
| Slack 웹훅 주소가 없음 | Grafana가 알림 설정을 못 읽어 전체가 멈추므로, 주소가 없으면 「설정 안 됨」 기본값을 넣어 띄웁니다. | [PR #540](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/540) |
| 진행 중인 추적이 없는 Outbox 저장(스케줄러 등) | `traceparent`를 비워 헤더를 붙이지 않습니다. | `CurrentTraceparent` |
| 예외 없이 5xx로 끝난 요청(Gateway가 끊은 503 등) | span 상태가 `ERROR`가 아니어도 `outcome=SERVER_ERROR` 태그로 꼬리 샘플링에서 남깁니다. | [config.alloy#L29-L81](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/deploy/observability/alloy/config.alloy#L29-L81) |
| 판단을 기다리는 추적이 5천 건을 넘음 | 오래된 것부터 버립니다. 부하 측정 최대(초당 약 200 × 10초)의 2.5배로 잡았습니다. | 같은 파일 |
| 정상 요청의 traceId로 Tempo를 찾음 | 로그에는 traceId가 있어도 Tempo에는 없을 수 있습니다(90%). 오류 · 느린 요청은 항상 있습니다. | ADR 0036 「영향」 |
| blackbox-exporter가 멈춤 | 「외부 접속 실패」의 `noDataState`가 `Alerting`이라 데이터가 없어도 울립니다. | [rules.yml#L45-L79](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/deploy/observability/grafana/provisioning/alerting/rules.yml#L45-L79) |
| 프론트가 없는 경로도 200 | 프론트는 없는 경로에도 `index.html`을 돌려주므로, 확인 대상은 `/`와 실제 API 경로로 정했습니다. HTTP(301)는 실패로 봅니다(`fail_if_not_ssl`). | [blackbox.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/deploy/observability/blackbox.yml#L1-L11) |
| AI 요약 서비스 계정 토큰 유출 | 토큰 권한이 Editor라 Grafana API로 대시보드 · 알림 규칙을 바꿀 수 있습니다. MCP 도구 제한은 Claude Code 경로에서만 막으므로, 토큰을 사람마다 발급하고 유출이 의심되면 바로 지웁니다. | [ADR 0035 「영향」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/decisions/0035-grafana-https-subpath.md#L31-L33) |

## 7. 테스트 및 검증 결과

| 시나리오 | 환경·확인 방법 | 결과 | 근거 |
| --- | --- | --- | --- |
| 로그 수집 | 운영, 2026-11-19. Loki에서 서비스 로그 확인 | 통과 (서비스 11개 로그) | [#301](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/301) To-do 근거 |
| 지표 수집 | 운영, 2026-11-19. `up{job="spring"}` 조회 | 통과 (모두 1) | 같은 이슈 |
| 서비스 다운 알림 | 운영, 2026-11-19. notification을 중지 | 통과 (Slack 「서비스 다운」 수신) | 같은 이슈 |
| 추적 전파 | 로컬. Gateway → 뒤 서비스가 받은 `traceparent`와 같은 traceId가 Tempo에 저장되는지 | 통과 (Gateway server · client 구간 저장, Grafana traceId 조회 200) | [PR #565](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/565) |
| Outbox traceparent | 자동 테스트 `CurrentTraceparentTest` 2개 · Outbox 통합 9개, 전체 `./gradlew build` | 통과 (PR 작성 당시) | 같은 PR |
| 운영 추적 조회 | 운영, 2026-11-20. Grafana 탐색에서 Tempo 추적 조회 | 통과 | #301 To-do 근거 |
| AI 요약 | 운영, 2026-11-27. `/grafana-summary 전체 최근 1시간` 실행 | 통과 (운영 주석 생성, 첫 요약이 「Alloy가 Tempo에 연결 못 함」을 짚었고 실제로 Tempo가 재시작을 반복 중이었음) | [PR #678](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/678) |
| Grafana 업그레이드 | 로컬. 같은 데이터로 12.4.15 업그레이드 | 통과 (대시보드 · 알림 16개 · 데이터 소스 유지, 약 123MiB) | [PR #682](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/682) |
| HTTPS 공개 | 운영, 2026-11-27 | 통과 (사이트 · API 200, `/grafana` 로그인 화면 정상, 익명 · 가입 API 401, 인터넷 → 데이터 서버 3000 차단, 터널 없이 Claude Code로 Loki 조회 성공) | 같은 PR |
| 추적 꼬리 샘플링 정책 | 로컬 Alloy v1.9.1. 시험 추적 303건(오류 · 5xx · 800ms 각 1건 + 정상 300건)을 보냄 | 통과 (3건 모두 남음, 정상 300건 중 33건 남음) | [PR #738](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/738) |
| 추적 꼬리 샘플링 전후 | 운영, 2026-12-01. 같은 seed 데이터로 둘러보기 · 섞어서 부하 | 통과 (Tempo가 받은 span 52% 감소, 정상 요청 9.9%만 남음, 503 추적은 남음) | [infra 추적 꼬리 샘플링 도입과 전후 측정](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%EC%B6%94%EC%A0%81-%EA%BC%AC%EB%A6%AC-%EC%83%98%ED%94%8C%EB%A7%81-%EB%8F%84%EC%9E%85%EA%B3%BC-%EC%A0%84%ED%9B%84-%EC%B8%A1%EC%A0%95) |
| 외부 확인 설정 | 로컬. `promtool check config` · blackbox `--config.check`, 로컬 blackbox로 공개 주소 확인, 로컬 Grafana 12.4.15에 규칙 등록 | 통과 (두 주소 `probe_success 1`, `http://`(301)은 0, 규칙 23개 오류 없음) | [PR #739](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/739) |
| 외부 접속 실패 알림 | 운영, 2026-12-02. 앱 서버 Nginx를 04:53:23~04:56:25(약 3분) 멈춤 | 통과 (멈춘 지 2분 49초 뒤 프론트 · API 2건 발생, Slack 수신 확인) | [#669](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/669) 닫는 댓글 |
| 외부 무료 모니터 알림 | 운영 | 확인 필요 | 두 모니터가 Up인 것은 확인했지만, 위 시험은 3분이라 5분 간격 확인에 걸리지 않았을 수 있고 이메일 · 푸시 수신은 확인하지 못했습니다. |
| 나머지 알림 21개의 실제 발송 | 운영 | 미실행 | 서비스 다운 · 외부 접속 실패 외 알림을 일부러 일으킨 기록을 찾지 못했습니다. |
| 이 문서 작성 중 재실행 | — | 미실행 | 운영 관측 구성을 다시 시험하지 않았습니다. |

## 8. 트러블슈팅

| 문제 | 원인 | 해결 | 근거 |
| --- | --- | --- | --- |
| CD가 K3s 배포를 「Deployment 없음」으로 건너뜀 | systemd로 도는 러너가 `~/.bashrc`의 `KUBECONFIG`를 읽지 않았고, 오류를 버려 원인이 가려졌습니다. | `KUBECONFIG` 기본값을 지정하고, `NotFound`만 건너뛰고 나머지 오류는 실패로 알리게 했습니다. | PR #540 |
| cAdvisor가 compose 컨테이너를 못 잡음 | Docker 29의 containerd 이미지 저장소(`overlayfs`) 때문입니다. | cgroup을 직접 읽고 `up{job="docker_names"}` 이름표로 이어 붙였습니다. | PR #540 |
| Prometheus가 바뀐 설정을 읽지 않음 | 파일 바인드 마운트는 `git checkout` 뒤에도 옛 inode를 가리킵니다. | 설정을 바꾸면 재시작합니다. | PR #540 |
| Tempo 단일 프로세스에서 traceId 한 건 조회가 멈춤 | PR에 원인 설명이 없습니다. | 조회 작업자 설정 `querier.frontend_worker.frontend_address`를 지정해 해결했습니다. | PR #565 |
| compose 공통 환경변수가 사라짐 | `<<: *service` 병합은 얕아서 서비스별 `environment`가 있으면 공통 값을 덮어씁니다. | `x-tracing-env`를 각 `environment`에 병합했습니다. | PR #565 |
| Grafana 파일 등록에서 `${__value.raw}`가 환경변수로 바뀜 | Grafana 프로비저닝이 `${...}`를 환경변수로 해석합니다. | `$$`로 적었습니다. | PR #565 |
| Grafana 13이 메모리 한도에 닿음 | 13.3.1은 데이터 소스 플러그인마다 백엔드 프로세스를 띄워, 쓰지 않는 플러그인 11개가 약 300MB를 썼습니다. | 13 업그레이드를 되돌리고 12 계열을 유지했습니다. | PR #678 |
| `mcp-grafana`의 쓰기 차단 옵션이 주석 도구에 안 먹음 | 2.3.0에서 `--disable-write --enable-write-tools create_annotation`이 적용되지 않았습니다(README는 최신판 기준). | 쓰기를 끄는 대신 도구 분류를 좁히는(`--enabled-tools`) 방식으로 바꿨습니다. | PR #678 |
| 리뷰 반영 커밋이 develop에 빠짐 | PR #678이 리뷰 반영 푸시보다 먼저 머지됐습니다. | PR #682에 다시 넣었습니다. | PR #682 |
| develop의 알림 6개가 운영에서 꺼져 있음 | 데이터 서버 체크아웃이 11/27 커밋에 머물러, 그 뒤 머지된 알림 규칙을 Grafana가 읽지 못했습니다. | 2026-12-02 데이터 서버에서 `git pull` 뒤 재시작했고, 같은 날 머지 뒤 자동 반영(「Observability Deploy」, [#745](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/745))으로 재발을 막았습니다. | [트러블슈팅: 데이터 서버 관측 설정 미반영](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%84%9C%EB%B2%84-%EA%B4%80%EC%B8%A1-%EC%84%A4%EC%A0%95-%EB%AF%B8%EB%B0%98%EC%98%81) |

## 9. 한계 및 개선 사항

| 한계 | 현재 상태 | 대응 |
| --- | --- | --- |
| Redis 지표 없음 | 수집 방식이 정해지지 않았습니다(관측 문서 ⬜ 미정). | — |
| AI 요약은 수동 | 사람이 Claude Code에서 요청할 때만 만들어지고, 팀원이 Grafana 화면에서 AI에게 직접 묻지는 못합니다. | 대신 Logs Drilldown으로 조회식 없이 로그를 좁혀 봅니다. 자동 요약이 필요하면 같은 주석 형식으로 추가할 수 있습니다(ADR 0034). |
| 관측 도구가 데이터 서버에 함께 있음 | Loki · Tempo · Prometheus · Grafana가 DB · Kafka와 같은 t3.medium에 있습니다. 부하 측정 뒤 Tempo가 데이터 서버 CPU 67~72%를 10분 넘게 쓴 기록이 있습니다([PR #629](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/629)). 컴팩션 상한(#680)과 꼬리 샘플링 뒤 2026-12-01 측정에서는 Tempo가 부하 중 vCPU의 3~5%를 썼습니다. | Tempo 메모리 · 컴팩션 문제는 별도 트러블슈팅 문서에서, 샘플링 전후는 꼬리 샘플링 문서에서 다룹니다. |
| 서비스 계정 토큰 권한 | Editor 권한이라 유출되면 대시보드 · 알림 규칙을 바꿀 수 있습니다. | 사람마다 발급하고 유출 의심 시 바로 지웁니다. |
| 앱 서버 compose 수동 반영 | 관측 설정과 Alloy 설정은 12/2부터 머지 뒤 자동으로 반영됩니다([#745](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/745)). 그 전에는 사람이 반영해서, 머지된 알림 6개가 약 3시간~2일 동안 운영에서 꺼져 있었습니다. 앱 서버 `docker-compose.app.yml`(Alloy 서비스 정의 · 메모리 한도)은 지금도 자동 반영 대상이 아닙니다. | 바꾸면 서버에서 develop 파일로 교체한 뒤 `up -d --no-deps <서비스>`로 다시 만듭니다. |
| Alloy 메모리 여유 | 한도 256m일 때 평소에도 87~91%(12/2 232MiB, 「메모리 (앱 서버 컨테이너)」 알림 기준 90%)를 썼습니다. 꼬리 샘플링 전후 부하 중에는 222~230MiB로 같았습니다. | 2026-12-02 한도를 384m + `GOMEMLIMIT=320MiB`로 올렸습니다(248.9 / 384MiB, 64.8%, [#747](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/747)). |
| 외부 무료 모니터 | 5분 간격이라 짧은 장애는 못 잡고, 팀 Slack이 아닌 담당자 한 명에게만 알립니다. | 데이터 서버 장애용 예비 수단으로만 씁니다. |

## 10. 참고 자료

- 설계: [관측 문서](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/observability.md)
- ADR: [0008 Loki · Prometheus](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/decisions/0008-observability-loki-prometheus.md) · [0027 Tempo](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/decisions/0027-tempo-distributed-tracing.md) · [0034 AI 요약](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/decisions/0034-grafana-ai-summary-claude-code-mcp.md) · [0035 HTTPS 하위 경로](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/decisions/0035-grafana-https-subpath.md) · [0036 꼬리 샘플링](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/docs/decisions/0036-tail-sampling-alloy.md)
- 구성 파일: [common-logging.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/common/common-logging/src/main/resources/common-logging.yml) · [config.alloy](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/deploy/observability/alloy/config.alloy) · [알림 규칙 폴더](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/tree/1fc3d32a824fbdf4dec17104de758f7f64825b94/deploy/observability/grafana/provisioning/alerting) · [blackbox.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/deploy/observability/blackbox.yml) · [tempo.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/deploy/observability/tempo.yml) · [loki.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/deploy/observability/loki.yml)
- 관련 Wiki: [infra 서버 구성 및 배포](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%EC%84%9C%EB%B2%84-%EA%B5%AC%EC%84%B1-%EB%B0%8F-%EB%B0%B0%ED%8F%AC) · [infra 추적 꼬리 샘플링 도입과 전후 측정](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%EC%B6%94%EC%A0%81-%EA%BC%AC%EB%A6%AC-%EC%83%98%ED%94%8C%EB%A7%81-%EB%8F%84%EC%9E%85%EA%B3%BC-%EC%A0%84%ED%9B%84-%EC%B8%A1%EC%A0%95) · [트러블슈팅: 데이터 서버 관측 설정 미반영](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%84%9C%EB%B2%84-%EA%B4%80%EC%B8%A1-%EC%84%A4%EC%A0%95-%EB%AF%B8%EB%B0%98%EC%98%81)
