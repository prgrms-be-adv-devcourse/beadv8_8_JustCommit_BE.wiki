REPLANT 백엔드의 외부 HTTP API와 서비스 간 HTTP API 명세를 한곳에서 찾을 수 있습니다. 서비스별 링크에서 메서드, 경로, 권한과 세부 동작을 확인합니다.

## 외부 API

| 서비스 | 주요 영역 | 명세 |
| --- | --- | --- |
| `member` | 회원, 로그인·토큰, 판매자, 배송지, 계좌, 탈퇴, 카카오 연동 | [member API](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/reference/external-apis.md#member) |
| `product` | 상품, 품종, 이미지 검수 | [product API](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/reference/external-apis.md#product) |
| `market` | 장바구니, 주문, 배송, 반품, 리뷰 | [market API](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/reference/external-apis.md#market) |
| `payment` | 예치금, 충전, 인출, 거래 내역 | [payment API](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/reference/external-apis.md#payment--settlement--notification) |
| `settlement` | 판매 대금 정산 조회 | [settlement API](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/reference/external-apis.md#payment--settlement--notification) |
| `notification` | 알림 목록, 읽음 처리, SSE 구독 | [notification API](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/reference/external-apis.md#payment--settlement--notification) |
| `ai` | 품종 의미 검색, 챗봇 | [ai API](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/reference/external-apis.md#ai) |

외부 명세의 서비스별 표는 공통 접두사 `/api/v1`을 생략합니다. 카카오 OAuth 시작 및 콜백 경로처럼 별도로 전체 경로가 적힌 항목은 표기된 경로를 사용합니다. 추가 예정 항목과 경로 개선안은 원본 문서에서 확인합니다.

## 내부 API와 공통 규칙

- [내부 API 명세](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/reference/internal-apis.md)에서 서비스 간 호출 경로와 제공 서비스를 확인합니다.
- [외부 API 작성 규칙](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/conventions/api-style.md)에서 공통 응답 형식과 경로 규칙을 확인합니다.

## 확인 기준

`develop`의 [`89fdef8`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/89fdef8bd17fd90979df4682f9d434c480c5ab4e)에서 [외부 명세](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/89fdef8bd17fd90979df4682f9d434c480c5ab4e/docs/reference/external-apis.md), [내부 명세](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/89fdef8bd17fd90979df4682f9d434c480c5ab4e/docs/reference/internal-apis.md), [Gateway 라우팅](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/89fdef8bd17fd90979df4682f9d434c480c5ab4e/gateway/src/main/resources/application.yml)과 서비스별 주요 Controller 매핑을 대조했습니다. 위 명세 링크는 `develop`의 원본을 가리킵니다.