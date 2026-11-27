# REPLANT 백엔드 Wiki

replant는 직접 키운 식물을 사고파는 C2C 식물 마켓입니다. 이 Wiki에서는 백엔드의 주요 기능을 어떤 이유로 설계했고, 어떻게 구현하고 검증했는지 정리합니다.

## 1. 프로젝트 문서

설계와 정책의 기준은 저장소의 `docs/`입니다. 세미 프로젝트의 모듈형 모놀리스와 최종 프로젝트의 서비스 분리 과정은 문서에 기록된 기준 버전과 함께 확인할 수 있습니다.

| 찾는 내용 | 문서 |
| --- | --- |
| 프로젝트 소개와 로컬 실행 안내 | [README](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/README.md) |
| 서비스별 설계, API, 데이터, 테스트 문서 | [설계 문서 지도](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/AGENTS.md#문서-지도) |
| 주요 설계 결정과 선택 이유 | [ADR 목록](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/tree/develop/docs/decisions) |
| 전체 외부·내부 HTTP API | [API 명세](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/API-%EB%AA%85%EC%84%B8) |

## 2. 구현 기록

| 도메인 | 문서 주제 | 상태 |
| --- | --- | --- |
| 아키텍처 | [모노레포(Gradle 멀티 프로젝트) 구성 기록](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/%EB%AA%A8%EB%85%B8%EB%A0%88%ED%8F%AC(Gradle-%EB%A9%80%ED%8B%B0-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8)-%EA%B5%AC%EC%84%B1-%EA%B8%B0%EB%A1%9D>) | 게시됨 |
| 아키텍처 | [공통 Outbox 모듈 멘토링 코드 리뷰](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/%EA%B3%B5%ED%86%B5-Outbox-%EB%AA%A8%EB%93%88-%EB%A9%98%ED%86%A0%EB%A7%81-%EC%BD%94%EB%93%9C-%EB%A6%AC%EB%B7%B0>) | 게시됨 |
| 회원·인증 | [Spring Security · JWT 인증인가 설계](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/Spring-Security-%C2%B7-JWT-%EC%9D%B8%EC%A6%9D%EC%9D%B8%EA%B0%80-%EC%84%A4%EA%B3%84>) | 게시됨 |
| 회원·인증 | [카카오 소셜 로그인 및 연결 해제 웹훅 구현 기록](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/%EC%B9%B4%EC%B9%B4%EC%98%A4-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EB%B0%8F-%EC%97%B0%EA%B2%B0-%ED%95%B4%EC%A0%9C-%EC%9B%B9%ED%9B%85-%EA%B5%AC%ED%98%84-%EA%B8%B0%EB%A1%9D>) | 게시됨 |
| 회원·인증 | [계좌 변경 및 HMAC 기반 중복 검증](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/%EA%B3%84%EC%A2%8C-%EB%B3%80%EA%B2%BD-%EB%B0%8F-HMAC-%EA%B8%B0%EB%B0%98-%EC%A4%91%EB%B3%B5-%EA%B2%80%EC%A6%9D>) | 게시됨 |
| 회원·인증 | [인증 메일 비동기 발송 설계 및 구현](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/%EC%9D%B8%EC%A6%9D-%EB%A9%94%EC%9D%BC-%EB%B9%84%EB%8F%99%EA%B8%B0-%EB%B0%9C%EC%86%A1-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84>) | 게시됨 |
| 회원·인증 | [회원 탈퇴 및 개인정보 익명화 · 재가입 제한](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/%ED%9A%8C%EC%9B%90-%ED%83%88%ED%87%B4-%EB%B0%8F-%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4-%EC%9D%B5%EB%AA%85%ED%99%94-%C2%B7-%EC%9E%AC%EA%B0%80%EC%9E%85-%EC%A0%9C%ED%95%9C>) | 게시됨 |
| 거래·배송 | 택배 예약 큐 설계 및 구현 | 팀 Wiki 등록 후보 |
