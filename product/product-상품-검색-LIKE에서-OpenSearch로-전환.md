> **담당 범위:** 설계 · 구현 · 성능 측정
>
> **대상 서비스·모듈:** `services/product` 상품 키워드 검색 (`GET /api/v1/products?keyword=`)
>
> **관련 Issue·PR:** [#571](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/571)(측정) · [#547](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/547)(전환) · [#587](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/587)(측정 중 발견한 장애 수정) · [#649](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/649)(#634 단계별 지표)
>
> **정리 기준:** [`0b25d9e4`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/0b25d9e4246a0eab7e27c0d3f20802858729b579) (develop, 2026-11-27). 측정은 develop `82816b1f` + 실험 커밋(아래)
>
> **정리 기준일:** 2026.11.27

## 목차

1. [도입 배경과 범위](#1-도입-배경과-범위)
2. [설계와 서비스 경계](#2-설계와-서비스-경계)
3. [처리 흐름과 전환 절차](#3-처리-흐름과-전환-절차)
4. [검증 및 남은 작업](#4-검증-및-남은-작업)
5. [참고 자료](#5-참고-자료)

---

## 1. 도입 배경과 범위

세미 프로젝트(모놀리스)의 키워드 검색은 DB `LIKE '%검색어%'`(제목 · 품종명)였습니다. 앞쪽 `%` 때문에 인덱스를 타지 못하고 매번 상품 표 전체를 훑으므로, 상품 수에 비례해 느려집니다. 띄어쓰기 · 오타 · 한글/영문 이름 차이도 찾지 못합니다.

바꾸는 대상은 키워드가 있는 상품 목록 검색뿐입니다. 키워드 없는 목록과 판매자 상점은 DB 조회를 그대로 씁니다.

세미 기준선(#351)의 둘러보기 결과는 목록 · 상세 · 검색 · 품종을 합친 숫자라 검색만의 p95가 없었습니다. 그래서 같은 기계에서 검색 방식만 바꿔 다시 쟀습니다.

설계 · 구현 상세 → [[product-상품-검색-OpenSearch-설계-및-구현]]

## 2. 설계와 서비스 경계

| 항목 | 내용 |
|---|---|
| 데이터 소유권 | 원본은 product의 PostgreSQL입니다. OpenSearch는 언제든 다시 만들 수 있는 복사본입니다 |
| 의존성 | product → OpenSearch (검색 · 색인). 다른 서비스는 OpenSearch를 직접 보지 않습니다 |
| 색인 경로 | 상품 변경 → Outbox → `product.events.v1` → product 자기 리스너 → OpenSearch |
| 장애 경계 | OpenSearch가 죽어도 상품 저장은 성공하고, 검색은 DB `LIKE`로 대체합니다 |
| 비용 | 데이터 서버에 OpenSearch 컨테이너(힙 512MB · 메모리 1200MB). 별도 서버는 없습니다 |
| 검토한 대안 | Elasticsearch는 라이선스 · 메모리 때문에, 저장할 때 직접 색인은 장애가 저장 실패로 번져서 버렸습니다 → [ADR 0005](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/decisions/0005-opensearch-pgvector-external-embedding.md) |

## 3. 처리 흐름과 전환 절차

```mermaid
flowchart LR
    A["#541 색인<br/>(검색은 아직 LIKE)"] --> B["관리자 전체 색인<br/>POST admin/products/searchIndex"]
    B --> C["#547 검색 전환<br/>(장애 시 LIKE 대체)"]
    C --> D["#557 오타 · 설명 검색<br/>무중단 재색인 API"]
    D --> E["매핑을 바꾼 배포 뒤<br/>POST …/searchIndex/rebuilds"]
```

| 단계 | 호환성 · 롤백 |
|---|---|
| 색인 먼저 배포 (#541) | 검색은 아직 `LIKE`라 색인이 틀려도 사용자 영향은 없습니다 |
| 전체 색인으로 기존 상품 채우기 | 상품을 id 순서로 500개씩 bulk로 씁니다. 외부 버전이라 이벤트 색인과 겹쳐도 안전합니다 |
| 검색 전환 (#547) | 응답 형식은 DB 조회와 같습니다(ID만 받고 DB에서 재조회, #547). OpenSearch에 문제가 생기면 자동으로 `LIKE`로 대체합니다 |
| 매핑 변경 (#557) | 새 인덱스 `products_v{n+1}`을 채운 뒤 alias만 옮김. 실패하면 새 인덱스를 지우고 alias 그대로. 재색인 전에는 새 필드(`.word`)로 안 찾힐 뿐 검색은 됩니다 |

## 4. 검증 및 남은 작업

### 측정 환경 (2026-11-20, 로컬)

| 항목 | 값 |
|---|---|
| 기계 | Apple M5 10코어 · 24GB (k6 · 앱 · DB · OpenSearch가 한 기계) |
| product | develop `82816b1f` + 실험 커밋 `028c29c6`, JDK 25, `-Xmx538m` (운영 컨테이너 768MB × 70%) |
| LIKE 강제 | 실험 브랜치 `jiwon/product-571-search-perf-experiment`(develop에 머지하지 않음)의 `perf.search.force-like` |
| DB · OpenSearch | 측정 전용 DB, OpenSearch 2.19.2 (운영과 같은 이미지 · 힙 512MB · 메모리 1200MB) |
| 데이터 | 판매 중 상품 1만 → 3만 → 10만, 품종 216개에 고르게 (`perf/data/product-seed.sql`) |
| 부하 | `perf/k6/search-steps.sh`: 데우기 30초 뒤 20 · 40 · 80 · 160 · 320 · 640 rps, 단계마다 1분 |
| 판정 기준 | p95 2초 또는 오류 5% 초과면 무너진 것으로 봅니다 |

### 결과

| 상품 수 | 같은 부하 p95 (LIKE → OpenSearch) | 버틴 최대 단계 (LIKE / OpenSearch) | 상태 |
|---|---|---|---|
| 1만 | 80 rps: 11ms → 11ms · 320 rps: 555ms → 36ms | 320 / 320 rps | 통과 |
| 3만 | 80 rps: 44ms → 11ms · 160 rps: 2.5초 → 8ms | 80 / 320 rps | 통과 |
| 10만 | 20 rps: 278ms → 24ms · **40 rps: 4.1초 → 18ms** | 20 / 320 rps | 통과 |

- OpenSearch는 1만 → 10만에서 80 rps p95가 11 → 13ms로 거의 그대로입니다. 세미와 같은 1만 개에서는 차이가 작고, **전환 효과는 데이터가 늘수록 커집니다.**
- OpenSearch 10만 개 320 rps는 첫 측정 p95 3.1초, 다시 재서 365ms였습니다. 7만 개를 막 색인한 직후라 세그먼트 병합과 겹친 것으로 보고, 두 결과 모두 `perf/k6/results/`에 남겼습니다.

| 색인 측정 | 결과 |
|---|---|
| 전체 색인 | 1만 1.9초 · 3만 5.6초(새로 2만) · 10만 8.7초(새로 7만) · 10만 변경 없음 5.9초 |
| 무중단 재색인 (10만) | 26초 · 17초 |
| 80 rps 검색 중 무중단 재색인 | 오류 0 · `LIKE` 대체 0 · p95 39ms (평소 13ms) |

| 장애 시 대체 (상품 1만) | 결과 |
|---|---|
| OpenSearch 멈춤 (연결 거부) | 20 ~ 160 rps 모두 오류 0, p50이 `LIKE` 강제보다 약 5ms 느립니다 |
| OpenSearch 일시정지 (연결은 되고 응답 없음) | **실패**: 10 rps에서 처리 1.9 rps, 요청의 76%가 60초를 넘겼습니다. #587로 고쳐 오류 0%가 됐습니다 → [[product-트러블슈팅-OpenSearch-무응답-시-검색-요청-멈춤]] |

### 미검증 범위 · 한계

| 항목 | 내용 |
|---|---|
| 절대값 | 부하 도구와 대상이 한 기계라 운영과 다름. `LIKE`와 OpenSearch의 상대 비교로만 봅니다 |
| 같은 기능의 비교가 아닌 점 | `LIKE`는 제목 · 품종명만, OpenSearch는 별칭 · 학명 · 설명 · 오타 허용까지 찾습니다 → 「전환 전 경로 vs 지금 경로」 비교 |
| Gateway | 거치지 않고 product에 바로 보냅니다 |
| 낮은 단계의 p50 | 20 rps가 높은 단계보다 p50이 높게 나왔습니다(요청 간격이 길어 CPU · 연결이 쉬는 영향으로 봅니다). 같은 단계끼리만 비교합니다 |
| 운영 측정 | 미실행. 운영에서 검색 단계별 p50 · p95를 보는 지표(`product_search_stage_seconds`)와 스크립트는 #649로 머지, 측정 · 결과 표는 #634에서 진행 중 |

## 5. 참고 자료

- [`perf/README.md` 「상품 검색 LIKE → OpenSearch 전후 (#571)」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/perf/README.md) — 다시 재는 명령, 결과 원본 위치
- [`perf/k6/search-steps.sh`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/perf/k6/search-steps.sh) · [`perf/data/product-seed.sql`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/0b25d9e4246a0eab7e27c0d3f20802858729b579/perf/data/product-seed.sql)
- [관측 (observability)](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/infra/observability.md) — 단계별 지표
