**[[Home]]**

**[[처음 읽는 사람용 안내|처음-읽는-사람을-위한-replant-백엔드-안내]]**

**[API 명세](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/API-%EB%AA%85%EC%84%B8)**

<!-- 모듈별 묶음입니다. 새 모듈은 아래와 같은 형식으로 「**모듈명**」 묶음을 추가하고, 페이지 이름은 「모듈명-」으로 시작해 Pages 목록에서도 모듈끼리 모이게 합니다. -->

**gateway**
- [[Gateway 설계 및 구현|gateway-Gateway-설계-및-구현]]

**product**
- [[서비스 개요|product-서비스-개요]]
- [[상품 검색 (OpenSearch)|product-상품-검색-OpenSearch-설계-및-구현]]
- [[LIKE → OpenSearch 전환|product-상품-검색-LIKE에서-OpenSearch로-전환]]
- [[사진 자동 검수|product-상품-사진-자동-검수-설계-및-구현]]
- [[관리자 확인 비율 줄이기 실험|product-사진-검수-관리자-확인-비율-줄이기-실험]]
- [[이벤트 · 트랜잭션 설계|product-이벤트와-트랜잭션-설계]]
- [[OpenSearch 무응답 장애 대응 구현 기록 (#587)|product-OpenSearch-무응답-장애-대응-구현-기록]]
- 트러블슈팅
  - [[OpenSearch 무응답|product-트러블슈팅-OpenSearch-무응답-시-검색-요청-멈춤]]
  - [[큰 사진 검수 실패|product-트러블슈팅-큰-사진의-검수-실패]]
  - [[품종 가나다순 정렬|product-트러블슈팅-품종-목록-가나다순-정렬]]

**ai**
- [[품종 의미 검색 · 챗봇 (RAG)|ai-품종-의미-검색-및-챗봇-RAG-설계-및-구현]]
- 트러블슈팅
  - [[챗봇 고정 문장 답변|ai-트러블슈팅-챗봇-고정-문장-답변]]
  - [[벡터 검색 10번째부터 느려짐|ai-트러블슈팅-벡터-검색이-10번째-요청부터-느려짐]]

**member**
- [Spring Security · JWT 인증인가 설계](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/Spring-Security-%C2%B7-JWT-%EC%9D%B8%EC%A6%9D%EC%9D%B8%EA%B0%80-%EC%84%A4%EA%B3%84>)
- [카카오 소셜 로그인 및 연결 해제 웹훅 구현 기록](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/%EC%B9%B4%EC%B9%B4%EC%98%A4-%EC%86%8C%EC%85%9C-%EB%A1%9C%EA%B7%B8%EC%9D%B8-%EB%B0%8F-%EC%97%B0%EA%B2%B0-%ED%95%B4%EC%A0%9C-%EC%9B%B9%ED%9B%85-%EA%B5%AC%ED%98%84-%EA%B8%B0%EB%A1%9D>)
- [계좌 변경 및 HMAC 기반 중복 검증](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/%EA%B3%84%EC%A2%8C-%EB%B3%80%EA%B2%BD-%EB%B0%8F-HMAC-%EA%B8%B0%EB%B0%98-%EC%A4%91%EB%B3%B5-%EA%B2%80%EC%A6%9D>)
- [인증 메일 비동기 발송 설계 및 구현](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/%EC%9D%B8%EC%A6%9D-%EB%A9%94%EC%9D%BC-%EB%B9%84%EB%8F%99%EA%B8%B0-%EB%B0%9C%EC%86%A1-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84>)
- [회원 탈퇴 및 개인정보 익명화 · 재가입 제한](<https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/%ED%9A%8C%EC%9B%90-%ED%83%88%ED%87%B4-%EB%B0%8F-%EA%B0%9C%EC%9D%B8%EC%A0%95%EB%B3%B4-%EC%9D%B5%EB%AA%85%ED%99%94-%C2%B7-%EC%9E%AC%EA%B0%80%EC%9E%85-%EC%A0%9C%ED%95%9C>)

**market**
- [거래 리뷰 설계 및 구현](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/wiki/market%E2%80%90%EA%B1%B0%EB%9E%98-%EB%A6%AC%EB%B7%B0-%EC%84%A4%EA%B3%84-%EB%B0%8F-%EA%B5%AC%ED%98%84)
- [[택배 예약 큐|market-택배-예약-큐-설계-및-구현]]

**infra**
- [[서버 구성 · 배포|infra-서버-구성-및-배포]]
- [[관측 구성|infra-관측-구성-설계-및-구현]]
- [[추적 꼬리 샘플링 (#662)|infra-추적-꼬리-샘플링-도입과-전후-측정]]
- 트러블슈팅
  - [[Gateway 과부하 OOMKilled|infra-트러블슈팅-Gateway-과부하-OOMKilled]]
  - [[Tempo 컴팩션 OOMKilled|infra-트러블슈팅-Tempo-컴팩션-OOMKilled]]
  - [[데이터 서버 관측 설정 미반영|infra-트러블슈팅-데이터-서버-관측-설정-미반영]]
