> **담당 범위:** product · ai 담당 문서 정리
>
> **대상 서비스·모듈:** `services/product` (+ `services/ai`의 품종 의미 검색 · 챗봇)
>
> **관련 Issue·PR:** 각 문서 머리말
>
> **정리 기준:** [`19e98bcc`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/commit/19e98bcc472d82351095e74b0d629e96903b40ae) (develop, 2026-12-01)
>
> **정리 기준일:** 2026.12.01

## 목차

1. [도입 배경과 범위](#1-도입-배경과-범위)
2. [설계와 서비스 경계](#2-설계와-서비스-경계)
3. [처리 흐름과 전환 절차](#3-처리-흐름과-전환-절차)
4. [참고 자료](#4-참고-자료)

---

## 1. 도입 배경과 범위

replant(C2C 식물 마켓)에서 **상품 · 품종 · 상품 검색 · 사진 검수**를 맡는 서비스입니다. 세미 프로젝트의 Spring Modulith 모놀리스에서 MSA로 나누며 product 서비스가 됐습니다. 설계 · 정책의 원본은 저장소 [`docs/`](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/tree/develop/docs)이고, 이 Wiki는 처음 보는 사람이 「왜 · 어떻게 · 숫자」를 따라가도록 정리한 것입니다.

| 기능 | 내용 | 문서 |
|---|---|---|
| 상품 | 등록 · 수정 · 삭제 · 숨김, 관리자 강제 숨김(사유와 함께, 판매자는 풀 수 없음, #696), 상태 6개(`REVIEW_PENDING` · `REJECTED` · `ACTIVE` · `PAYMENT_PENDING` · `SOLD_OUT` · `DELETED`), 상품 상세에 판매자 탈퇴 여부 `sellerWithdrawn`(회원 복제본 기준, 탈퇴한 판매자 상점은 404라 화면이 「상점 보기」를 숨김, #732) | [product 서비스 카드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/services/product.md) |
| 품종 | 농사로 실내정원용 215종 + 「기타」, 판매 금지 품종은 `banned_species`로 따로 | 위와 같습니다 |
| 상품 검색 | OpenSearch(nori · 가중치 · 오타 허용), 장애 시 DB `LIKE`, 비동기 무중단 재색인(#695), 매일 04시 정합성 점검(#700) | [[product-상품-검색-OpenSearch-설계-및-구현]] |
| 사진 검수 | OpenAI Moderation + Claude Haiku, 품종 불일치면 Pl@ntNet 2차 확인(#705), 관리자 확인 · 이의 신청. 정상 상품 관리자 확인 34% → 15.1%(같은 사진 재판정) | [[product-상품-사진-자동-검수-설계-및-구현]] · [[product-사진-검수-관리자-확인-비율-줄이기-실험]] |
| 예약 · 판매 완료 | 주문 예약은 market의 내부 REST, 판매 완료 · 해제 · 재개는 market 이벤트 | [[product-이벤트와-트랜잭션-설계]] |
| 품종 의미 검색 · 챗봇 (ai) | 임베딩(질문 임베딩 캐시, #694) → pgvector(질의 벡터 타입 파라미터, #701) → Claude Haiku (RAG), 품종 이름 일치 우선(#702), 답변 스트리밍 SSE(#699) | [[ai-품종-의미-검색-및-챗봇-RAG-설계-및-구현]] |

## 2. 설계와 서비스 경계

```mermaid
flowchart LR
    U[사용자] --> GW[Gateway]
    GW --> PR[product]
    GW --> AI[ai]
    MK[market] -- "예약 (내부 REST)" --> PR
    MK -- "주문 이벤트 (market.*.v1)" --> PR
    MB[member] -- "member.events.v1" --> PR
    PR -- "product.events.v1" --> AI
    PR -- "product.events.v1" --> NT[notification]
    PR -- "자기 토픽 구독 → 색인" --> OS[(OpenSearch)]
    PR -- "사진 검수" --> EXT[OpenAI · Anthropic · Pl@ntNet]
```

| 방향 | 방식 | 내용 |
|---|---|---|
| market → product | 내부 REST | 상품 일괄 조회, 예약 (가격이 바뀌었으면 409 `PRICE_CHANGED`) |
| market → product | Kafka | 결제 완료 → `SOLD_OUT`, 결제 전 만료 · 실패 → `ACTIVE`, 취소 · 반품 → 판매 재개 |
| member → product | Kafka | 회원 복제본을 저장하고, 탈퇴하면 판매 중 · 검수 중 · 반려 상품을 `DELETED`로 바꿉니다 |
| product → ai · notification | Kafka (Outbox) | 상품 등록 · 수정 · 상태 변경, 검수 통과 · 반려 · 지연 알림 |
| product → 다른 내부 서비스 | 없습니다 | product는 다른 내부 서비스를 동기 호출하지 않습니다 |

데이터 소유: `PRODUCT` · `PRODUCT_IMAGE` · `SPECIES` · `BANNED_SPECIES` · `IMAGE_REVIEW` · `PRODUCT_RESERVATION` · `MEMBER_REPLICA` · `OUTBOX_EVENT` · `SEARCH_INDEX_JOB` 등 (전체 → [소유 테이블](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/services/product.md#소유-테이블))

## 3. 처리 흐름과 전환 절차

| 문서 | 유형 | 한 줄 요약 |
|---|---|---|
| [[product-상품-검색-OpenSearch-설계-및-구현]] | 기능 구현 | 이벤트 색인 · 외부 버전 · alias 무중단 재색인(작업 기록 · 서버 간 잠금) · 정합성 점검 · `LIKE` 대체 |
| [[product-상품-사진-자동-검수-설계-및-구현]] | 기능 구현 | 판정 규칙 · 실판매 사진 실측 · 엔진 오류 재처리 · 관리자 확인 · 이의 신청 |
| [[ai-품종-의미-검색-및-챗봇-RAG-설계-및-구현]] | 기능 구현 | 품종 · 상품 문서 임베딩, 유사도 하한, 답변 규칙, 질문 임베딩 캐시 · 검색 동시 실행, 이름 일치 우선, 답변 스트리밍 |
| [[product-사진-검수-관리자-확인-비율-줄이기-실험]] | 실험 기록 | 저장한 엔진 결과 재판정 · 규칙별 비교 · Pl@ntNet · Plant.id 비교, 34% → 15.1% (#677 · #704) |
| [[product-상품-검색-LIKE에서-OpenSearch로-전환]] | 전환 기록 | 전환 절차와 1만 · 3만 · 10만 개 측정 |
| [[product-이벤트와-트랜잭션-설계]] | 아키텍처 기록 | Outbox · 상품 버전 · 트랜잭션 밖 외부 호출 · REST와 이벤트 경계 |
| [[product-트러블슈팅-OpenSearch-무응답-시-검색-요청-멈춤]] | 트러블슈팅 | 연결 풀 · 동시 검색 상한 (#587) |
| [[product-트러블슈팅-큰-사진의-검수-실패]] | 트러블슈팅 | base64 4/3배 · 4xx 재처리 (#597) |
| [[product-트러블슈팅-품종-목록-가나다순-정렬]] | 트러블슈팅 | DB 정렬 규칙 (#610) |
| [[ai-트러블슈팅-챗봇-고정-문장-답변]] | 트러블슈팅 | `llmCalls=0` · 키 미반영 |
| [[ai-트러블슈팅-벡터-검색이-10번째-요청부터-느려짐]] | 트러블슈팅 | 준비된 문장 일반 계획 · `PGvector` (#698) |

## 4. 참고 자료

- [product 서비스 카드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/services/product.md) · [ai 서비스 카드](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/services/ai.md)
- [결정 기록 (ADR)](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/tree/develop/docs/decisions)
- [용어집](https://github.com/prgrms-be-adv-devcourse/beadv8_8_JustCommit_BE/blob/develop/docs/glossary.md)
