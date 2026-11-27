# REPLANT 백엔드 Wiki

replant는 직접 키운 식물을 사고파는 C2C 식물 마켓입니다. 이 Wiki에서는 백엔드의 주요 기능을 어떤 이유로 설계했고, 어떻게 구현하고 검증했는지 정리합니다.

## 1. 프로젝트 문서

설계와 정책의 기준은 저장소의 `docs/`입니다. 세미 프로젝트의 모듈형 모놀리스와 최종 프로젝트의 서비스 분리 과정은 문서에 기록된 기준 버전과 함께 확인할 수 있습니다.

| 찾는 내용 | 문서 |
| --- | --- |
| 프로젝트 소개와 로컬 실행 안내 | [README](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/README.md) |
| 서비스별 설계, API, 데이터, 테스트 문서 | [설계 문서 지도](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/AGENTS.md#문서-지도) |
| 주요 설계 결정과 선택 이유 | [ADR 목록](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/tree/develop/docs/decisions) |

## 2. 구현 기록

| 도메인 | 문서 주제 | 상태 |
| --- | --- | --- |
| 회원·인증 | 카카오 소셜 로그인 및 연결 해제 웹훅 구현 기록 | 팀 Wiki 등록 후보 |
| 거래·배송 | 택배 예약 큐 설계 및 구현 | 팀 Wiki 등록 후보 |

팀 Wiki에 문서를 추가하면 해당 제목에 페이지 링크를 연결합니다.

## 3. 문서 추가 방법

1. 문서 상단에 대상 서비스, 기준 커밋, 관련 Issue·PR을 적습니다.
2. 구현 배경과 선택 이유를 먼저 설명하고, 주요 동작과 검증 결과를 이어서 정리합니다. 본문은 `~합니다` 체를 사용하고, 표는 항목과 조건을 비교할 때 사용합니다.
3. 코드와 테스트 결과는 확인한 근거에 연결하고, 미실행 항목은 따로 표시합니다. 예제와 로그는 개인정보와 인증정보를 가린 뒤 공유합니다.
4. 팀 리뷰를 거쳐 Wiki에 등록하고 이 페이지의 구현 기록에 링크를 추가합니다.