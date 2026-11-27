> **담당 범위:** 원인 조사 · 수정 · 재측정
>
> **대상:** `gateway` (`deploy/k3s/gateway.yaml`, `gateway/src/main/resources/application.yml`, `GatewayExceptionHandler`)
>
> **관련 Issue·PR:** [#661](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/661) · [#675](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/675)(힙 · 연결 풀 상한) · [#676](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/676)(재측정) · 발견: [#629](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/629)(MSA 운영 부하 측정)
>
> **정리 기준:** [`ab822eb4`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/ab822eb48f92706ceebedfae00cef70dc7af94ca) (develop, 2026-11-27)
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

2026-11-22 MSA 운영 서버 부하 측정([PR #629](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/629)) 중 과부하 구간에서 Gateway 파드가 `OOMKilled`(종료 코드 137)로 재시작했습니다. 19:45에는 파드 2개가 함께 죽었고, 20:19에도 다시 일어났습니다. Gateway는 모든 외부 요청의 입구라 파드가 모두 내려간 동안에는 외부 요청 전체가 실패합니다.

| 항목 | 내용 |
| --- | --- |
| 환경 | 앱 서버 t3.large의 K3s, Gateway 파드 2개 · 메모리 한도 512Mi, JVM `MaxRAMPercentage=70`(이미지 기본값) |
| 발생 조건 | 둘러보기 160 rps, 섞어서 40 rps 단계 |
| 관찰 | 둘러보기 160에서 에러 79% + Gateway 2파드 OOMKilled, 섞어서 40에서 p95 9,970ms · 에러 89.8% |
| 기록 | 측정 중 저장한 파드 상태(`Last State: Terminated`, `Reason: OOMKilled`, `Exit Code: 137`)와 직전 로그 (`perf/k6/results/msa-incidents/`) |

## 2. 원인 조사

### 2.1 힙만 보면 여유가 있어 보였습니다

JVM 힙 지표만 보면 한도 안에 들어가 보였습니다. 하지만 컨테이너가 쓰는 메모리는 힙만이 아닙니다. 운영 Prometheus(11/22) 지표로 나눠 보면 아래와 같았습니다([PR #675](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/675)).

| 구성 | 크기 | 확인 방법 |
| --- | --- | --- |
| 힙 최대 | 약 360MiB | 512Mi × 70% |
| 비힙(메타스페이스 · 코드 캐시 등) | 약 125MiB | JVM 지표 |
| 네이티브(Netty 다이렉트 버퍼 · 스레드 등) | 약 100MiB | 컨테이너 메모리 − JVM committed로 간접 추정 |
| 합계 | 약 585MiB | 한도 512Mi 초과 |

Netty 다이렉트 메모리는 Netty가 스스로 관리해 `jvm_buffer_memory_used_bytes{id="direct"}`에 0으로 나옵니다. 그래서 컨테이너 메모리에서 JVM committed를 뺀 값으로 추정했습니다.

### 2.2 서비스가 느려지면 요청이 힙에 쌓였습니다

Gateway의 서비스 연결 풀은 기본값(`elastic`)이라 상한이 없었습니다. 뒤 서비스가 느려지면 응답을 기다리는 요청이 계속 늘어 힙에 쌓였습니다. 20:19 OOM 직전에는 평균 응답이 9초였고, 오래 살아남은 객체가 가는 Tenured 영역이 36MiB에서 233MiB로 늘었습니다. 힙이 이렇게 차면 Full GC가 치우기 전에 컨테이너 전체 메모리가 한도를 넘어 커널이 컨테이너를 죽입니다.

| 가설 | 판단 | 근거 |
| --- | --- | --- |
| 힙 + 비힙 + 네이티브가 한도를 넘음 | 맞음 | 합계 약 585MiB > 512Mi |
| 느린 서비스 때문에 붙잡힌 요청이 힙에 쌓임 | 맞음 | OOM 직전 평균 응답 9초, Tenured 36 → 233MiB |
| IP당 요청 제한 값이 문제 | 바꾸지 않음 | 제한 값은 유지하고 연결 풀 상한으로 대응했습니다 (#661 To-do). |

## 3. 해결 및 재발 방지

메모리 한도 512Mi는 그대로 두고, 그 안에 JVM이 들어가도록 맞추면서 요청이 쌓이는 길을 막았습니다. 한도를 늘리지 않아 앱 서버 전체 메모리 상한 합도 늘어나지 않습니다([PR #676](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/676) 「To Reviewers」).

### 3.1 JVM 메모리를 한도 안으로

Gateway만 이미지 기본 JVM 옵션을 덮어씁니다. 힙을 45%(약 230MiB)로 줄이고 다이렉트 메모리를 64m로 묶어, 합계가 약 455MiB가 되도록 했습니다. 메모리가 바닥나면 이상한 상태로 남지 않고 바로 종료되도록 `ExitOnOutOfMemoryError`도 켰습니다([gateway.yaml#L41-L52](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/deploy/k3s/gateway.yaml#L41-L52)).

```yaml
# deploy/k3s/gateway.yaml L41-52
          # 이미지 기본(MaxRAMPercentage=70)을 Gateway만 덮어쓴다 (#661).
          # 70%면 힙 360 + 비힙 약 125 + Netty · 스레드 등 약 100 = 약 585MiB로 한도 512Mi를 넘어,
          # 힙이 차면 GC가 치우기 전에 커널이 컨테이너를 죽였다(OOMKilled). 45%면 힙 약 230 → 합 약 455MiB
          env:
            - name: JAVA_TOOL_OPTIONS
              value: "-XX:MaxRAMPercentage=45 -XX:MaxDirectMemorySize=64m -XX:+ExitOnOutOfMemoryError -Duser.timezone=Asia/Seoul"
          resources:
            requests:
              cpu: 100m
              memory: 512Mi
            limits:
              memory: 512Mi
```

### 3.2 서비스 연결 풀에 상한

연결 풀을 `fixed`로 바꿔 서비스 주소마다 · 파드마다 연결을 100개까지만 쓰고, 자리가 없으면 1초만 기다리게 했습니다. 풀 지표도 켰습니다([application.yml#L35-L42](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/gateway/src/main/resources/application.yml#L35-L42)).

```yaml
# gateway/src/main/resources/application.yml L38-42
            pool:
              type: fixed
              max-connections: 100
              acquire-timeout: 1000
              metrics: true
```

### 3.3 자리 대기 초과는 503

자리를 1초 안에 얻지 못하면 reactor-netty가 `PoolAcquireTimeoutException`을 던집니다. 이 예외는 `TimeoutException`의 하위라 그대로 두면 504(응답 타임아웃, 결과 불명)로 나갔습니다. 하지만 이 경우 요청은 서비스에 가지 않았으므로 503(다시 시도해도 안전)이 맞습니다. 그래서 `TimeoutException`보다 먼저 이 예외를 걸러 503으로 바꿨습니다. reactor-netty가 이 예외 클래스를 내부 패키지에 숨겨 두어 클래스 이름으로 비교합니다([GatewayExceptionHandler.java#L56-L68](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/gateway/src/main/java/com/justcommit/backend/gateway/error/GatewayExceptionHandler.java#L56-L68)).

```java
// GatewayExceptionHandler.java L61-68
      // 연결 풀 자리 대기 초과 (#661): 요청이 서비스에 가지 않았으니 503. TimeoutException의 하위라 504보다 먼저 거름.
      // reactor-netty가 reactor-pool을 내부 패키지로 숨겨 둬서 클래스 이름으로 본다
      if (POOL_ACQUIRE_TIMEOUT.equals(t.getClass().getSimpleName())) {
        return GatewayErrorCode.SERVICE_UNAVAILABLE;
      }
      if (t instanceof TimeoutException) {
        return GatewayErrorCode.GATEWAY_TIMEOUT;
      }
```

| 변경 | 효과 |
| --- | --- |
| 힙 45% · 다이렉트 64m | JVM 전체가 한도 512Mi 안에 들어갑니다. |
| 연결 풀 100 · 자리 대기 1초 | 서비스가 느려져도 붙잡힌 요청이 무한히 쌓이지 않고 1초 뒤 끊깁니다. |
| 자리 대기 초과 503 | 프론트가 「서비스에 가지 않은 요청」으로 알고 다시 시도할 수 있습니다. 504(결과 불명)와 구분됩니다 ([resilience](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/conventions/resilience.md#L14-L22)). |

운영 반영은 CD로 이미지를 배포한 뒤 `bash deploy/k3s/apply.sh deploy/k3s/gateway.yaml`로 매니페스트를 적용했습니다. 11/27 운영 파드에서 힙 232MiB · 다이렉트 64m를 확인했습니다(#661 To-do 근거).

## 4. 검증과 남은 영향

### 4.1 같은 조건 재측정

11/27 운영 서버에서 #629와 같은 k6 스크립트 · 단계 · 3분 유지로 OOM이 났던 둘러보기 · 섞어서를 다시 쟀습니다([PR #676](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/676), [perf/README.md#L152-L171](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/perf/README.md#L152-L171)).

| 시나리오 · 단계 | 변경 전 (#629) Gateway rps · p95 · 에러 | 변경 후 (#661) Gateway rps · p95 · 에러 |
| --- | --- | --- |
| 둘러보기 40 | 40.0 · 33ms · 0% | 40.4 · 42ms · 0% |
| 둘러보기 80 | 86.2 · 144ms · 0% | 75.5 · 701ms · 0% |
| 둘러보기 160 | 에러 79% · Gateway 2파드 OOMKilled | 161.1 · 4,197ms · 31% (503) |
| 섞어서 10 | 11.7 · 362ms · 0% | 11.3 · 627ms · 0% |
| 섞어서 20 | 21.5 · 1,002ms · 0% | 19.7 · 201ms · 0% |
| 섞어서 40 | 34.0 · 9,970ms · 89.8% | 42.6 · 3,827ms · 0.75% |

- Gateway 재시작 0회 · OOMKilled 0회였고, 컨테이너 메모리는 최대 446MiB / 512Mi였습니다.
- 둘러보기 160에서는 product 쪽 연결 풀 100개가 차고 대기가 최대 97까지 늘었습니다. Gateway가 1초 뒤 503 7,626건으로 끊었고 504는 0건이었습니다. 붙잡힌 요청이 쌓이지 않아 힙 사용은 최대 약 150MiB였습니다.
- 둘러보기 160의 에러 31%는 Gateway가 버틴 대신 503으로 돌려보낸 요청입니다. 처리 한계 자체는 그대로입니다(4.3).

### 4.2 자동 테스트

| 시나리오 | 환경·확인 방법 | 결과 | 근거 |
| --- | --- | --- | --- |
| 연결 풀 자리가 모두 차면 기다리다 503, 요청은 서비스에 가지 않음 | `ConnectionPoolFullIntegrationTest`(자리 1개 · 대기 0.3초) | 통과 | [ConnectionPoolFullIntegrationTest.java#L35-L55](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/gateway/src/test/java/com/justcommit/backend/gateway/error/ConnectionPoolFullIntegrationTest.java#L35-L55) |
| 503 처리를 빼면 새 테스트가 504로 실패 | PR 작성 당시 확인 | 통과 | PR #675 「To Reviewers」 |
| 512m 컨테이너에서 JVM 옵션 적용 | 로컬 512m 컨테이너 | 통과 (힙 232MiB · 다이렉트 64m · SerialGC) | 같은 PR |
| Gateway 오류 처리 테스트 재실행 | 정리 기준 커밋, 로컬 `./gradlew :gateway:test --tests 'com.justcommit.backend.gateway.error.*'` | 통과 (`ConnectionPoolFullIntegrationTest` 1건 · `ServiceFailureIntegrationTest` 5건, 실패 0) | 2026-11-27 문서 작성 중 로컬 Windows 11에서 실행 |

### 4.3 남은 영향

| 항목 | 내용 |
| --- | --- |
| 처리 한계는 그대로 | 한계는 여전히 둘러보기 80 · 섞어서 20~40입니다. 병목은 데이터 서버 CPU와 product DB 연결 대기(160에서 대기 188)입니다. |
| 둘러보기 80 p95 증가 | 144 → 701ms로 늘었지만 product p95 자체가 557ms라 Gateway 원인은 아닙니다. 원인은 확인하지 못했습니다. |
| 비교 조건 차이 | 재측정 때 데이터 서버 Tempo가 메모리 한도 256MB에서 OOMKilled로 계속 재시작 중이었습니다. #629 때는 Tempo가 데이터 서버 CPU 67~72%를 쓰던 상태라, 데이터 서버 CPU와 낮은 단계 p95는 그대로 비교하지 않습니다. Tempo 문제는 별도 트러블슈팅 문서에서 다룹니다. |
| SSE 구독 | SSE 구독도 notification 쪽 연결 풀 자리를 하나씩 차지합니다. 파드 2개 기준 동시 구독은 200까지입니다. |
| 측정 데이터 되돌리기 | `restore base`가 base 저장 뒤 생긴 실제 회원까지 지운 일(11/22)이 있어, 측정 직전 스냅샷(`save pre661` → `restore pre661`)으로 되돌리는 방식으로 바꿨습니다. 측정 전과 회원 · 상품 · 주문 수가 같음을 확인했습니다. |

## 5. 참고 자료

- 측정: [MSA 운영 측정 PR #629](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/629) · [재측정 PR #676](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/676) · [perf/README.md 「Gateway 메모리 조정 뒤 재측정」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/perf/README.md#L152-L171)
- 설계: [deploy.md 「메모리」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/deploy.md#L15-L32) · [resilience](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/conventions/resilience.md)
- 관련 Wiki: [infra 서버 구성 및 배포](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%EC%84%9C%EB%B2%84-%EA%B5%AC%EC%84%B1-%EB%B0%8F-%EB%B0%B0%ED%8F%AC) · [infra 관측 구성 설계 및 구현](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%EA%B4%80%EC%B8%A1-%EA%B5%AC%EC%84%B1-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84)
