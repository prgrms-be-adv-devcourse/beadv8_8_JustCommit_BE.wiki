> **담당 범위:** 원인 조사 · 운영 반영 · 재발 방지
>
> **대상:** 데이터 서버 `~/replant` 체크아웃(`docker-compose.observability.yml`, `deploy/observability/`), 앱 서버 Alloy 설정(`deploy/observability/alloy/config.alloy`)
>
> **관련 Issue·PR:** 발견: [#669](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/669) · [#739](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/739)(외부 생존 확인 운영 반영) · 같은 경로: [#738](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/738)(Alloy 꼬리 샘플링) · 마지막으로 반영돼 있던 커밋: [#682](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/682)(Grafana HTTPS 공개) · 재발 방지: [#744](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/744) · [#745](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/745)(관측 설정 자동 반영)
>
> **정리 기준:** [`a53b5e4a`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/a53b5e4a89f7a2773b8daf5fea98179bf219a48c) (develop, 2026-12-02). 1~3절 반영 작업의 근거 링크는 그때 커밋([`cad6be6c`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/cad6be6cfc433fec09cec9ef07222e7a9cf9c7b0)) 그대로 둡니다
>
> **정리 기준일:** 2026.12.02

## 목차

1. [증상과 영향 범위](#1-증상과-영향-범위)
2. [원인 조사](#2-원인-조사)
3. [해결 및 재발 방지](#3-해결-및-재발-방지)
4. [검증과 남은 영향](#4-검증과-남은-영향)
5. [참고 자료](#5-참고-자료)

---

## 1. 증상과 영향 범위

2026-12-02 외부 생존 확인(#669)을 운영에 반영하려고 데이터 서버에서 `~/replant`를 확인했을 때, 이 체크아웃이 develop 최신이 아니라 2026-11-27의 [`ab822eb4`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/ab822eb48f92706ceebedfae00cef70dc7af94ca)(PR #682 머지)에 머물러 있었습니다. Grafana 컨테이너도 2026-11-27에 시작한 상태 그대로였습니다.

그 결과 11/27 뒤에 develop에 머지된 알림 규칙 변경이 운영 Grafana에 한 번도 반영되지 않았습니다. 서버의 규칙 파일은 16개였고, 반영 직전 develop([`260fcf40`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/260fcf40e15ac91135247c9d6271a541a578e3f8/deploy/observability/grafana/provisioning/alerting/rules.yml))은 22개였습니다.

| 빠져 있던 변경 | develop 머지 (KST) | 운영에서 꺼져 있던 기간 |
| --- | --- | --- |
| 판매자 주문 대사 불일치 · 실행 실패 · 미실행 알림 3개 ([#712](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/712)) | 2026-11-30 17:51 | 약 2일 |
| 인출 확인 필요 · 인출 결과 불명 지연 · 은행 인증 실패 알림 3개 ([#737](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/737)) | 2026-12-02 01:30 | 약 3시간 |
| 배송 예약 · 취소 지연 알림의 요약 문구 수정 ([#684](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/684)) | 2026-11-27 17:46 | 약 5일 (판단 기준은 그대로, 문구만 차이) |

| 항목 | 내용 |
| --- | --- |
| 환경 | 데이터 서버 t3.medium, `~/replant`는 develop을 받은 git 체크아웃, Grafana 12.4.15 |
| 영향 | 위 기간 동안 판매자 주문 대사 · 인출 관련 문제가 생겼다면 Slack 알림이 오지 않았습니다. 반영 직전 값은 모두 정상 범위라(3절) 실제로 놓친 알림은 없는 것으로 봅니다. |
| 발견 경로 | 알림이 아니라, 다른 작업(#669)을 운영에 반영하려다 사람이 확인했습니다. |

## 2. 원인 조사

CD의 배포 job은 앱 서버에 설치한 self-hosted 러너(`replant-app`)에서만 실행되고, 바뀐 서비스의 이미지만 교체합니다([cd.yml#L142-L152](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/.github/workflows/cd.yml#L142-L152)). 데이터 서버의 관측 도구는 서버 `~/replant`에서 사람이 직접 띄우는 구성입니다([docker-compose.observability.yml#L4-L5](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/cad6be6cfc433fec09cec9ef07222e7a9cf9c7b0/docker-compose.observability.yml#L4-L5)). Grafana 알림 규칙도 파일로만 등록하고 화면에서 고칠 수 없어, 파일을 바꾼 뒤 Grafana를 재시작해야 반영됩니다([rules.yml#L1-L3](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/cad6be6cfc433fec09cec9ef07222e7a9cf9c7b0/deploy/observability/grafana/provisioning/alerting/rules.yml#L1-L3)).

| 확인한 것 | 결과 |
| --- | --- |
| 데이터 서버 반영 방법 | CD 대상이 아닙니다. 서버에서 `git pull` 후 해당 컨테이너를 다시 띄워야 합니다. |
| 앱 서버 Alloy 설정 | 앱 서버 `~/replant`는 git 체크아웃이 아니라 파일을 복사해 둔 폴더입니다. CD는 Alloy를 건드리지 않아, `config.alloy`를 직접 바꾸고 재시작해야 합니다([docker-compose.app.yml#L132-L145](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/docker-compose.app.yml#L132-L145)). 12/2 Alloy 꼬리 샘플링(#738)도 이렇게 반영했습니다. |
| 차이를 알려 주는 장치 | 없습니다. 머지된 PR이 운영에 반영됐는지 알려 주는 알림 · 점검이 없어, 관측 설정을 바꾼 PR 작성자가 직접 반영하지 않으면 그대로 남습니다. |

## 3. 해결 및 재발 방지

pull하면 꺼져 있던 알림 6개가 한꺼번에 켜집니다. 켜자마자 잘못 울리지 않도록 먼저 운영 Prometheus에서 각 알림의 지금 값을 확인했습니다.

| 알림 | 반영 직전 값 | 판단 |
| --- | --- | --- |
| 판매자 주문 대사 불일치 | `max(seller_order_reconciliation_mismatches)` = 0 | 정상 |
| 판매자 주문 대사 실행 실패 | 1시간 실패 실행 0 | 정상 |
| 판매자 주문 대사 미실행 | 마지막 성공 약 19시간 전 (기준 25시간) | 정상 |
| 인출 확인 필요 | `max(payment_cash_outs_review_required)` = 0 | 정상 |
| 인출 결과 불명 지연 | 대기 중인 `PENDING` 인출 없음 | 정상 |
| 은행 인증 실패 | 5분 401 응답 0 | 정상 |

그다음 데이터 서버에서 아래 순서로 반영했습니다(2026-12-02, #739 머지 [`cad6be6c`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/cad6be6cfc433fec09cec9ef07222e7a9cf9c7b0)).

1. `~/replant`에서 `git pull --ff-only origin develop` (로컬 변경 없음 확인)
2. `docker compose -f docker-compose.observability.yml up -d blackbox-exporter` (#739에서 추가한 컨테이너)
3. `docker restart replant-prometheus replant-grafana` (새 수집 대상 · 알림 규칙 읽기)

**재발 방지로 관측 설정을 머지 뒤 자동으로 반영합니다** ([#744](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/744), [PR #745](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/745), 머지 [`bfdf10d3`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/bfdf10d392c334e2bed76d9dccad620e32dd1d6c)). 데이터 서버에 self-hosted 러너(`team06-replant-data`, 라벨 `replant-data`)를 하나 더 두고, 관측 파일이 바뀐 develop 머지에서 워크플로 「Observability Deploy」가 돕니다.

| job | 러너 | 하는 일 |
| --- | --- | --- |
| `data` | 데이터 서버 `replant-data` | `~/replant`에 커밋하지 않은 변경이 있으면 멈춥니다. 없으면 `git pull --ff-only` 뒤 [`deploy/observability/apply.sh`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/deploy/observability/apply.sh)가 바뀐 파일을 쓰는 컨테이너만 다시 띄우고 Prometheus · Grafana 상태를 확인합니다. |
| `alloy` | 앱 서버 `replant-app` | 서버 Alloy 설정과 다르면 `alloy validate`로 검사한 뒤 바로 전 설정을 `.prev`로 두고 내용을 덮어쓰고, `replant-alloy`를 재시작합니다. 같으면 건너뜁니다. |

실행 조건은 `docker-compose.observability.yml` · `deploy/observability/**`가 바뀐 push이고, 레포 변수 `OBS_DEPLOY`가 `true`일 때만 돕니다([obs-deploy.yml L12-L16 · L27-L49](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/.github/workflows/obs-deploy.yml#L12-L49)). 데이터 서비스(PostgreSQL · Kafka · OpenSearch)는 건드리지 않습니다.

| 파일 | 반영 방법 (`apply.sh`) |
| --- | --- |
| `docker-compose.observability.yml` | `compose up -d` (바뀐 서비스만 새로 만들고, 새 서비스를 띄웁니다) |
| `prometheus.yml` | promtool로 검사한 뒤 Prometheus 재시작. 검사에 실패하면 아무것도 바꾸지 않고 멈춥니다 |
| `loki.yml` · `tempo.yml` · `blackbox.yml` | 해당 컨테이너 재시작 |
| `grafana/**` (알림 규칙 · 대시보드 · 데이터 소스) | Grafana 재시작 |

검토한 방법 중 이 방식을 골랐습니다. 반영 결과와 실패가 Actions에 남고, 사람이 잊어도 머지만으로 반영되기 때문입니다.

| 검토한 방법 | 결정 |
| --- | --- |
| 데이터 서버 self-hosted 러너가 반영 | 채택 |
| 데이터 서버 cron이 주기적으로 pull | 제외. 실패가 서버 로그에만 남고 Alloy는 따로 처리해야 합니다 |
| 반영 여부 점검 알림만 | 제외. 차이는 알 수 있지만 사람이 계속 반영해야 합니다 |
| 앱 서버 러너가 데이터 서버에 접속 | 제외. 앱 서버에 데이터 서버 접속 키를 둬야 합니다 |

## 4. 검증과 남은 영향

| 시나리오 | 환경·확인 방법 | 결과 | 근거 |
| --- | --- | --- | --- |
| 체크아웃 갱신 | 운영 데이터 서버, `git log -1` | 통과 (`cad6be6c`) | 반영 작업 중 직접 조회 |
| 알림 규칙 개수 | 반영 뒤 develop 기준 | 23개 (22개 + #739의 외부 접속 실패) | [rules.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/cad6be6cfc433fec09cec9ef07222e7a9cf9c7b0/deploy/observability/grafana/provisioning/alerting/rules.yml) |
| Grafana 재시작 | 운영, 공개 주소 `/grafana/api/health` · 재시작 뒤 2분 로그 | 통과 (200, 플러그인 관련을 뺀 `level=error` 로그 없음) | 반영 작업 중 직접 조회 |
| 새 수집 대상 | 운영 Prometheus `probe_success` | 통과 (프론트 · API 둘 다 1) | 반영 작업 중 직접 조회 |
| 켜진 알림이 바로 울리지 않음 | 반영 전 지금 값 확인 (3절) | 통과 (모두 정상 범위) | 반영 작업 중 직접 조회 |
| 자동 반영 첫 실행 | 운영, PR #745 머지 뒤 Observability Deploy [실행 46802640295](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/actions/runs/46802640295) | 통과 (데이터 서버 `cad6be6c` → `bfdf10d3` pull, 바뀐 `rules.yml`로 Grafana만 재시작 · Prometheus · Grafana 정상, Alloy는 같아 건너뜀, 약 12초) | [#744](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/744) |

| 남은 영향 | 내용 |
| --- | --- |
| 남은 수동 반영 | `docker-compose.app.yml`(앱 서버 compose: Alloy 서비스 정의 · 메모리 한도 등)은 CD와 Observability Deploy 어느 쪽도 다시 만들지 않아, 바꾸면 서버에서 직접 반영해야 합니다(예: [#747](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/747) Alloy 메모리 한도). |
| 자동 반영 실패 | 반영이 실패하면 Actions 실행이 실패로 남습니다. 서버 체크아웃에 손으로 고친 파일이 있으면 덮어쓰지 않고 멈춥니다. |
| 꺼져 있던 기간 | 판매자 주문 대사 알림 약 2일, 인출 알림 약 3시간 동안 알림이 없었습니다. 그 기간에 실제 문제가 있었는지는 알림 대신 대사 결과 테이블로 확인해야 합니다(이 문서에서는 확인하지 않음). |

## 5. 참고 자료

- 구성: [docker-compose.observability.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/cad6be6cfc433fec09cec9ef07222e7a9cf9c7b0/docker-compose.observability.yml) · [cd.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/1fc3d32a824fbdf4dec17104de758f7f64825b94/.github/workflows/cd.yml) · [rules.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/cad6be6cfc433fec09cec9ef07222e7a9cf9c7b0/deploy/observability/grafana/provisioning/alerting/rules.yml)
- 자동 반영: [obs-deploy.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/.github/workflows/obs-deploy.yml) · [apply.sh](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/deploy/observability/apply.sh) · [deploy.md 「CI/CD」 「관측 설정 반영」 행](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docs/infra/deploy.md#L58)
- 관련 Wiki: [infra 관측 구성 설계 및 구현](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%EA%B4%80%EC%B8%A1-%EA%B5%AC%EC%84%B1-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84) · [infra 서버 구성 및 배포](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%EC%84%9C%EB%B2%84-%EA%B5%AC%EC%84%B1-%EB%B0%8F-%EB%B0%B0%ED%8F%AC)
