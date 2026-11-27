> **담당 범위:** 원인 분석 · 설계 · 구현 · 테스트 · 재측정
>
> **관련 이슈:** [#574 OpenSearch 응답 없음 장애 시 LIKE 대체가 막히는 문제](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/574) (발견: [#571 검색 성능 측정](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/571))
>
> **관련 PR:** [PR #587 OpenSearch 응답 없음 장애 시 LIKE 대체가 막히던 문제](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/587)
>
> **초기 구현 기준:** develop [`a5fddf10`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/a5fddf106271690c3f05bae584cd5b13833d54ab)
>
> **작업 브랜치:** `jiwon/product-574-opensearch-pool-timeout` · 구현 커밋 [`310e35b1`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/310e35b16bfded3460147a51b784d002aa1ffb96)
>
> **머지 커밋:** [`c3f54c1b`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/c3f54c1bfe7423eea45ec3f22cdacc80a594d251) (2026-11-21)
>
> **정리 기준일:** 2026.11.27

상품 키워드 검색은 OpenSearch가 장애일 때 DB `LIKE` 검색으로 대신 응답하도록 만들어 두었습니다(#486). OpenSearch를 끈 상태(연결 거부)에서는 이 대체가 잘 동작했습니다.

그런데 검색 성능을 측정하던 중(#571), OpenSearch가 **꺼진 것이 아니라 응답 없이 멈춘** 상태에서는 대체가 사실상 동작하지 않는다는 것을 발견했습니다. 초당 10건의 검색만으로 요청의 76%가 60초 시간 초과로 실패했고, Tomcat 스레드 200개 중 152개가 묶였습니다. 이 상태가 이어지면 검색뿐 아니라 product의 다른 API까지 멈출 수 있었습니다.

이 문서는 원인을 찾은 과정과, 연결 풀 · 빌리기 대기 시간 · 동시 검색 상한 · 재시도 범위를 어떻게 정했는지를 #587 시점 기준으로 정리합니다. 이후 바뀐 내용은 9절에서 따로 다룹니다.

## 목차

1. [구현 배경 및 주요 변경 사항](#1-구현-배경-및-주요-변경-사항)
2. [원인 분석](#2-원인-분석)
3. [설계 및 기술적 판단](#3-설계-및-기술적-판단)
4. [주요 구현 내용](#4-주요-구현-내용)
5. [예외 처리 및 엣지 케이스](#5-예외-처리-및-엣지-케이스)
6. [테스트 및 검증](#6-테스트-및-검증)
7. [한계 및 개선 방향](#7-한계-및-개선-방향)
8. [핵심 기술적 판단 정리](#8-핵심-기술적-판단-정리)
9. [후속 작업에 따른 변경 사항](#9-후속-작업에-따른-변경-사항)
10. [참고 자료](#10-참고-자료)

---

## 1. 구현 배경 및 주요 변경 사항

### 1-1. 발견 경위

#571에서 상품 검색을 `LIKE`와 OpenSearch로 번갈아 바꾸며 로컬에서 쟀습니다. 측정 항목에 「장애 시 `LIKE` 대체 경로」가 있었고, OpenSearch 장애를 두 가지로 재현했습니다.

| 재현 방법 | 상태 | 결과 (상품 1만) |
|---|---|---|
| 컨테이너 중지 | 연결 거부 | 20 ~ 160 rps 모두 오류 0, p50이 `LIKE` 강제보다 약 5ms 느림 |
| `docker pause` | 연결은 되고 응답 없음 | 요청 하나는 약 4초 뒤 `LIKE`로 응답. 10 rps에서 처리 1.9 rps, 76%가 60초 초과, 30초 뒤 Tomcat 스레드 152 / 200 |

요청을 하나만 보낼 때는 4초 뒤에 대체가 동작했습니다. 그래서 「대체가 느릴 뿐 동작은 한다」고 보기 쉬웠지만, 부하가 조금만 있어도 요청이 줄을 서면서 사실상 멈췄습니다. 프로세스 일시정지나 네트워크 끊김처럼 **응답이 오지 않는** 장애에서는 검색뿐 아니라 product 전체가 멈출 수 있어서, 별도 이슈(#574)로 나눠 고치기로 했습니다.

### 1-2. 기존 구조 (#486 당시)

| 항목 | 값 | 출처 |
|---|---|---|
| 연결 시간 초과 · 읽기 시간 초과 | 1초 · 2초 | `application.yml` |
| 연결 풀 크기 | 서버당 5개 | 따로 정하지 않아 HttpClient5 기본값 |
| 풀에서 연결을 빌리는 대기 | 3분 | 따로 정하지 않아 HttpClient5 기본값 |
| 재시도 | `IOException`이면 1번 더 (연결 실패 · 읽기 시간 초과 모두) | `OpenSearchProductSearch` |
| 대체 | `ProductSearchUnavailableException` → `ProductSearchService`가 DB `LIKE` | #486 |

### 1-3. 주요 변경 사항

| 변경 | 전 | 후 |
|---|---|---|
| 연결 풀 (`max-connections`) | 5 (기본값) | 20 |
| 빌리기 대기 (`connection-request-timeout`) | 3분 (기본값) | 0.2초 |
| 동시 검색 상한 | 없음 | 세마포어 20개, 자리 대기 0.2초 |
| 재시도 | 연결 실패 · 읽기 시간 초과 모두 1회 | 연결 실패만 1회 |
| 풀 대기 초과 예외 | 잡지 않아 500이 날 수 있었음 | 원인이 `TimeoutException`이면 대체 |
| 응답 없을 때 대체까지 | 약 4초 + 줄 서는 시간 | 약 2초, 자리가 없으면 0.2초 |

---

## 2. 원인 분석

### 2-1. 요청 하나가 연결을 잡는 시간

응답 없는 OpenSearch에 검색 요청을 보내면 읽기 시간 초과(2초)까지 기다립니다. 기존 코드는 읽기 시간 초과도 `IOException`이라 1번 더 보냈으므로, 요청 하나가 연결을 **약 4초** 잡은 뒤에야 `LIKE`로 넘어갔습니다. 이슈 To-do의 첫 항목이 「연결 풀 크기 · 빌리기 대기 · 응답 시간 초과 · 재시도가 각각 대기 시간에 얼마나 더해지는지 정리」였던 이유입니다.

### 2-2. 연결 5개와 3분 대기가 만든 줄

연결 관리자(`PoolingAsyncClientConnectionManagerBuilder`)를 직접 만들면서 풀 크기를 정하지 않아, HttpClient5 기본값인 서버당 5개가 적용됐습니다. 연결 5개가 4초씩 잡히면 초당 1 ~ 2건만 지나갈 수 있습니다. 나머지 요청은 풀에서 연결을 빌리려고 줄을 서는데, 빌리기 대기도 기본값 3분이라 `LIKE`로 넘어가지 못하고 계속 기다렸습니다.

```mermaid
sequenceDiagram
    participant T as Tomcat 스레드 (요청 N개)
    participant P as 연결 풀 (5개)
    participant OS as OpenSearch (응답 없음)
    T->>P: 연결 빌리기
    P-->>T: 5개만 받음
    T->>OS: 검색 (2초 대기 × 2번)
    Note over T,P: 나머지 요청은 빌리기 대기 (최대 3분)
    OS--xT: 읽기 시간 초과
    T->>T: LIKE 대체 (약 4초 뒤)
    Note over T: 줄 선 요청이 다음 5개를 받음 → 대부분 60초 시간 초과
```

### 2-3. 검색만이 아니라 서비스 전체가 위험했던 이유

product는 Spring MVC(서블릿)라 요청마다 Tomcat 스레드 하나가 응답이 끝날 때까지 묶입니다. 줄 선 검색 요청이 모두 스레드를 쥐고 있으므로, 측정 30초 뒤 200개 중 152개가 바빴습니다. 이대로 두면 상품 상세 · 등록 같은 다른 API도 스레드를 얻지 못해 멈춥니다. 그래서 완료 기준에 「검색이 멈춰도 product의 다른 API는 영향받지 않는다」를 넣었습니다.

---

## 3. 설계 및 기술적 판단

### 3-1. 연결 풀을 20으로 정한 이유

기존 5개는 의도한 값이 아니라, 연결 관리자를 직접 만들면서 HttpClient5 기본값이 적용된 것이었습니다. 연결 풀 크기는 OpenSearch가 응답 없이 멈췄을 때 기다리며 묶이는 요청 스레드의 상한이기도 합니다(코드 주석). 20으로 올렸고, PR에서는 「운영 부하에서는 여유 있다」고 봤습니다. 그 결과 장애 중에도 Tomcat 스레드 200개 중 OpenSearch에 묶이는 것은 20개 안쪽으로 제한됩니다. 값은 설정 한 곳(`custom.search.opensearch.max-connections`)에서 바꿀 수 있습니다.

### 3-2. 빌리기 대기를 0.2초로 정한 이유

풀이 모두 쓰이는 중이라는 것은 OpenSearch가 이미 밀리고 있다는 뜻이라, 오래 기다리지 않고 바로 `LIKE`로 넘기도록 했습니다. 이슈 To-do에 적은 「수백 ms」 범위에서 0.2초로 정했고, 이 값을 고른 측정 근거는 따로 남기지 않았습니다.

### 3-3. 빌리기 대기만으로는 부족했던 이유

처음에는 빌리기 대기를 0.2초로 줄이면 해결될 것으로 봤습니다. 그런데 통합 테스트에서 줄 선 요청이 0.2초가 아니라 읽기 시간 초과(2초) **뒤에 한꺼번에** 실패하는 것을 확인했습니다.

HttpClient5 비동기 풀은 빌리기 대기 시간이 지났는지를 **연결이 반납될 때만** 확인합니다. 응답 없는 OpenSearch에서는 앞 요청이 읽기 시간 초과(2초)로 연결을 반납할 때까지 아무도 확인하지 않으므로, 대기 시간 설정이 사실상 2초가 됩니다. 이 동작 때문에 HTTP 클라이언트 밖에서 대기를 직접 제한해야 했습니다.

### 3-4. 세마포어로 동시 검색 상한을 둔 이유

`OpenSearchProductSearch`에 연결 풀과 같은 크기(20)의 세마포어를 두고, 자리를 0.2초 안에 얻지 못하면 OpenSearch를 부르지 않고 바로 `LIKE`로 넘깁니다. 세마포어의 `tryAcquire(시간)`은 HTTP 클라이언트와 달리 정한 시간이 지나면 바로 돌아오므로, 3-3의 문제를 피할 수 있습니다.

이 상한은 「OpenSearch 때문에 묶이는 Tomcat 스레드 수의 상한」이 됩니다. 한 의존성의 장애가 스레드 전체를 잡아먹지 않도록 칸막이를 두는 방식(벌크헤드)입니다.

| 안 | 장애 때 동작 | 고르지 않은 이유 |
|---|---|---|
| 빌리기 대기만 0.2초 | 2초 뒤 한꺼번에 실패 (3-3) | 목표인 0.2초를 지키지 못함 |
| 읽기 시간 초과를 더 짧게 | 대체가 빨라짐 | 색인 직후처럼 일시적으로 느려질 때 오탐이 늘어남 (3-8) |
| **세마포어 상한 (선택)** | 자리가 없으면 0.2초 뒤 대체 | — |

### 3-5. 재시도를 연결 실패만 남긴 이유

연결 실패(거부 · 연결 시간 초과)는 요청이 OpenSearch에 닿지 않았으므로 다시 보내도 안전합니다. 반면 읽기 시간 초과는 OpenSearch가 응답하지 않고 있다는 뜻이라, 다시 보내면 같은 시간을 한 번 더 기다리기만 합니다. 그래서 읽기 시간 초과 · 연결 끊김은 바로 대체하도록 바꿨고, 응답 없을 때 대체까지 걸리는 시간이 약 4초에서 약 2초로 줄었습니다.

`ConnectTimeoutException`은 `SocketTimeoutException`의 하위 클래스라, 읽기 시간 초과보다 먼저 잡아야 연결 실패로 분류됩니다. 테스트에 이 경우를 따로 넣었습니다.

### 3-6. 감싼 `TimeoutException`만 대체하고 나머지는 던진 이유

풀 대기 시간을 넘기면 HttpClient5는 `TimeoutException`을 주고, OpenSearch 클라이언트가 이를 `RuntimeException`으로 감싸서 던집니다. 기존 코드는 `IOException`만 잡았으므로, 이 경우 대체되지 않고 500이 났을 것입니다.

그렇다고 `RuntimeException`을 모두 대체로 넘기면 코드 버그(예: 잘못된 쿼리 생성)까지 `LIKE` 결과로 숨겨집니다. 그래서 원인 사슬에 `TimeoutException`이 있을 때만 대체하고, 그 밖의 `RuntimeException`은 그대로 던지도록 했습니다.

### 3-7. 서킷 브레이커를 넣지 않은 이유

이슈 To-do에 「연속 실패 시 일정 시간 OpenSearch를 건너뛰는 간단한 차단」을 검토 항목으로 넣었습니다. 검토 결과 넣지 않았습니다.

| 근거 | 내용 |
|---|---|
| 완료 기준 충족 | 동시 검색 상한만으로 시간 초과 실패가 0%가 됐고, 다른 API도 영향을 받지 않았습니다 (6-3) |
| 팀 결정 | [ADR 0011](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0011-no-circuit-breaker.md)에서 서킷 브레이커와 Resilience4j를 쓰지 않기로 했습니다. 동시 실행 상한은 서킷 브레이커가 아니므로 ADR을 바꾸지 않았습니다 |
| 남는 비용 | 서킷이 없으므로 장애 동안 요청마다 최대 약 2초를 기다립니다(상한 안의 20개). 이 비용은 받아들였습니다 |

### 3-8. 읽기 시간 초과 2초를 유지한 이유

읽기 시간 초과를 줄이면 대체가 빨라지지만, 색인 직후처럼 OpenSearch가 잠깐 느려질 때도 `LIKE`로 넘어가 검색 품질이 떨어집니다(PR의 오탐 방지 판단). 참고로 #571에서도 7만 개를 막 색인한 직후 320 rps p95가 3.1초까지 오른 측정이 있었습니다. 오탐을 줄이려고 2초는 그대로 두었습니다.

---

## 4. 주요 구현 내용

코드 링크는 머지 커밋 `c3f54c1b` 기준입니다.

| 내용 | 코드 |
|---|---|
| 연결 풀 · 읽기 시간 초과 · 빌리기 대기 | [`OpenSearchConfig.java#L53-L69`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/c3f54c1bfe7423eea45ec3f22cdacc80a594d251/services/product/src/main/java/com/justcommit/backend/product/search/infrastructure/OpenSearchConfig.java#L53-L69) |
| 설정값 | [`application.yml#L42-L48`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/c3f54c1bfe7423eea45ec3f22cdacc80a594d251/services/product/src/main/resources/application.yml#L42-L48) |
| 실패 처리 규칙 (클래스 설명) | [`OpenSearchProductSearch.java#L45-L57`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/c3f54c1bfe7423eea45ec3f22cdacc80a594d251/services/product/src/main/java/com/justcommit/backend/product/search/infrastructure/OpenSearchProductSearch.java#L45-L57) |
| 세마포어 상한 · 자리 대기 | [`OpenSearchProductSearch.java#L112-L130`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/c3f54c1bfe7423eea45ec3f22cdacc80a594d251/services/product/src/main/java/com/justcommit/backend/product/search/infrastructure/OpenSearchProductSearch.java#L112-L130) |
| 예외별 재시도 · 대체 | [`OpenSearchProductSearch.java#L132-L157`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/c3f54c1bfe7423eea45ec3f22cdacc80a594d251/services/product/src/main/java/com/justcommit/backend/product/search/infrastructure/OpenSearchProductSearch.java#L132-L157) |
| 원인 사슬 확인 | [`OpenSearchProductSearch.java#L260-L267`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/c3f54c1bfe7423eea45ec3f22cdacc80a594d251/services/product/src/main/java/com/justcommit/backend/product/search/infrastructure/OpenSearchProductSearch.java#L260-L267) |

### 4-1. 연결 설정

```java
PoolingAsyncClientConnectionManagerBuilder.create()
        // 연결 관리자를 직접 만들면 HttpClient 기본값(서버당 5개)이 되므로 직접 정한다
        .setMaxConnPerRoute(maxConnections)
        .setMaxConnTotal(maxConnections)
        // …
.setRequestConfigCallback(request -> request
        .setResponseTimeout(Timeout.of(readTimeout))
        // 풀의 연결이 모두 쓰이는 중이면 이 시간만 기다리고 포기 (기본 3분이라 줄을 서던 문제)
        .setConnectionRequestTimeout(Timeout.of(connectionRequestTimeout)))
```

### 4-2. 동시 검색 상한

```java
private SearchResponse<ProductDocument> execute(SearchRequest request) {
    acquire();                         // 0.2초 안에 자리가 없으면 ProductSearchUnavailableException → LIKE
    try {
        return executeWithRetry(request);
    } finally {
        inFlight.release();
    }
}

private void acquire() {
    try {
        if (!inFlight.tryAcquire(permitWait.toMillis(), TimeUnit.MILLISECONDS)) {
            throw new ProductSearchUnavailableException("OpenSearch 동시 검색 상한 초과", null);
        }
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        throw new ProductSearchUnavailableException("OpenSearch 검색 대기 중 중단", e);
    }
}
```

### 4-3. 예외별 처리

```java
} catch (ConnectException | ConnectTimeoutException e) {
    // 연결 실패: 요청이 닿지 않았으므로 다시 보내도 안전 → 1번 더
} catch (IOException e) {
    // 읽기 시간 초과 · 연결 끊김: 다시 보내면 또 기다리기만 함 → 바로 대체
} catch (OpenSearchException e) {
    // OpenSearch가 오류로 답함 → 바로 대체
} catch (RuntimeException e) {
    // 풀 대기 초과는 TimeoutException을 RuntimeException으로 감싸서 줌 → 대체
    if (hasCause(e, TimeoutException.class)) { … }
    throw e;   // 그 밖은 버그일 수 있어 숨기지 않음
}
```

---

## 5. 예외 처리 및 엣지 케이스

| 상황 | 처리 |
|---|---|
| 정상 상태에서 순간적으로 동시 검색이 20개를 넘음 | 넘은 요청은 0.2초 뒤 `LIKE`(최신순) 결과를 받습니다. 로컬 측정에서 기계가 바쁜 상태의 160 rps에 일부 있었습니다 |
| 대기 중 스레드 인터럽트 | 인터럽트 상태를 되살리고 대체로 넘깁니다 |
| 색인(쓰기) 중 장애 | 색인도 같은 연결 풀을 써서 0.2 ~ 2초 안에 실패하고, 기존대로 소비 재시도 뒤 DLT로 갑니다. 상품 저장은 Outbox까지라 영향이 없습니다 |
| OpenSearch가 오류로 응답 (인덱스 없음 등) | 재시도 없이 바로 대체합니다 |
| 대체 결과 | 관련도 · 오타 허용 · 한국어 분석이 없는 `LIKE`(제목 · 품종명, 최신순) 결과입니다 |

---

## 6. 테스트 및 검증

### 6-1. 단위 테스트 (`OpenSearchProductSearchTest`, 새로 추가)

| 시나리오 | 확인 내용 | 결과 |
|---|---|---|
| 연결 거부 | 1번 더 보낸 뒤 대체 (2번 시도) | 통과 |
| 연결 시간 초과 | `SocketTimeoutException`의 하위지만 연결 실패로 보고 2번 시도 | 통과 |
| 읽기 시간 초과 | 다시 보내지 않고 바로 대체 (1번 시도) | 통과 |
| 풀 대기 초과 (감싼 `TimeoutException`) | 바로 대체 (1번 시도) | 통과 |
| 그 밖의 `RuntimeException` | 대체하지 않고 그대로 던짐 | 통과 |
| 동시 검색 상한이 참 | OpenSearch를 부르지 않고 0.2초 뒤 대체 | 통과 |

### 6-2. 통합 테스트 (`ProductSearchIntegrationTest`, Testcontainers OpenSearch)

| 시나리오 | 확인 내용 | 결과 |
|---|---|---|
| 응답 없이 멈춘 OpenSearch (수정) | 같은 API가 `LIKE` 결과로 응답, 허용 시간을 10초에서 3.5초로 좁혀 재시도가 없음을 확인 | 통과 |
| 풀 2개에 동시 8건 (추가) | 모두 `LIKE`로 응답하고 6건 이상이 1.5초 안에 끝남 | 통과 |

구현 커밋 당시 `./gradlew :services:product:test` 460개가 통과했습니다. PR의 마지막 병합 커밋 `a5c84f3b`에서 CI는 product 474개 통과 · 1개 건너뜀 · 실패 0이었습니다.

### 6-3. 재측정 (#571과 같은 로컬 환경, 상품 1만, `docker pause`)

| | 수정 전 10 rps | 수정 후 10 rps | 수정 후 40 rps |
|---|---|---|---|
| 처리량 | 1.9 rps | 9.6 rps | 39 rps |
| 오류율 | 76% (60초 시간 초과) | **0%** | 0% |
| p50 / p95 | 60초 / 60초 | 2.08초 / 2.23초 | 0.22초 / 2.21초 |
| 30초 뒤 Tomcat 바쁜 스레드 | 152 / 200 | 23 | 30 |
| 그동안 목록 · 상세 | 스레드 고갈 직전 | 20ms · 54ms | 15ms · 6ms |

해석: 10 rps에서 p50이 약 2초인 것은 요청 대부분이 상한 안에서 읽기 시간 초과(2초)를 기다렸다가 대체됐기 때문입니다. 40 rps에서는 상한을 넘는 요청이 많아 0.2초 뒤 바로 대체되므로 p50이 0.22초로 내려갑니다. 두 경우 모두 바쁜 스레드가 30개 안쪽에 머물러, 목록 · 상세 API는 평소 속도를 유지했습니다.

### 6-4. 검증 범위 및 한계

| 항목 | 상태 |
|---|---|
| 로컬 재측정 (한 기계에서 k6 · 앱 · DB · OpenSearch) | 통과, 절대값은 운영과 다릅니다 |
| 운영 환경에서 같은 장애 재현 | 미실행 |
| Gateway를 거친 요청 | 미실행 (product에 바로 보냄) |
| 정상 상태 고부하에서 상한 20의 적절성 | 확인 필요 (로컬 160 rps에서 일부 대체 관찰) |

---

## 7. 한계 및 개선 방향

| 한계 | 개선 방향 |
|---|---|
| 장애 동안에도 상한 안의 요청 20개는 매번 최대 약 2초를 기다립니다 | 서킷 브레이커가 아닌 범위에서, 연속 실패 시 짧은 시간 대체로 바로 보내는 방법을 팀과 다시 검토할 수 있습니다 (ADR 0011과의 관계 정리 필요) |
| 상한 20은 로컬 측정으로만 정했습니다 | 운영 단계별 지표(#634)의 `opensearch` − `opensearch_took` 차이로 대기를 보고 조정할 수 있습니다 |
| 대체 결과는 검색 품질이 낮습니다 | 장애 중 품질 저하를 받아들였습니다 |
| HttpClient5 비동기 풀의 대기 확인 동작은 라이브러리 내부 동작입니다 | 클라이언트 버전을 올릴 때 6-2 통합 테스트로 다시 확인할 수 있습니다 |

---

## 8. 핵심 기술적 판단 정리

| 질문 | 판단 | 근거 |
|---|---|---|
| 대체 경로가 있었는데 왜 장애가 번졌나요? | 대체까지 가기 전에 연결 풀(5개)과 무제한 대기(3분)에서 줄을 섰기 때문입니다 | 2-2 |
| 빌리기 대기만 줄이면 되지 않았나요? | HttpClient5 비동기 풀은 대기 초과를 연결 반납 때만 확인해서, 응답이 없으면 2초 뒤에야 실패합니다 | 3-3, 통합 테스트 |
| 왜 세마포어인가요? | 정한 시간이 지나면 바로 돌아오고, 묶이는 스레드 수의 상한이 되기 때문입니다 | 3-4 |
| 읽기 시간 초과는 왜 재시도하지 않나요? | 응답하지 않는 서버에 다시 보내면 같은 시간을 또 기다리기만 합니다 | 3-5 |
| 서킷 브레이커는요? | 상한만으로 완료 기준을 채웠고, 팀이 ADR 0011에서 쓰지 않기로 했습니다 | 3-7 |
| 읽기 시간 초과를 더 줄이지 않은 이유는요? | 색인 직후 같은 일시적 지연에서 오탐이 늘어납니다 | 3-8 |
| 효과는요? | 오류율 76% → 0%, 바쁜 스레드 152 → 23 | 6-3 |

---

## 9. 후속 작업에 따른 변경 사항

| 후속 작업 | 바뀐 것 |
|---|---|
| [#649](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/649) (#634 단계별 지표) | 키워드 검색에 단계별 Timer(`total` · `opensearch` · `opensearch_took` · `db` · `fallback`)를 붙였습니다. 이 문서의 상한 · 재시도 규칙은 그대로이고, 대체로 응답한 요청은 `total` 성공 · `opensearch` 실패로 남습니다 |

현재(develop `0b25d9e4`) 동작과 구조는 [[product-상품-검색-OpenSearch-설계-및-구현]]에, 짧은 요약은 [[product-트러블슈팅-OpenSearch-무응답-시-검색-요청-멈춤]]에 있습니다.

---

## 10. 참고 자료

- [PR #587 본문 (재측정 표 원본)](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/587) · [이슈 #574 (To-do와 근거)](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/574)
- [`perf/README.md` 「장애 시 LIKE 대체 경로」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/c3f54c1bfe7423eea45ec3f22cdacc80a594d251/perf/README.md)
- [장애 대응 값 (resilience) product → OpenSearch 행](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/conventions/resilience.md)
- [ADR 0011 서킷 브레이커와 Resilience4j를 쓰지 않음](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0011-no-circuit-breaker.md)
- [[product-상품-검색-LIKE에서-OpenSearch로-전환]]
