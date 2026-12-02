> **담당 범위:** 설계 · 구현 · 운영 측정 · 운영 반영
>
> **대상:** `deploy/observability/alloy/config.alloy`(앱 서버 Alloy), `common/common-logging`(주석만), 데이터 서버 Tempo
>
> **관련 Issue·PR:** [#662](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/662) · [#738](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/738)(꼬리 샘플링 · 전후 측정) · 상위 [#660](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/660)(부하 한계 개선) · 발견: [#629](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/629)(MSA 운영 부하 측정) · 후속: [#747](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/747)(Alloy 메모리 한도) · [#745](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/745)(관측 설정 자동 반영)
>
> **정리 기준:** [`a53b5e4a`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/a53b5e4a89f7a2773b8daf5fea98179bf219a48c) (develop, 2026-12-02). 구현 · 측정 내용의 근거 링크는 머지 커밋 [`260fcf40`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/260fcf40e15ac91135247c9d6271a541a578e3f8) 그대로 둡니다
>
> **정리 기준일:** 2026.12.02

## 목차

1. [구현 배경 및 주요 작업](#1-구현-배경-및-주요-작업)
2. [요구사항 및 정책](#2-요구사항-및-정책)
3. [설계 및 기술적 의사결정](#3-설계-및-기술적-의사결정)
4. [아키텍처 및 처리 흐름](#4-아키텍처-및-처리-흐름)
5. [주요 구현 내용](#5-주요-구현-내용)
6. [테스트 및 검증 결과](#6-테스트-및-검증-결과)
7. [한계 및 개선 사항](#7-한계-및-개선-사항)
8. [참고 자료](#8-참고-자료)

---

## 1. 구현 배경 및 주요 작업

분산 추적을 처음 도입할 때([ADR 0027](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/260fcf40e15ac91135247c9d6271a541a578e3f8/docs/decisions/0027-tempo-distributed-tracing.md))는 트래픽이 적다고 보고 모든 요청을 추적해 Tempo에 저장했습니다. 그런데 MSA 운영 부하 측정([#629](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/629))에서 「부하 뒤 Tempo가 데이터 서버 CPU 67~72%를 10분 넘게 쓴다」는 관찰이 나왔고([perf/README.md](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/260fcf40e15ac91135247c9d6271a541a578e3f8/perf/README.md#L130)), 이 수치가 데이터 서버 CPU · p95 비교에 섞였습니다.

그래서 Tempo에 저장하는 양을 줄이되, 장애를 볼 때 필요한 오류 · 느린 요청의 추적은 빠짐없이 남기도록 바꿨습니다. 주요 작업은 다음과 같습니다.

- 앱 서버 Alloy에 꼬리 샘플링(`otelcol.processor.tail_sampling`)을 추가했습니다.
- 결정을 [ADR 0036](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/260fcf40e15ac91135247c9d6271a541a578e3f8/docs/decisions/0036-tail-sampling-alloy.md)으로 남기고 0027의 「샘플링 100%」를 대체했습니다.
- 운영에서 같은 데이터로 적용 전후를 이어서 측정해 Tempo 부하와 서비스 지연을 비교했습니다.

## 2. 요구사항 및 정책

| 항목 | 정책 |
| --- | --- |
| 서비스 쪽 샘플링 | 그대로 100%(`management.tracing.sampling.probability: 1.0`)입니다. 로그의 traceId는 모든 요청에 계속 찍힙니다. |
| Tempo에 남기는 추적 | 아래 정책 중 하나라도 맞으면 남깁니다. |
| 오류 | span 상태 `ERROR`(처리 중 예외) |
| 5xx | span 태그 `outcome=SERVER_ERROR`(예외 없이 503 등으로 끝난 요청) |
| 느린 요청 | 추적 전체가 500ms 초과 |
| 나머지 정상 요청 | 10% |
| 판단 시점 | 첫 span을 받은 뒤 10초 기다려 같은 traceId의 span을 모은 다음 판단합니다. |
| 완료 기준 | 같은 부하에서 Tempo · 데이터 서버 CPU 감소 수치, 로그 ↔ 추적 이동(traceId)이 계속 동작 ([#662](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/662)) |

## 3. 설계 및 기술적 의사결정

줄이는 위치를 세 곳 중에서 골랐습니다. 장애를 볼 때 로그에서 누르는 traceId는 대부분 오류 · 느린 요청이라, 결과를 보고 고르는 꼬리 샘플링이면 그 추적은 항상 Tempo에 남습니다. 설정은 Alloy 파일 하나만 바뀌고 서비스 코드 · 이미지는 그대로입니다.

| 안 | 결과 |
| --- | --- |
| 서비스에서 10%만 보내기(앞단 샘플링, `probability: 0.1`) | 제외. 요청이 시작될 때 정하므로 오류 · 느린 요청도 90%가 사라지고, 로그의 traceId를 눌러도 대부분 빈 화면이 됩니다. |
| **앱 서버 Alloy에서 꼬리 샘플링** | **채택.** 오류 · 5xx · 느린 요청은 전부, 나머지만 10% 남깁니다. 대신 판단을 기다리는 10초 동안 Alloy가 추적을 메모리에 들고 있습니다. |
| Tempo 쪽에서 거르기 | 제외. Tempo가 다 받은 뒤 버리는 것이라 데이터 서버 부하가 줄지 않습니다. |

5xx는 span 상태만으로는 잡히지 않는 경우가 있습니다. Gateway가 연결 풀 대기 초과로 503을 돌려주는 요청처럼 예외 없이 끝난 응답은 `ERROR` 상태가 아니어서, Micrometer가 span에 붙이는 `outcome` 태그로 한 번 더 잡았습니다.

## 4. 아키텍처 및 처리 흐름

서비스(compose 컨테이너 · K3s 파드)는 지금처럼 모든 span을 OTLP HTTP로 앱 서버 Alloy에 보냅니다. Alloy가 같은 traceId의 span을 10초 동안 모아 정책을 판단하고, 남길 추적만 묶어서 데이터 서버 Tempo로 보냅니다.

```mermaid
flowchart LR
    S[서비스 · 파드<br/>샘플링 100%] -->|OTLP HTTP 4318| R[Alloy receiver]
    R --> T[tail_sampling<br/>10초 대기 후 판단]
    T -->|오류 · 5xx · 500ms 초과 · 나머지 10%| B[batch]
    T -.->|나머지 90% 버림| X((버림))
    B -->|OTLP gRPC 4317| Tempo[데이터 서버 Tempo]
```

## 5. 주요 구현 내용

수신기 출력을 `batch`에서 `tail_sampling`으로 바꾸고, 그 뒤에 기존 `batch` → Tempo 내보내기를 그대로 이었습니다([config.alloy L17-L81](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/260fcf40e15ac91135247c9d6271a541a578e3f8/deploy/observability/alloy/config.alloy#L17-L81)).

```alloy
otelcol.processor.tail_sampling "traces" {
  decision_wait               = "10s"
  num_traces                  = 5000
  expected_new_traces_per_sec = 200

  policy {
    name = "error-status"
    type = "status_code"

    status_code {
      status_codes = ["ERROR"]
    }
  }

  policy {
    name = "server-error"
    type = "string_attribute"

    string_attribute {
      key    = "outcome"
      values = ["SERVER_ERROR"]
    }
  }

  // 「slow」(latency, threshold_ms = 500) · 「sample-rest」(probabilistic, sampling_percentage = 10) 정책은 같은 형식이라 생략

  output {
    traces = [otelcol.processor.batch.traces.input]
  }
}
```

정책 4개는 하나라도 맞으면 남기는(OR) 방식으로 판단합니다. 전체 설정은 위 고정 링크에 있습니다.

| 설정 | 값 | 이유 |
| --- | --- | --- |
| `decision_wait` | 10s | 서비스 간 호출 · Kafka 이벤트로 이어진 span이 다 도착할 시간을 둡니다. |
| `num_traces` | 5000 | 판단을 기다리며 메모리에 들고 있는 추적 수 상한입니다. 부하 측정 최대(초당 약 200) × 10초 = 2천 건의 2.5배로 잡았습니다. 넘치면 오래된 것부터 버립니다. |
| `expected_new_traces_per_sec` | 200 | 내부 자료구조 크기를 잡는 기대값입니다. |

서비스 쪽 `common-logging.yml`은 샘플링 값 `1.0`을 그대로 두고 주석만 고쳤습니다([common-logging.yml L20-L24](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/260fcf40e15ac91135247c9d6271a541a578e3f8/common/common-logging/src/main/resources/common-logging.yml#L20-L24)).

## 6. 테스트 및 검증 결과

### 6.1 설정 · 정책 검증

| 시나리오 | 환경·확인 방법 | 결과 | 근거 |
| --- | --- | --- | --- |
| 설정 문법 | 로컬, `grafana/alloy:v1.9.1`의 `fmt` · `validate` | 통과 | [PR #738](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/738) |
| 정책 동작 | 로컬 Alloy에 같은 정책을 넣고 OTLP로 시험 추적 303건 전송, 남은 추적을 debug 출력으로 확인 | 통과 (오류 · 5xx · 느린 추적 3건 모두 남음, 정상 300건 중 33건(11%)만 남음) | [PR #738](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/738) |
| `outcome` 태그 | 운영 Tempo에서 `outcome=SUCCESS` · `outcome=SERVER_ERROR` 검색 | 통과 (두 값 모두 Gateway 루트 span에 붙음) | [perf/README.md L174-L202](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/260fcf40e15ac91135247c9d6271a541a578e3f8/perf/README.md#L174-L202) |
| 운영 반영 뒤 | 머지 뒤 앱 서버 Alloy에 develop 설정 적용(2026-12-02), 공개 주소로 상품 목록 100건 요청 | 통과 (Tempo에 Gateway 추적 8건 남음) | 이 문서 7절 |

### 6.2 운영 전후 측정 (2026-12-01)

샘플링 100%(전)와 꼬리 샘플링(후)을 같은 seed 데이터로 이어서 쟀습니다. 측정 직전 운영 데이터를 스냅샷(`save pre662`)으로 저장하고, 둘러보기 10~160 · 섞어서 10~40을 단계마다 3분씩 유지했습니다. 측정마다 뒤 10분은 부하 없이 Tempo만 기록했습니다. 「후」는 측정 동안만 서버 Alloy에 PR 브랜치 설정을 넣었다가 끝난 뒤 develop 설정으로 되돌렸습니다.

Prometheus가 Tempo를 수집하지 않아서, Tempo 수치는 측정 앞뒤로 Tempo `/metrics`의 `process_cpu_seconds_total`(CPU 누적 초) · `tempo_distributor_spans_received_total` · `tempo_ingester_traces_created_total`을 읽어 뺀 값입니다.

| Tempo | 전 | 후 | 변화 |
| --- | --- | --- | --- |
| 받은 span (둘러보기 + 섞어서) | 513,640 | 247,976 | −52% |
| 만든 추적 | 89,957 | 36,800 | −59% |
| CPU 누적: 둘러보기 중 16분 + 뒤 10분 | 38.7 + 55.5 = 94.2초 | 32.6 + 19.3 = 51.9초 | −45% |
| CPU 누적: 섞어서 중 10분 + 뒤 10분 | 51.3 + 7.8 = 59.1초 | 7.9 + 29.6 = 37.6초 | −36% |
| 둘러보기 40 단계 Gateway 추적 (Tempo 검색) | 6,407 | 637 (9.9%) | 정상 요청은 10%만 남습니다. |

| 시나리오 · 단계 | 전: Gateway p95 · 에러 · 앱 서버 CPU 평균 · 데이터 서버 CPU 최대 | 후 |
| --- | --- | --- |
| 둘러보기 40 | 42ms · 0% · 44% · 32% | 35ms · 0% · 35% · 30% |
| 둘러보기 80 | 287ms · 0% · 53% · 64% | 75ms · 0% · 47% · 56% |
| 둘러보기 160 | 4,504ms · 28.7% · 71% · 95% | 4,477ms · 27.4% · 68% · 95% |
| 섞어서 10 | 329ms · 0% · 88% · 45% | 101ms · 0% · 40% · 31% |
| 섞어서 20 | 211ms · 0% · 63% · 49% | 121ms · 0% · 44% · 45% |
| 섞어서 40 | 5,369ms · 3.15% · 75% · 99% | 3,330ms · 0.57% · 64% · 100% |

측정에서 확인한 내용은 다음과 같습니다.

- **오류 추적은 남습니다.** 「후」 둘러보기 160 단계에서 생긴 503 추적 7,109건이 Tempo에 있어, 로그의 오류 traceId로 추적 이동이 그대로 됩니다.
- **Tempo가 받는 양은 절반, Tempo CPU는 36~45% 줄었습니다.** 다만 Tempo가 쓰는 CPU 자체가 작습니다(부하 중 평균 vCPU의 3~5%). 부하 뒤 컴팩션 때 순간 최대 176%(1.76 vCPU)까지 오르지만 10분 평균은 10% 안팎입니다. #629의 「67~72%」는 [#680](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/680)에서 컴팩션 상한을 걸기 전 숫자로 봅니다.
- **한계 단계는 그대로입니다.** 둘러보기 80 · 섞어서 20~40에서 한계가 나오고, 데이터 서버 CPU 최대는 PostgreSQL이 대부분이라 샘플링으로 거의 바뀌지 않습니다.
- **Alloy 메모리는 전후 같습니다.** 앱 서버 Alloy(한도 256m)는 부하 중 222~230MiB였고, 재시작 직후 한 번 248MiB까지 올랐습니다. 재시작 · OOMKilled는 0입니다.
- **운영 데이터는 되돌렸습니다.** 측정 뒤 `restore pre662`로 복원했고, 회원 · 상품 · 주문 · 지갑 · 알림 · 정산 수가 측정 전과 같음을 확인했습니다.

전체 원본은 [perf/README.md 「추적 꼬리 샘플링 전후 (#662)」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/260fcf40e15ac91135247c9d6271a541a578e3f8/perf/README.md#L174-L202)와 [k6 결과](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/tree/260fcf40e15ac91135247c9d6271a541a578e3f8/perf/k6/results)의 `*-662-*` 파일에 있습니다.

## 7. 한계 및 개선 사항

| 항목 | 내용 |
| --- | --- |
| 비교 조건 차이 | 앱 서버 CPU · 낮은 단계 p95가 「후」에 낮은 것은 샘플링 효과만이 아닙니다. 「전」 둘러보기는 스냅샷 저장으로 서비스가 재시작한 지 약 5분, 섞어서는 약 34분 뒤에 시작해 찬 JVM 영향이 섞였습니다. Tempo 수치는 Tempo 자신의 카운터라 이 영향을 받지 않습니다. |
| 정상 요청 추적 | 정상 요청은 로그에 traceId가 있어도 Tempo에 추적이 없을 수 있습니다(90%). |
| Alloy 메모리 여유 | 한도 256m일 때 평소에도 87~91%(2026-12-02 232MiB, 「메모리 (앱 서버 컨테이너)」 알림 기준 90%)를 썼습니다. 2026-12-02 한도를 384m + `GOMEMLIMIT=320MiB`로 올려 248.9 / 384MiB(64.8%)가 됐습니다([#747](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/747), [docker-compose.app.yml L156-L158](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/a53b5e4a89f7a2773b8daf5fea98179bf219a48c/docker-compose.app.yml#L156-L158)). |
| 운영 반영 방식 | 이 변경은 머지 뒤 2026-12-02에 앱 서버 `config.alloy`를 develop 내용으로 바꾸고 `docker restart replant-alloy`로 손으로 반영했습니다. 같은 날부터는 Alloy 설정이 바뀐 머지를 「Observability Deploy」가 검사 · 반영 · 재시작합니다([#745](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/745)). 관측 설정이 서버에 늦게 반영된 일은 [infra 트러블슈팅: 데이터 서버 관측 설정 미반영](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%84%9C%EB%B2%84-%EA%B4%80%EC%B8%A1-%EC%84%A4%EC%A0%95-%EB%AF%B8%EB%B0%98%EC%98%81)에 정리했습니다. |

## 8. 참고 자료

- 설계: [ADR 0036](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/260fcf40e15ac91135247c9d6271a541a578e3f8/docs/decisions/0036-tail-sampling-alloy.md) · [ADR 0027](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/260fcf40e15ac91135247c9d6271a541a578e3f8/docs/decisions/0027-tempo-distributed-tracing.md) · [observability.md 「구성」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/260fcf40e15ac91135247c9d6271a541a578e3f8/docs/infra/observability.md#L14)
- 측정: [perf/README.md 「추적 꼬리 샘플링 전후 (#662)」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/260fcf40e15ac91135247c9d6271a541a578e3f8/perf/README.md#L174-L202) · [MSA 운영 측정 PR #629](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/629)
- 공식 문서: [Grafana Alloy `otelcol.processor.tail_sampling`](https://grafana.com/docs/alloy/latest/reference/components/otelcol/otelcol.processor.tail_sampling/)
- 관련 Wiki: [infra 관측 구성 설계 및 구현](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%EA%B4%80%EC%B8%A1-%EA%B5%AC%EC%84%B1-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84) · [infra 트러블슈팅: Tempo 컴팩션 OOMKilled](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-Tempo-%EC%BB%B4%ED%8C%A9%EC%85%98-OOMKilled)
