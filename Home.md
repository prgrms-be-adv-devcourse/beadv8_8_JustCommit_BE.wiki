# REPLANT 백엔드 Wiki

replant는 직접 키운 식물을 사고파는 C2C 식물 마켓입니다. 이 Wiki에서는 백엔드의 주요 기능을 어떤 이유로 설계했고, 어떻게 구현하고 검증했는지 정리합니다.

> **처음 오셨나요?** [처음 읽는 사람을 위한 replant 백엔드 안내](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/%EC%B2%98%EC%9D%8C-%EC%9D%BD%EB%8A%94-%EC%82%AC%EB%9E%8C%EC%9D%84-%EC%9C%84%ED%95%9C-replant-%EB%B0%B1%EC%97%94%EB%93%9C-%EC%95%88%EB%82%B4>)에서 서비스 구성, 요청이 지나는 길, 용어, 읽는 순서를 10분 안에 볼 수 있습니다.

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
| 인프라 | [서버 구성 및 배포](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%EC%84%9C%EB%B2%84-%EA%B5%AC%EC%84%B1-%EB%B0%8F-%EB%B0%B0%ED%8F%AC>) | 게시됨 |
| 인프라 | [관측 구성 설계 및 구현](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%EA%B4%80%EC%B8%A1-%EA%B5%AC%EC%84%B1-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84>) | 게시됨 |
| 인프라 | [추적 꼬리 샘플링 도입과 전후 측정](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%EC%B6%94%EC%A0%81-%EA%BC%AC%EB%A6%AC-%EC%83%98%ED%94%8C%EB%A7%81-%EB%8F%84%EC%9E%85%EA%B3%BC-%EC%A0%84%ED%9B%84-%EC%B8%A1%EC%A0%95>) | 게시됨 |
| 인프라 | [트러블슈팅: Gateway 과부하 OOMKilled](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-Gateway-%EA%B3%BC%EB%B6%80%ED%95%98-OOMKilled>) | 게시됨 |
| 인프라 | [트러블슈팅: Tempo 컴팩션 OOMKilled](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-Tempo-%EC%BB%B4%ED%8C%A9%EC%85%98-OOMKilled>) | 게시됨 |
| 인프라 | [트러블슈팅: 데이터 서버 관측 설정 미반영](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/infra-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%8D%B0%EC%9D%B4%ED%84%B0-%EC%84%9C%EB%B2%84-%EA%B4%80%EC%B8%A1-%EC%84%A4%EC%A0%95-%EB%AF%B8%EB%B0%98%EC%98%81>) | 게시됨 |
| Gateway | [Gateway 설계 및 구현](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/gateway-Gateway-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84>) | 게시됨 |
| 회원·인증 | [Spring Security · JWT 인증인가 설계](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/Spring-Security-%C2%B7-JWT-%EC%9D%B8%EC%A6%9D%EC%9D%B8%EA%B0%80-%EC%84%A4%EA%B3%84>) | 게시됨 |
| 회원·인증 | [카카오 소셜 로그인 및 연결 해제 웹훅 구현 기록](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/%EC%B9%B4%EC%B9%B4%EC%98%A4-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EB%B0%8F-%EC%97%B0%EA%B2%B0-%ED%95%B4%EC%A0%9C-%EC%9B%B9%ED%9B%85-%EA%B5%AC%ED%98%84-%EA%B8%B0%EB%A1%9D>) | 게시됨 |
| 회원·인증 | [계좌 변경 및 HMAC 기반 중복 검증](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/%EA%B3%84%EC%A2%8C-%EB%B3%80%EA%B2%BD-%EB%B0%8F-HMAC-%EA%B8%B0%EB%B0%98-%EC%A4%91%EB%B3%B5-%EA%B2%80%EC%A6%9D>) | 게시됨 |
| 회원·인증 | [인증 메일 비동기 발송 설계 및 구현](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/%EC%9D%B8%EC%A6%9D-%EB%A9%94%EC%9D%BC-%EB%B9%84%EB%8F%99%EA%B8%B0-%EB%B0%9C%EC%86%A1-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84>) | 게시됨 |
| 회원·인증 | [회원 탈퇴 및 개인정보 익명화 · 재가입 제한](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/%ED%9A%8C%EC%9B%90-%ED%83%88%ED%87%B4-%EB%B0%8F-%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4-%EC%9D%B5%EB%AA%85%ED%99%94-%C2%B7-%EC%9E%AC%EA%B0%80%EC%9E%85-%EC%A0%9C%ED%95%9C>) | 게시됨 |
| 상품 | [product 서비스 개요](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/product-%EC%84%9C%EB%B9%84%EC%8A%A4-%EA%B0%9C%EC%9A%94>) | 게시됨 |
| 상품 | [상품 검색 OpenSearch 설계 및 구현](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/product-%EC%83%81%ED%92%88-%EA%B2%80%EC%83%89-OpenSearch-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84>) | 게시됨 |
| 상품 | [상품 검색 LIKE에서 OpenSearch로 전환](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/product-%EC%83%81%ED%92%88-%EA%B2%80%EC%83%89-LIKE%EC%97%90%EC%84%9C-OpenSearch%EB%A1%9C-%EC%A0%84%ED%99%98>) | 게시됨 |
| 상품 | [상품 사진 자동 검수 설계 및 구현](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/product-%EC%83%81%ED%92%88-%EC%82%AC%EC%A7%84-%EC%9E%90%EB%8F%99-%EA%B2%80%EC%88%98-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84>) | 게시됨 |
| 상품 | [사진 검수 관리자 확인 비율 줄이기 실험](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/product-%EC%82%AC%EC%A7%84-%EA%B2%80%EC%88%98-%EA%B4%80%EB%A6%AC%EC%9E%90-%ED%99%95%EC%9D%B8-%EB%B9%84%EC%9C%A8-%EC%A4%84%EC%9D%B4%EA%B8%B0-%EC%8B%A4%ED%97%98>) | 게시됨 |
| 상품 | [product 이벤트와 트랜잭션 설계](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/product-%EC%9D%B4%EB%B2%A4%ED%8A%B8%EC%99%80-%ED%8A%B8%EB%9E%9C%EC%9E%AD%EC%85%98-%EC%84%A4%EA%B3%84>) | 게시됨 |
| 상품 | [OpenSearch 무응답 장애 대응 구현 기록](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/product-OpenSearch-%EB%AC%B4%EC%9D%91%EB%8B%B5-%EC%9E%A5%EC%95%A0-%EB%8C%80%EC%9D%91-%EA%B5%AC%ED%98%84-%EA%B8%B0%EB%A1%9D>) | 게시됨 |
| 상품 | [트러블슈팅: OpenSearch 무응답 시 검색 요청 멈춤](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/product-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-OpenSearch-%EB%AC%B4%EC%9D%91%EB%8B%B5-%EC%8B%9C-%EA%B2%80%EC%83%89-%EC%9A%94%EC%B2%AD-%EB%A9%88%EC%B6%A4>) | 게시됨 |
| 상품 | [트러블슈팅: 큰 사진의 검수 실패](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/product-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%ED%81%B0-%EC%82%AC%EC%A7%84%EC%9D%98-%EA%B2%80%EC%88%98-%EC%8B%A4%ED%8C%A8>) | 게시됨 |
| 상품 | [트러블슈팅: 품종 목록 가나다순 정렬](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/product-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%ED%92%88%EC%A2%85-%EB%AA%A9%EB%A1%9D-%EA%B0%80%EB%82%98%EB%8B%A4%EC%88%9C-%EC%A0%95%EB%A0%AC>) | 게시됨 |
| AI | [품종 의미 검색 및 챗봇 RAG 설계 및 구현](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/ai-%ED%92%88%EC%A2%85-%EC%9D%98%EB%AF%B8-%EA%B2%80%EC%83%89-%EB%B0%8F-%EC%B1%97%EB%B4%87-RAG-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84>) | 게시됨 |
| AI | [트러블슈팅: 챗봇 고정 문장 답변](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/ai-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EC%B1%97%EB%B4%87-%EA%B3%A0%EC%A0%95-%EB%AC%B8%EC%9E%A5-%EB%8B%B5%EB%B3%80>) | 게시됨 |
| AI | [트러블슈팅: 벡터 검색이 10번째 요청부터 느려짐](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/ai-%ED%8A%B8%EB%9F%AC%EB%B8%94%EC%8A%88%ED%8C%85-%EB%B2%A1%ED%84%B0-%EA%B2%80%EC%83%89%EC%9D%B4-10%EB%B2%88%EC%A7%B8-%EC%9A%94%EC%B2%AD%EB%B6%80%ED%84%B0-%EB%8A%90%EB%A0%A4%EC%A7%90>) | 게시됨 |
| 거래·배송 | [택배 예약 큐 설계 및 구현](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/market-%ED%83%9D%EB%B0%B0-%EC%98%88%EC%95%BD-%ED%81%90-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84>) | 게시됨 |
