> **담당 범위:** 설계 · 구성 · 배포 자동화
>
> **대상:** 앱 서버 · 데이터 서버, `Dockerfile`, `deploy/k3s/`, `deploy/scripts/cleanup-images.sh`, `.github/workflows/cd.yml` · `obs-deploy.yml`
>
> **관련 Issue·PR:** [#299](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/299)(앱 서버 K3s 구성) · [#301](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/301)(CD · 관측) · [#360](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/360)(공통 Dockerfile) · [#492](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/492)(CD) · [#491](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/491)(K3s · compose · Nginx) · [#556](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/556)(기동 대기 · 실패 로그) · [#591](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/591)(배포 태그 파일) · [#674](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/674) · [#741](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/741)(배포 뒤 옛 이미지 정리) · [#743](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/743)(HTTPS HTTP/2) · [#745](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/745)(관측 설정 자동 반영) · [#747](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/747)(Alloy 메모리 한도)
>
> **정리 기준:** [`a53b5e4a`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/a53b5e4a89f7a2773b8daf5fea98179bf219a48c) (develop, 2026-12-02). 11/27까지 정리한 내용의 코드 링크는 [`ab822eb4`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/ab822eb48f92706ceebedfae00cef70dc7af94ca) 고정 링크를 그대로 둡니다
>
> **정리 기준일:** 2026.12.02

## 목차

1. [도입 배경과 범위](#1-도입-배경과-범위)
2. [설계와 서비스 경계](#2-설계와-서비스-경계)
3. [처리 흐름과 전환 절차](#3-처리-흐름과-전환-절차)
4. [검증 및 남은 작업](#4-검증-및-남은-작업)
5. [참고 자료](#5-참고-자료)

---

## 1. 도입 배경과 범위

세미 프로젝트에서는 모놀리스 하나를 EC2 t3.medium 한 대에서 `docker-compose.prod.yml`로 운영했습니다. 서버에서 소스를 직접 빌드해(`build: .`) 띄우는 방식이었습니다.

최종 프로젝트에서는 서비스가 8개(gateway · member · product · market · payment · settlement · notification · ai)로 나뉘었습니다. 교육용 AWS 계정에서 쓸 수 있는 EC2는 t3.large 1대와 t3.medium 1대입니다([AWS 사용 규칙](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/aws.md#L8-L12)). 이 두 대에 서비스와 데이터 저장소를 나눠 올리고, develop에 머지하면 바뀐 서비스만 자동으로 배포하도록 구성했습니다.

| 범위 | 내용 |
| --- | --- |
| 이 문서에서 다룹니다 | 서버 배치, K3s와 compose의 분담, 네트워크 · 비밀값, 공통 이미지, CD와 배포 안전장치 |
| 다른 문서에서 다룹니다 | 로그 · 지표 · 추적 · 알림(관측 구성), Gateway · Tempo 메모리 문제(트러블슈팅), DB · Flyway |

이 문서의 구성 설명은 정리 기준 커밋을 따릅니다. 세미 운영 파일(`docker-compose.prod.yml`)은 그대로 두고 새 파일로 구성했습니다.

## 2. 설계와 서비스 경계

### 2.1 서버 배치

앱 서버에는 요청을 처리하는 서비스를, 데이터 서버에는 저장소와 관측 도구를 올렸습니다([deploy.md 「서버 배치」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/deploy.md#L6-L13)).

| 서버 | 올라가는 것 |
| --- | --- |
| 앱 서버 t3.large | Nginx · Redis · 모의 택배사(404-express) · 모의 은행 서버(503-bank), compose 서비스 5개(member · product · payment · settlement · notification), K3s 단일 노드(Gateway 파드 2개 · market 파드 2개 · ai 파드 1~2개) |
| 데이터 서버 t3.medium | PostgreSQL(인스턴스 1개 안에 서비스별 DB · 계정, pgvector), Kafka(KRaft 단일), OpenSearch, Loki · Tempo · Prometheus · Grafana |

```mermaid
flowchart LR
    U[사용자] -->|HTTPS 443| N[Nginx]
    subgraph APP[앱 서버 t3.large]
        N -->|NodePort 30080| G[Gateway 파드 x2]
        subgraph K3S[K3s 단일 노드]
            G --> M[market 파드 x2]
            G --> A[ai 파드 1~2, HPA]
        end
        G --> C[compose 서비스 5개]
        C --> R[(Redis)]
        G --> R
    end
    subgraph DATA[데이터 서버 t3.medium]
        P[(PostgreSQL)]
        KF[(Kafka)]
        OS[(OpenSearch)]
        OB[Loki · Tempo · Prometheus · Grafana]
    end
    M --> P
    C --> P
    M --> KF
    C --> KF
    C --> OS
    A --> P
```

### 2.2 K3s와 compose의 분담

Gateway가 멈추면 전체가 멈추고, market은 주문 · 결제 · 배송을 모두 지휘합니다. 서킷 브레이커를 쓰지 않기로 하면서 다른 장애 대응이 필요했고, 그래서 이 두 서비스만 K3s에 파드 2개씩 띄워 롤링 배포하기로 결정했습니다([ADR 0014](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/decisions/0014-gateway-market-k3s-two-pods.md#L6-L23)). 모든 서비스를 2개씩 띄우는 안은 앱 서버 메모리가 부족해 버렸습니다(두 서비스만 2개로 해도 예상 약 7GB / 8GB). 나머지 서비스는 compose로 한 개씩 운영합니다.

| 대상 | 방식 | 설정 |
| --- | --- | --- |
| Gateway · market | K3s Deployment 2개 | `RollingUpdate`(`maxSurge: 1`, `maxUnavailable: 0`), TCP readiness, `preStop` 5초 대기 ([market.yaml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/deploy/k3s/market.yaml#L12-L55)) |
| ai | K3s + HPA | CPU 70% 기준 1 → 2개, 클러스터 안에서만 접근(ClusterIP) ([ai.yaml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/deploy/k3s/ai.yaml#L73-L90)) |
| member · product · payment · settlement · notification | compose 1개씩 | 서비스별 이미지 태그 변수로 한 서비스만 교체합니다. |

Gateway는 K3s Service 이름으로 market에 요청을 보내고, K3s가 살아 있는 파드로 나눠 줍니다. 두 market 파드는 같은 DB를 쓰므로 스케줄러 중복은 `SKIP LOCKED` · ShedLock으로 막습니다.

### 2.3 네트워크와 비밀값

| 항목 | 구성 |
| --- | --- |
| 외부 공개 | 80 · 443만 엽니다. HTTPS는 Let's Encrypt + Certbot으로 자동 갱신합니다 ([AWS 「주의」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/aws.md#L32-L33)). |
| HTTP 버전 | 브라우저와 Nginx 사이는 HTTP/2, Nginx → Gateway는 HTTP/1.1입니다. Certbot이 넣은 443 `listen` 두 줄에 `http2`를 붙였습니다(Nginx 1.24 형식). HTTP/1.1에서는 브라우저가 같은 주소로 연결을 6개까지만 열어, 탭마다 연결을 계속 잡는 알림 SSE 때문에 API · 챗봇 스트림 요청이 브라우저 안에서 줄을 설 수 있었습니다 ([replant.conf 머리말](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/b0c52eb1496cfedeca707a6de387152b0c9e837e/deploy/nginx/replant.conf#L10-L14), [AWS 「주의」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/b0c52eb1496cfedeca707a6de387152b0c9e837e/docs/infra/aws.md#L33), [#742](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/742)). |
| Nginx | 프론트 정적 파일을 제공하고, API 경로는 Gateway NodePort로 넘깁니다. `/internal/**`은 404로 막고, `X-Forwarded-For` · `X-Real-IP`를 접속 주소로 덮어씁니다 ([PR #491](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/491)). |
| 서비스 · Redis 포트 | 서버 사설 IP에만 바인딩합니다. Redis는 비밀번호 · `noeviction` · AOF를 씁니다. |
| 데이터 서버 포트 | 사설 IP에만 열고, 보안 그룹은 앱 서버 보안 그룹에서 오는 5432 · 9092 · 9200만 허용합니다. |
| 비밀값 | 서버의 서비스별 env 파일에만 둡니다. compose는 이 파일을 읽고, K3s는 같은 값으로 Secret을 만듭니다. 생성 스크립트(`deploy/scripts/make-env.sh`)는 값을 출력하지 않습니다. |
| AWS 권한 | 앱은 AWS 키 없이 EC2 IAM 역할을 씁니다. 컨테이너가 역할을 쓰도록 IMDSv2 홉 제한을 2로 둡니다 ([AWS 「IAM 역할」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/aws.md#L22-L26)). |

### 2.4 공통 이미지

8개 서비스가 루트 `Dockerfile` 하나를 함께 씁니다. 빌드할 모듈 폴더를 `MODULE` 인자로 받아 그 모듈의 실행 jar만 만들고, JRE 이미지로 옮깁니다([Dockerfile](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/Dockerfile#L5-L40)).

```dockerfile
# Dockerfile L20-24 (1단계: 빌드)
RUN --mount=type=cache,target=/root/.gradle \
    test -n "$MODULE" || { echo "MODULE 빌드 인자가 필요합니다 (예: services/member)"; exit 1; } \
 && sed -i 's/\r$//' gradlew && chmod +x gradlew \
 && ./gradlew --no-daemon ":$(echo "$MODULE" | tr / :):bootJar" -x test \
 && cp "$(ls "$MODULE"/build/libs/*.jar | grep -v plain)" app.jar
```

| 항목 | 규칙 |
| --- | --- |
| 빌드 | `docker build --build-arg MODULE=services/member .` (Gateway는 `MODULE=gateway`). 인자가 없으면 안내 문구와 함께 실패합니다. |
| 캐시 | Gradle 캐시 마운트로 두 번째 빌드부터 라이브러리를 다시 받지 않습니다. 로컬 실측은 첫 빌드 10분 41초, 이후 다른 서비스 70~159초입니다 ([PR #360](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/360)). |
| 테스트 | 이미지 빌드에서는 건너뜁니다. PR CI가 바뀐 모듈을 빌드 · 테스트합니다. |
| 실행 | 포트 8080(`SERVER_PORT`), `app` 사용자, 시간대 `Asia/Seoul`, `MaxRAMPercentage=70`으로 실행합니다. Gateway만 45%로 덮어씁니다(Gateway OOM 트러블슈팅 참고). |
| 이름 · 태그 | 서비스마다 저장소 `ghcr.io/prgrms-be-adv-devcourse/replant-{서비스}`를 두고, 커밋 7자리 태그와 `latest`를 붙입니다. 배포 · 되돌리기는 항상 커밋 태그로 합니다. |

### 2.5 서버 접속 방식

CD가 서버에 접속하는 방법으로 SSH 대신 앱 서버에 설치한 self-hosted 러너(라벨 `replant-app`)를 골랐습니다. 배포 때만 보안 그룹을 여는 방식은 AWS 액세스 키를 GitHub Secrets에 둬야 해서 교육 계정 규칙(키 유출 · 외부 공유)에 걸릴 위험이 있었습니다. 러너는 서버에서 GitHub로 나가는 연결만 쓰므로 22번 포트, SSH 키, AWS 키가 모두 필요 없습니다([PR #492](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/492)). 레포가 공개라 외부 기여자 PR의 워크플로는 승인 후 실행하도록 설정해 러너가 있는 서버를 보호합니다. 관측 설정을 반영하려고 데이터 서버에도 같은 방식의 러너(라벨 `replant-data`)를 하나 더 두었습니다([#744](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/744)).

## 3. 처리 흐름과 전환 절차

### 3.1 develop 머지에서 배포까지

develop에 push되면 `cd.yml`이 바뀐 서비스만 골라 이미지를 만들고, 앱 서버의 러너가 배포합니다([cd.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/.github/workflows/cd.yml#L1-L268)).

```mermaid
sequenceDiagram
    participant D as develop push
    participant CH as changes (GitHub 러너)
    participant B as build (서비스별 matrix)
    participant GH as GHCR
    participant RN as deploy (앱 서버 self-hosted 러너)
    D->>CH: git diff before..after
    CH->>CH: 바뀐 서비스 목록 · 커밋 7자리 태그
    CH->>B: 서비스 목록
    B->>GH: replant-{서비스}:{태그} + latest push
    B->>RN: 모든 빌드 성공 + CD_DEPLOY = true
    alt Gateway · market · ai
        RN->>RN: kubectl set image → rollout status (5분)
    else compose 서비스
        RN->>RN: compose pull → up -d --wait (180초)
        RN->>RN: 성공한 서비스만 배포 태그 파일 갱신
    end
    RN->>RN: 모두 성공하면 옛 이미지 정리 (cleanup-images.sh --apply)
```

| 단계 | 동작 |
| --- | --- |
| 서비스 고르기 | `gateway/` → gateway, `services/{x}/` → x로 고릅니다. `common/` · `Dockerfile` · Gradle 설정 · `cd.yml`이 바뀌면 8개 전체를, 문서만 바뀌면 아무것도 빌드하지 않습니다 ([cd.yml#L44-L83](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/.github/workflows/cd.yml#L44-L83)). |
| 빌드 | 서비스별 matrix로 빌드하고 GHA 레이어 캐시를 씁니다. 한 서비스가 실패해도 나머지는 올립니다(`fail-fast: false`) ([#L85-L124](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/.github/workflows/cd.yml#L85-L124)). |
| 배포 | 빌드가 하나라도 실패하면 배포하지 않습니다. K3s 서비스는 파드를 하나씩 새 이미지로 바꾸고, compose 서비스는 그 서비스만 새 이미지로 띄워 healthy가 될 때까지 기다립니다 ([#L126-L262](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/.github/workflows/cd.yml#L126-L262)). |
| 옛 이미지 정리 | 배포가 모두 성공하면 마지막 단계에서 `deploy/scripts/cleanup-images.sh --apply`를 실행합니다. 배포가 실패하면 실행하지 않습니다 ([cd.yml#L368-L371](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/.github/workflows/cd.yml#L368-L371)). |
| 순서 | 배포는 한 번에 하나씩 실행하고, 앞 실행을 취소하지 않고 줄을 세웁니다 ([#L20-L23](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/.github/workflows/cd.yml#L20-L23)). |

### 3.2 배포 안전장치

운영하면서 생긴 문제를 막기 위해 배포 규칙을 차례로 추가했습니다([deploy.md 「CI/CD」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/deploy.md#L43-L57)).

| 규칙 | 동작 | 도입 배경 |
| --- | --- | --- |
| `CD_DEPLOY` 변수 | 레포 변수가 `true`일 때만 배포하고, 아니면 이미지만 올립니다. | 러너를 설치하기 전에도 CD를 머지할 수 있게 했습니다 (#492). |
| 처음 올리기는 수동 | 이미 떠 있는 서비스만 새 이미지로 바꾸고, 없는 서비스는 건너뜁니다. | 첫 배포의 Secret · 매니페스트 준비를 사람이 확인합니다 (#492). |
| 기동 대기 120초 | compose 헬스체크 `start_period`를 120초로 두고 `--wait-timeout 180`으로 기다립니다. | 평소 시작은 24~34초였지만 11/18~19 약 80초로 늘어 `unhealthy`로 CD가 6번 실패했습니다 (#556). |
| 실패 로그 | 실패한 그때 컨테이너 상태 · 헬스체크 기록 · 마지막 로그 80줄(K3s는 최근 파드 2개의 상태 · 이벤트 · 이전 컨테이너 로그)을 Actions 로그에 남깁니다. 공개 로그라 비밀번호 · 토큰 · 키 값과 URL 안 비밀번호는 `***`로 가립니다. | 실패한 컨테이너가 다음 배포에 교체돼 원인 로그가 사라졌습니다 (#556). |
| 배포 태그 파일 | compose 서비스는 서버 `~/replant/.env`의 `{서비스}_TAG`로 뜹니다. CD는 healthy까지 성공한 서비스만 이 파일을 갱신하고, compose 파일에는 `:latest` 폴백이 없어 태그가 없으면 오류로 멈춥니다. | 11/20 태그 없이 `docker compose up -d --force-recreate`를 실행해 서비스 4개가 11/17의 `:latest`로 되돌아갔습니다 (#591). |
| `apply.sh` | K3s 매니페스트를 적용할 때 지금 떠 있는 이미지를 유지합니다. `kubectl apply`를 직접 쓰면 매니페스트의 `:latest`로 되돌아가므로 금지합니다 ([apply.sh](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/deploy/k3s/apply.sh#L1-L29)). | 같은 날 `kubectl apply -f ai.yaml` 안내에도 같은 위험이 있었습니다(실행하지는 않음) (#591). |
| GHCR 로그인 | 실행마다 `GITHUB_TOKEN`으로 임시 폴더에 로그인하고 끝나면 지웁니다. | 서버의 Docker 설정을 건드리지 않습니다 (#492). |
| 옛 이미지 정리 | 서비스 이미지(`replant-*`)만 대상으로, 서비스마다 컨테이너 · 파드가 쓰는 이미지(멈춘 것 포함) + 배포 태그 파일의 태그 + 그다음으로 새 태그 1개(되돌리기용)를 남기고 나머지 태그(`latest` 포함)를 지웁니다. compose는 `docker rmi`, K3s는 `k3s crictl rmi`로 `-f` 없이 하나씩 지워, 쓰는 이미지는 지워지지 않습니다. 볼륨과 다른 이미지(404-express · 503-bank · alloy · redis · K3s 시스템)는 건드리지 않습니다. 못 지운 이미지가 있어도 경고만 남기고 배포를 실패로 만들지 않습니다 ([cleanup-images.sh](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/deploy/scripts/cleanup-images.sh#L8-L12)). | 배포마다 커밋 태그 이미지가 쌓여 앱 서버 디스크가 80%(23G / 29G)까지 찼습니다 (#674). |
| 관측 설정 반영 | `docker-compose.observability.yml` · `deploy/observability/**`가 바뀐 머지에서 「Observability Deploy」가 데이터 서버 러너로 `~/replant`를 pull하고 바뀐 파일을 쓰는 컨테이너만 재시작(Prometheus 설정은 promtool 검사 뒤), 앱 서버 러너로 Alloy 설정을 검사 · 반영합니다. 서버 체크아웃에 손으로 고친 파일이 있으면 멈추고, 레포 변수 `OBS_DEPLOY`가 `true`일 때만 돕니다 ([obs-deploy.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/.github/workflows/obs-deploy.yml), [apply.sh](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/deploy/observability/apply.sh)). | 관측 설정은 사람이 서버에서 반영해야 해서, 머지된 알림 규칙이 운영에서 최대 약 2일 꺼져 있었습니다 (#744). |

배포 태그 파일은 한 줄만 바꾸고 같은 폴더의 임시 파일에 쓴 뒤 `mv`로 교체해, 중간에 깨진 파일이 남지 않게 합니다.

```bash
# cd.yml L163-168
set_tag() {
  tmp=$(mktemp "$TAGS_FILE.XXXXXX")
  { grep -v "^$1=" "$TAGS_FILE" 2>/dev/null || true; echo "$1=$2"; } > "$tmp"
  chmod 644 "$tmp"
  mv -f "$tmp" "$TAGS_FILE"
}
```

옛 이미지 정리는 두 가지를 정해서 구현했습니다(#674, 2026-12-02 결정). 되돌리기용으로 서비스마다 직전 태그 1개를 남겨, 배포가 잘못됐을 때 GHCR에서 다시 받지 않고 바로 바꿀 수 있게 했습니다. 실행 시점은 CD 배포 뒤로만 정했습니다. 이미지는 배포 때만 쌓이므로 매일 도는 타이머는 두지 않았고, 설정이 레포(`cd.yml`)에만 있어 서버에 따로 등록할 것이 없습니다. 스크립트는 인자 없이 실행하면 지울 목록만 출력(dry-run)하고, `--apply`를 줘야 지웁니다.

### 3.3 되돌리기

| 대상 | 방법 |
| --- | --- |
| K3s 롤아웃 실패 | 옛 파드가 계속 응답합니다. `kubectl -n replant rollout undo deploy/<서비스>`로 되돌립니다. |
| compose 서비스 | 배포 태그 파일에서 그 서비스 줄만 원하는 커밋 태그로 바꾸고 그 서비스만 `up -d`합니다. |
| 서버에 남은 이미지 | 옛 이미지 정리 뒤에도 서비스마다 직전 태그 1개가 서버에 남아 있어, 그 태그로 되돌릴 때는 다시 받지 않습니다. 더 오래된 태그는 GHCR에서 다시 받습니다. |

### 3.4 PR CI

배포 이미지는 테스트를 건너뛰므로, 검증은 PR CI(`ci.yml`)가 맡습니다. PR마다 바뀐 모듈만 빌드 · 테스트하고, `common/`이나 Gradle 설정이 바뀌면 전체를 빌드합니다. job 이름 `build`는 develop 보호 규칙의 필수 체크입니다([ci.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/.github/workflows/ci.yml#L1-L26)).

### 3.5 전환 순서

| 날짜 | 작업 | PR |
| --- | --- | --- |
| 2026-11-11 | 서비스 공통 Dockerfile · 이미지 이름 규칙 | [#360](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/360) |
| 2026-11-17 | develop 머지 → 이미지 빌드 · GHCR push · 앱 서버 배포 | [#492](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/492) |
| 2026-11-18 | 앱 서버 K3s · compose · Nginx 구성 | [#491](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/491) |
| 2026-11-19 | 기동 대기 120초 · 실패 로그 | [#556](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/556) |
| 2026-11-20 | 배포 태그 파일 · `apply.sh` | [#591](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/591) |
| 2026-12-02 | 배포 뒤 옛 이미지 정리 | [#741](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/741) |
| 2026-12-02 | 공개 주소 HTTPS를 HTTP/2로 (서버 Nginx 설정, reload) | [#743](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/743) |
| 2026-12-02 | 관측 설정 머지 뒤 서버 자동 반영 (데이터 서버 러너 추가) | [#745](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/745) |
| 2026-12-02 | 앱 서버 Alloy 메모리 한도 256 → 384Mi (서버에서 반영) | [#747](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/747) |

## 4. 검증 및 남은 작업

### 4.1 검증 결과

| 시나리오 | 환경·확인 방법 | 결과 | 근거 |
| --- | --- | --- | --- |
| Nginx → Gateway → 서비스 요청 | 운영 서버, 2026-11-18. 상품 · 품종 목록 요청과 인증 경로 요청 | 통과 (공개 경로 200, 인증 경로 Gateway 401) | [PR #491](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/491) 「To Reviewers」 |
| market 파드 하나를 지우는 동안 요청 | 운영 서버, 0.5초 간격 40회 | 통과 (모두 market 응답, 실패 0) | 같은 PR |
| Gateway 파드 하나를 지우는 동안 요청 | 운영 서버, 40회 | 통과 (모두 200, K3s가 2개로 자동 복구) | 같은 PR |
| 앱 서버 메모리 (부하 없음) | 운영 서버, 전체 기동 | 4.4GB / 7.6GB, 스왑 사용 없음 | 같은 PR, [deploy.md 「메모리」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/deploy.md#L15-L32) |
| CD 실행 결과 | `gh run list`로 CD 워크플로 전체 실행 조회 (2026-11-17 ~ 11-27, 100회) | 성공 91 · 실패 9 | 실패 내역: 11/18~19 기동 대기 부족 6회(#556로 대응), 11/19 market 이미지 빌드 실패 1회, 11/20 compose 서비스 `unhealthy` 2회(원인은 이 문서에서 확인하지 않음) |
| 변경 서비스만 배포 | 정리 기준 직전 CD 실행(`0b25d9e4`, Gateway만 변경) | 통과 (gateway만 빌드 70초 · 배포 63초) | [CD 실행](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/actions/runs/45927109289) |
| 배포 태그 파일 · `apply.sh` | 로컬 compose `config` 4가지 경우, 태그 함수, `apply.sh` 동작 | 통과 (로컬) | [PR #591](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/591) |
| 실패 로그 가림 | 로컬 예시 9줄 | 통과 (로컬) | [PR #556](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/556) |
| 이 문서 작성 중 재실행 | — | 미실행 | 운영 서버 변경을 피하려고 파드 삭제 · 배포를 다시 하지 않았습니다. |
| 옛 이미지 정리 dry-run | 운영 앱 서버, 2026-12-02 05:03 KST. 스크립트를 인자 없이 실행 | 통과 (지울 태그 47개. 서비스마다 사용 중 태그 + 직전 1개를 남김. 목록에 쓰는 이미지 · 볼륨 · 다른 이미지 없음) | [PR #741](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/741) 「To Reviewers」 |
| 옛 이미지 정리 첫 실행 | 운영, PR #741 머지 뒤 CD(`cd.yml`이 바뀌어 8개 서비스 전체 배포) 마지막 단계, 2026-12-02 05:13 KST | 통과 (태그 54개 지움 · 실패 0, 디스크 80% → 48%(23G → 14G / 29G). 서비스 8개 정상(compose 5개 healthy, K3s 파드 5개 Ready), 볼륨 4개 그대로, 공개 주소 200) | CD 실행 로그, [#674](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/674) 닫는 댓글 |
| HTTP/2 적용 | 운영 앱 서버, 2026-12-02. `nginx -t` 뒤 `systemctl reload`, 서버에서 `curl --http2 https://replant.kro.kr/`, 브라우저 개발자 도구 Protocol 열(강력 새로고침) | 통과 (서버 curl HTTP/2 200, `http://` → 301 그대로. 브라우저에서 replant.kro.kr 요청이 `h2`, 알림 SSE 연결 유지 · 챗봇 스트리밍 · Grafana 정상) | [#742](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/742) |
| 관측 설정 자동 반영 첫 실행 | 운영, PR #745 머지 뒤 Observability Deploy [실행 46802640295](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/actions/runs/46802640295) | 통과 (데이터 서버 `cad6be6c` → `bfdf10d3`, 바뀐 `rules.yml`로 Grafana만 재시작 · 상태 정상, Alloy는 같아 건너뜀, 약 12초) | [#744](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/744) |
| Alloy 메모리 한도 384Mi 반영 | 운영 앱 서버, 2026-12-02. 서버에서 `docker compose config` 검사 뒤 `up -d --no-deps alloy` | 통과 (232 / 256MiB(90.6%) → 248.9 / 384MiB(64.8%), `GOMEMLIMIT=320MiB`, 구성 요소 전부 healthy, 지표 · 추적 · 로그 수집 계속됨, 다른 서비스 재시작 없음) | [#747](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/747) |

### 4.2 한계와 남은 작업

| 한계 | 현재 상태 | 대응 |
| --- | --- | --- |
| 서버 이중화 아님 | 서버 2대는 역할 분리일 뿐입니다. 파드를 2개 띄워도 같은 EC2 위라 EC2가 꺼지면 함께 멈춥니다. 파드 이중화는 프로세스 장애와 배포 공백만 막습니다. | 자동 재시작, EBS 보존, DB 일일 백업으로 대응합니다. DB 복제 · Kafka 클러스터는 다음 단계로 남겼습니다 ([deploy.md 「한계와 백업」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/deploy.md#L70-L76)). |
| DB 백업 | 데이터 서버 cron이 매일 17:30에 서비스 DB마다 `pg_dump -Fc`를 S3에 올리고 7일 보관합니다. | 17:30은 EC2가 18:00에 꺼지는 지침에 맞춰 정한 시각입니다. 지금은 서버가 24시간 켜져 있어도 같은 시각에 실행합니다. |
| 서버 운영 시간 | 운영진 지침은 EC2 09:00~18:00 자동 실행이지만, 지금 두 서버는 24시간 켜져 있습니다(2026-12-01 확인) ([aws.md](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/docs/infra/aws.md#L34)). | 꺼졌다 켜질 수 있다고 보고 Redis AOF는 그대로 둡니다 ([deploy.md](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/docs/infra/deploy.md#L80)). |
| 헬스체크가 포트 확인만 함 | compose 헬스체크와 K3s readiness는 8080 포트가 열렸는지만 봅니다. | actuator를 붙이면 HTTP 확인으로 바꿀 예정입니다(코드 주석 기준, Issue 없음). |
| 서버 compose 파일 수동 관리 | 서버의 compose 파일은 develop 파일로 사람이 교체합니다. | CD 대상 아님 (#591 「To Reviewers」). |
| 앱 서버 compose 파일은 자동 반영 안 됨 | 관측 설정(`docker-compose.observability.yml` · `deploy/observability/**`)은 12/2부터 「Observability Deploy」가 반영합니다. 다만 앱 서버 `docker-compose.app.yml`(Alloy 서비스 정의 · 메모리 한도 등)은 CD와 이 워크플로 어느 쪽도 다시 만들지 않습니다. | 바꾸면 서버에서 develop 파일로 교체한 뒤 해당 서비스만 `up -d --no-deps`로 다시 만듭니다(예: [#747](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/747)) → [트러블슈팅: 데이터 서버 관측 설정 미반영](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%84%9C%EB%B2%84-%EA%B4%80%EC%B8%A1-%EC%84%A4%EC%A0%95-%EB%AF%B8%EB%B0%98%EC%98%81) |
| 옛 이미지 정리 범위 | CD 배포 뒤에만 돌아, `apply.sh` 등 손으로 한 배포 뒤에는 다음 CD까지 정리되지 않습니다. 정리하는 순간 내려가는 중인 옛 파드가 쓰는 이미지는 「사용 중」으로 남깁니다(12/2 첫 실행에서 ai가 3개를 남김). | 다음 CD 실행 때 정리됩니다. 급하면 서버에서 `bash deploy/scripts/cleanup-images.sh --apply`를 직접 실행합니다. |
| 처음 올리기 수동 | 새 서비스 · 새 Secret은 사람이 먼저 띄웁니다. | `deploy/k3s/README.md` 절차를 따릅니다. |

## 5. 참고 자료

- 설계: [deploy.md](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/deploy.md) · [aws.md](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/aws.md) · [ADR 0014](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/decisions/0014-gateway-market-k3s-two-pods.md) · [ADR 0011 서킷 브레이커 미사용](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/decisions/0011-no-circuit-breaker.md)
- 이미지 정리: [cleanup-images.sh](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/deploy/scripts/cleanup-images.sh) · [cd.yml 「옛 이미지 정리」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/.github/workflows/cd.yml#L368-L371) · [deploy.md 「CI/CD」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/docs/infra/deploy.md#L57)
- 구성 파일: [Dockerfile](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/Dockerfile) · [cd.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/.github/workflows/cd.yml) · [ci.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/.github/workflows/ci.yml) · [deploy/k3s/README.md](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/deploy/k3s/README.md)
- 관련 Wiki: [market 택배 예약 큐 설계 및 구현](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/market-%ED%83%9D%EB%B0%B0-%EC%98%88%EC%95%BD-%ED%81%90-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84)(market 파드 2개에서 큐를 나눠 처리하는 방법) · [infra 트러블슈팅: 데이터 서버 관측 설정 미반영](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%84%9C%EB%B2%84-%EA%B4%80%EC%B8%A1-%EC%84%A4%EC%A0%95-%EB%AF%B8%EB%B0%98%EC%98%81)
