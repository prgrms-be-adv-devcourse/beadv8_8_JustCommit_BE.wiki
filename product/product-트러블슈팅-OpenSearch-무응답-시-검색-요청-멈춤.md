> **담당 범위:** 원인 분석 · 수정 · 검증
>
> **대상 서비스·모듈:** `services/product` 상품 키워드 검색 (`OpenSearchProductSearch`, `OpenSearchConfig`)
>
> **관련 Issue·PR:** #574 · [#587](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/587) · 발견한 측정 [#571](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/571)
>
> **정리 기준:** 수정 [`c3f54c1b`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/c3f54c1b) (#587 머지), 현재 동작 [`0b25d9e4`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/0b25d9e4246a0eab7e27c0d3f20802858729b579)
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

로컬 측정 환경(#571: 상품 1만, OpenSearch 2.19.2 측정 전용 컨테이너, k6)에서 `docker pause`로 OpenSearch를 일시정지했습니다. 연결은 되지만 응답이 없는 상태입니다.

이때 10 rps에서 처리량이 1.9 rps로 떨어지고, 요청의 **76%가 60초 시간 초과**로 실패했습니다. 30초 뒤에는 Tomcat 스레드 200개 중 152개가 바빴습니다. 반면 OpenSearch를 끈 경우(연결 거부)에는 20 ~ 160 rps 모두 오류 0으로 `LIKE` 대체가 잘 됐습니다.

키워드 검색이 멈추는 것에 그치지 않고, 스레드가 바닥나면 product의 다른 API(목록 · 상세 · 등록)까지 멈출 위험이 있었습니다.

## 2. 원인 조사

| 가설 · 확인 | 근거 |
|---|---|
| 연결 풀이 기본값(서버당 5개)으로 떨어져 있었습니다 | 연결 관리자를 직접 만들면서 HttpClient5 기본값이 적용됩니다 (#587) |
| 풀에서 연결을 빌리는 대기 시간에 사실상 제한이 없었습니다 (기본 3분) | 요청 하나가 연결을 4초(읽기 2초 × 2번 시도)씩 잡으면 초당 1 ~ 2건만 지나가고 나머지는 줄을 섭니다 (#571 해석) |
| 빌리기 대기를 0.2초로 줄여도 부족했습니다 | HttpClient5 비동기 풀은 대기 초과를 **연결이 반납될 때만** 확인합니다. 그래서 응답 없는 서버에서는 0.2초가 아니라 읽기 시간 초과(2초) 뒤 한꺼번에 실패했습니다 (통합 테스트로 확인, #587) |
| 풀 대기 초과가 500이 될 수 있었습니다 | OpenSearch 클라이언트가 `TimeoutException`을 `RuntimeException`으로 감싸서 줍니다. 기존 코드는 `IOException`만 잡습니다 (#587) |
| 읽기 시간 초과도 재시도했습니다 | 응답 없는 서버에 다시 보내면 또 2초를 기다립니다 |

## 3. 해결 및 재발 방지

| 조치 | 선택 이유 | 코드 |
|---|---|---|
| 연결 풀 5 → 20 (`max-connections`), 빌리기 대기 → 0.2초 (`connection-request-timeout`) | 정상 부하에서는 줄을 서지 않고, 줄을 서도 오래 기다리지 않게 합니다 | [`application.yml#L42-L48`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/resources/application.yml#L42-L48) |
| 세마포어로 동시 검색 20개 상한, 자리가 없으면 0.2초 뒤 `LIKE` | 빌리기 대기만으로는 위 HttpClient5 동작 때문에 막지 못합니다. 이 상한이 OpenSearch에 묶이는 Tomcat 스레드 수의 상한이 됩니다 | [`OpenSearchProductSearch.java#L112-L130`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/search/infrastructure/OpenSearchProductSearch.java#L112-L130) |
| 재시도는 연결 실패만, 읽기 시간 초과 · 연결 끊김은 바로 대체 | 연결 실패는 요청이 닿지 않아 다시 보내도 안전합니다. 대체까지 걸리는 시간이 4초 → 2초로 줄었습니다 | [`OpenSearchProductSearch.java#L132-L157`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/services/product/src/main/java/com/justcommit/backend/product/search/infrastructure/OpenSearchProductSearch.java#L132-L157) |
| 감싼 예외의 원인이 `TimeoutException`이면 대체하고, 그 밖의 `RuntimeException`은 그대로 던지기 | 대체는 하되 버그는 숨기지 않습니다 | 위와 같습니다 |
| 서킷 브레이커는 넣지 않기 | 위 수정으로 완료 기준(시간 초과 실패 감소 · 다른 API 영향 없음)을 채웁니다. 동시 실행 상한(벌크헤드)은 서킷 브레이커가 아니라 [ADR 0011](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0011-no-circuit-breaker.md) 그대로 | — |
| 응답 시간 초과 2초는 유지 | 색인 직후처럼 일시적으로 느려질 때 오탐하지 않게 합니다 | — |

```java
private SearchResponse<ProductDocument> execute(SearchRequest request) {
    acquire();                    // 세마포어 20개, 0.2초 안에 자리가 없으면 ProductSearchUnavailableException → LIKE
    try {
        return executeWithRetry(request);   // 연결 실패만 1번 더
    } finally {
        inFlight.release();
    }
}
```

## 4. 검증과 남은 영향

같은 로컬 환경 · 같은 방법(`docker pause`)으로 다시 쟀습니다 (#587).

| | 수정 전 10 rps | 수정 후 10 rps | 수정 후 40 rps |
|---|---|---|---|
| 처리량 | 1.9 rps | 9.6 rps | 39 rps |
| 오류율 | 76% (60초 시간 초과) | **0%** | 0% |
| p50 / p95 | 60초 / 60초 | 2.08초 / 2.23초 | 0.22초 / 2.21초 |
| 30초 뒤 Tomcat 바쁜 스레드 | 152 / 200 | 23 | 30 |
| 그동안 목록 · 상세 | 스레드 고갈 직전 | 20ms · 54ms | 15ms · 6ms |

| 자동 테스트 | 결과 |
|---|---|
| `OpenSearchProductSearchTest`: 연결 거부 · 연결 시간 초과 2번, 읽기 시간 초과 · 풀 대기 초과 1번 시도, 상한이 차면 OpenSearch를 부르지 않고 0.2초 뒤 대체, 다른 `RuntimeException`은 그대로 | 통과 (6개, 기준 커밋 로컬 2026-11-27) |
| `ProductSearchIntegrationTest`: 응답 없이 멈춰도 같은 API가 `LIKE` 결과로 응답(재시도 없음), 동시에 몰리면 빌리기 대기(0.2초) 뒤 바로 `LIKE` | 통과 (10개, 같음) |
| #587 CI | 통과 |

| 남은 영향 · 미검증 | 내용 |
|---|---|
| 정상 상태 순간 부하 | 동시 검색 20개를 넘는 순간 요청은 `LIKE`(최신순) 결과가 나갑니다. 로컬 측정(기계가 바쁜 상태) 160 rps에서 일부 있었습니다 |
| 색인 쓰기 | 같은 연결 풀을 써서 장애 중에는 색인도 0.2 ~ 2초 안에 실패하고, 기존대로 소비 재시도 뒤 DLT로 갑니다 |
| 운영 환경 | 운영에서 같은 장애를 재현하지는 않습니다 (미실행) |

## 5. 참고 자료

- [[product-OpenSearch-무응답-장애-대응-구현-기록]] — 이 문제를 PR #587 시점 기준으로 원인 분석 · 판단 · 검증까지 깊게 정리한 기록
- [#587 PR 본문](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/587) — 재측정 표 원본
- [`perf/README.md` 「장애 시 LIKE 대체 경로」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/perf/README.md)
- [장애 대응 값 (resilience) product → OpenSearch 행](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/conventions/resilience.md)
- [[product-상품-검색-OpenSearch-설계-및-구현]] · [[product-상품-검색-LIKE에서-OpenSearch로-전환]]
