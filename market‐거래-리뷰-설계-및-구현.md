구매자는 구매 확정 후 판매자 주문에 리뷰를 남길 수 있습니다. 판매자 상점은 리뷰 목록과 집계를 제공하고, 구매자는 주문 상세에서 판매자별 작성 상태를 확인할 수 있습니다.

## 1. 작성 및 삭제 정책

- 구매자 본인의 판매자 주문이며 구매 확정된 상품이 한 개 이상일 때 작성할 수 있습니다. 작성 기한은 구매 확정 시각부터 72시간입니다.
- 판매자 주문 하나에 리뷰 한 건을 허용합니다. 삭제는 삭제 시각을 기록하는 방식으로 처리하므로 삭제 후에도 같은 판매자 주문에 다시 작성할 수 없습니다.
- 작성자 본인은 작성 시각부터 72시간 이내에 삭제할 수 있습니다. 삭제된 리뷰는 목록과 집계에서 제외합니다.

## 2. 리뷰 API

| 메서드 | 경로 | 설명 | 접근 |
| --- | --- | --- | --- |
| POST | `/api/v1/reviews` | 판매자 주문에 리뷰를 작성합니다. | 로그인 |
| GET | `/api/v1/reviews?sellerId=…` | 판매자가 받은 리뷰 목록을 조회합니다. | 공개 |
| GET | `/api/v1/reviews/summary?sellerId=…` | 판매자의 평점, 별점별 건수와 태그 집계를 조회합니다. | 공개 |
| GET | `/api/v1/reviews/me` | 내가 작성한 리뷰 목록을 조회합니다. | 로그인 |
| GET | `/api/v1/reviews/writable` | 작성 가능한 판매자 주문을 조회합니다. | 로그인 |
| GET | `/api/v1/reviews/orders/{orderId}` | 구매자 본인 주문의 판매자별 리뷰 상태를 조회합니다. | 로그인 |
| DELETE | `/api/v1/reviews/{reviewId}` | 내 리뷰를 삭제합니다. | 로그인 |

요청·응답 필드와 오류 코드는 [외부 API 명세의 market 절](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/reference/external-apis.md#market)에서 확인합니다.

## 3. 구현과 확인 범위

작성·삭제 정책은 [ReviewService](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/89fdef8bd17fd90979df4682f9d434c480c5ab4e/services/market/src/main/java/com/justcommit/backend/market/review/application/ReviewService.java)와 [Review](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/89fdef8bd17fd90979df4682f9d434c480c5ab4e/services/market/src/main/java/com/justcommit/backend/market/review/domain/Review.java)에 있습니다. 목록·집계·판매자별 작성 상태는 [ReviewReadService](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/89fdef8bd17fd90979df4682f9d434c480c5ab4e/services/market/src/main/java/com/justcommit/backend/market/review/application/ReviewReadService.java)에서 처리합니다.

기준 커밋 [`89fdef8`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/89fdef8bd17fd90979df4682f9d434c480c5ab4e)의 [ReviewController](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/89fdef8bd17fd90979df4682f9d434c480c5ab4e/services/market/src/main/java/com/justcommit/backend/market/review/presentation/ReviewController.java), 작성·조회 서비스, 도메인 정책을 확인했습니다. 이 문서를 작성하면서 API 호출 테스트는 실행하지 않았습니다.