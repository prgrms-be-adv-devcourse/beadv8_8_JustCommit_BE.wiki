> **담당 범위:** 원인 조사 · 수정 · 운영 반영
>
> **대상:** 데이터 서버 `replant-tempo` (`deploy/observability/tempo.yml`, `docker-compose.observability.yml`)
>
> **관련 Issue·PR:** [#679](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/679) · [#680](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/680)(컴팩션 상한 · 메모리 한도) · 발견: [#678](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/678)(AI 요약 첫 실행) · [#676](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/676)(Gateway 재측정)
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

2026-11-27 Claude Code로 운영 Grafana의 첫 AI 요약(`/grafana-summary 전체 최근 1시간`)을 만들었을 때, 요약이 「앱 서버 Alloy가 Tempo에 연결하지 못한다」는 점을 짚었습니다. 확인해 보니 데이터 서버의 `replant-tempo`가 메모리 한도 256MiB에서 `OOMKilled`(종료 코드 137)로 재시작을 반복하고 있었습니다([PR #678](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/678)). 같은 날 Gateway 재측정 때도 Tempo가 계속 재시작 중이었다는 기록이 있습니다([PR #676](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/676)).

| 항목 | 내용 |
| --- | --- |
| 환경 | 데이터 서버 t3.medium, Tempo 2.8.1 단일 프로세스 · 디스크 저장 · 보관 3일, 메모리 한도 256MiB |
| 관찰 | 재시작 9,400회 이상, 로그에 `failed to replay block ... error reading wal meta json` 경고 |
| 영향 | Tempo가 받지 못하는 동안 앱 서버 Alloy가 추적을 버렸습니다(`sending queue is full`). 그동안의 분산 추적은 남지 않았습니다. |
| 시작 시점 | 언제부터 재시작했는지는 기록이 없습니다. |

## 2. 원인 조사

처음에는 로그의 WAL 경고 때문에 WAL 손상을 의심했고, 메모리 한도를 올리고 Go GC 상한(`GOMEMLIMIT`)을 두면 된다고 보았습니다([#679](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/issues/679) 본문). 조사하면서 원인이 다르다는 것을 확인했습니다([PR #680](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/680)).

| 가설 | 판단 | 근거 |
| --- | --- | --- |
| WAL 손상 | 아님 | `wal meta json` 경고는 죽을 때 쓰다 만 WAL 블록을 Tempo가 다음 시작 때 스스로 지우는 흔적입니다. |
| 추적 수집 폭주 | 아님 | 추적을 받는 포트 없이 띄워도 같은 OOM이 났습니다. |
| 컴팩션 메모리 초과 | 맞음 | info 로그로 띄워 보니 시작 직후 컴팩터가 11/22 부하 측정 때 쌓인 블록을 합치다 한도에 닿았습니다. |
| 한도만 올리면 해결 | 아님 | 256m → 384m로 올려도 같은 컴팩션에서 OOM이 났습니다. |

Tempo의 컴팩션 기본 상한은 합친 블록 100GiB · 추적 600만 개입니다. 이 상한이면 부하 측정 때 쌓인 블록을 한 번에 합치려다 메모리 한도를 넘어 죽고, 재시작할 때마다 같은 컴팩션을 처음부터 다시 시작해 멈추지 않았습니다([tempo.yml#L23-L29](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/deploy/observability/tempo.yml#L23-L29)).

## 3. 해결 및 재발 방지

한도를 올리는 것만으로는 부족해, 한 번에 합치는 양을 줄이는 쪽으로 바꿨습니다. 컴팩션 결과 블록을 50MiB · 추적 30만 개로 제한하고, 메모리 한도는 384MiB로 올리면서 Go GC가 한도 전에 메모리를 돌려받도록 `GOMEMLIMIT=300MiB`를 두었습니다.

```yaml
# deploy/observability/tempo.yml L23-29
compactor:
  compaction:
    block_retention: 72h # 3일
    # 합친 블록 크기 · 추적 수 상한. 기본값(100GiB · 600만)이면 부하 측정 때 쌓인 블록을 한 번에 합치다
    # 메모리 한도를 넘어 OOMKilled → 재시작마다 같은 컴팩션을 다시 시작해 멈추지 않았다 (#679)
    max_block_bytes: 52428800 # 50MiB
    max_compaction_objects: 300000
```

```yaml
# docker-compose.observability.yml (tempo 서비스 일부)
    environment:
      GOMEMLIMIT: 300MiB # 한도에 닿기 전에 Go GC가 메모리를 돌려받게 한다 (#679)
    mem_limit: 384m # 256m이면 부하 측정 블록 컴팩션 중 OOMKilled 반복 (#679)
```

| 변경 | 값 | 효과 |
| --- | --- | --- |
| `max_block_bytes` | 100GiB(기본) → 50MiB | 한 번에 합치는 블록 크기를 줄입니다. |
| `max_compaction_objects` | 600만(기본) → 30만 | 한 번에 합치는 추적 수를 줄입니다. |
| `mem_limit` | 256m → 384m | 컴팩션 최대 사용량(약 330MiB)을 담습니다. |
| `GOMEMLIMIT` | 없음 → 300MiB | 한도에 닿기 전에 Go GC가 메모리를 회수합니다. |

운영에는 아래 순서로 반영했습니다(11/27, 데이터 서버).

1. 새 설정으로 임시 컨테이너를 띄워 밀린 컴팩션을 끝냈습니다. 이때 메모리는 최대 약 330MiB였고 OOM은 없었습니다.
2. 원래 `replant-tempo`는 `docker update --memory 384m`로 한도만 올려 재시작했습니다.
3. 서버 체크아웃을 develop으로 갱신한 뒤 `docker compose ... up -d tempo`로 compose 값(`GOMEMLIMIT` · 컴팩션 상한)을 적용했습니다. 이 단계는 이슈에 기록되지 않아, 11/27 문서 작성 중 운영 서버를 조회해 확인했습니다(4절).

데이터 서버는 컨테이너 한도 합계가 이미 물리 메모리를 넘어 스왑을 씁니다. Tempo에 더한 128MiB는 여유 메모리 약 1.2GB 안에 들어갑니다([PR #680](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/pull/680) 「To Reviewers」). 바뀐 한도는 [deploy.md 「메모리」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/deploy.md#L19)에도 적었습니다.

## 4. 검증과 남은 영향

| 시나리오 | 환경·확인 방법 | 결과 | 근거 |
| --- | --- | --- | --- |
| 밀린 컴팩션 처리 | 운영 데이터 서버, 새 설정의 임시 컨테이너 | 통과 (최대 약 330MiB, OOM 없음) | PR #680 |
| 반영 뒤 재시작 (한도만 올린 직후) | 운영, `replant-tempo` 재시작 횟수 · 메모리 | 통과 (재시작 0, 메모리 약 60MiB) | PR #680 |
| 추적 수집 재개 | 운영, Tempo 검색 · 앱 서버 Alloy 로그 | 통과 (새 추적이 검색됨, Alloy `sending queue is full` 에러가 06:09 UTC 이후 멈춤) | PR #680 |
| compose 값(`GOMEMLIMIT` · 컴팩션 상한) 운영 적용 | 운영 데이터 서버, 2026-11-27 17:11 KST 읽기 전용 조회(`docker inspect replant-tempo` · 서버 `tempo.yml` · `docker stats`) | 통과 (`GOMEMLIMIT=300MiB`, 한도 384MiB, 서버 체크아웃 `ab822eb4`의 `tempo.yml`에 컴팩션 상한 50MiB · 30만, 06:31 UTC 시작 뒤 재시작 0 · OOMKilled 아님, 사용 226.7MiB) | 문서 작성 중 직접 조회 |
| Alloy → Tempo 전송 | 운영 앱 서버, 같은 시각 `replant-alloy` 로그 조회 | 통과 (Tempo 연결 실패 · `sending queue is full`은 06:09 UTC가 마지막, 그 뒤 0건) | 문서 작성 중 직접 조회 |

| 남은 영향 | 내용 |
| --- | --- |
| 사라진 추적 | 재시작이 반복되던 동안의 분산 추적은 복구할 수 없습니다. Gateway 재측정(11/27) 때도 추적이 저장되지 않았습니다. |
| 부하 측정 비교 | Gateway 재측정 때 Tempo가 재시작 중이었고, MSA 운영 측정(#629) 때는 Tempo가 데이터 서버 CPU 67~72%를 썼습니다. 그래서 두 측정의 데이터 서버 CPU는 그대로 비교하지 않습니다. |
| 재발 감지 | 데이터 서버 메모리 알림은 서버 전체 메모리 90% 기준이라 컨테이너 하나의 반복 재시작은 바로 잡지 못합니다. 이번에도 알림이 아니라 AI 요약으로 발견했습니다. 정리 기준 커밋에는 컨테이너 재시작 횟수를 보는 알림 규칙이 없습니다. |

## 5. 참고 자료

- 설정: [tempo.yml](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/deploy/observability/tempo.yml) · [deploy.md 「메모리」](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/infra/deploy.md#L15-L22)
- 설계: [ADR 0027 Tempo 분산 추적](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/ab822eb48f92706ceebedfae00cef70dc7af94ca/docs/decisions/0027-tempo-distributed-tracing.md)
- 관련 Wiki: [infra 관측 구성 설계 및 구현](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%EA%B4%80%EC%B8%A1-%EA%B5%AC%EC%84%B1-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84) · [infra 트러블슈팅 Gateway 과부하 OOMKilled](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-Gateway-%EA%B3%BC%EB%B6%80%ED%95%98-OOMKilled)
