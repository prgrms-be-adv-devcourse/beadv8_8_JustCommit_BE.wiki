
> 🏠 [services/ 서비스 모듈 골격 · 서비스별 DB 반영 (PR #269) - 머지 후 할 일 요약](https://claude.ai/artifact/P6CSExsCCPj1Ys4zEAYHfp?sk=EIUU2OaRNkATsfd0SYo_uw#3ad0eb4a-b1ce.m31rpg49jxj.952)


서비스 이전 및 공통 모듈 사용법

> **기준:** 2026.11.09 / develop `91411e8`
>
> 모노레포 전환 과정에서 팀원들의 서비스 이전과 공통 모듈 적용을 지원하기 위해 작성한 개발 가이드입니다.
>
> 당시의 프로젝트 구조와 작업 진행 상황을 기준으로 작성했으며, 최종 구현 상태와는 차이가 있을 수 있습니다.
>
> **설계 규칙은 `docs/`가 기준입니다.**
>
> - `docs/conventions/common-modules.md`
> - `docs/conventions/internal-api.md`
> - `docs/conventions/auth.md`
> - `docs/infra/database.md`
>
> 기존 모놀리스의 최종 코드는 `modulith-final` 태그에서 확인할 수 있습니다.

## 목차

1. [처음 시작할 때](#section-1)
2. [현재 프로젝트 구조](#section-2)
3. [기존 코드를 서비스로 옮기는 방법](#section-3)
4. [서비스별 DB와 Flyway](#section-4)
5. [서비스에 JWT 인증 적용하기](#section-5)
6. [다른 서비스의 내부 API 호출하기](#section-6)
7. [새 공통 모듈 추가하기](#section-7)
8. [자주 발생한 오류와 해결 방법](#section-8)
9. [전환 당시 남아 있던 작업](#section-9)
10. [참고](#references)

---

<a name="section-1"></a>

<details>
<summary><h2>1. 처음 시작할 때</h2></summary>


### 1-1. develop 최신 코드 받기

```bash
git switch develop
git pull --ff-only origin develop
```

IntelliJ에서 Gradle을 새로고침합니다.

루트 프로젝트를 실행 앱에서 제외했기 때문에 `JustCommitApplication`은 더 이상 실행되지 않습니다. 각 서비스의 `{Service}Application`을 실행해야 합니다.

IntelliJ에서 `IDE modules ... were removed` 알림이 나와도 정상입니다. 기존 루트 모듈을 복원하지 않아도 됩니다.

### 1-2. 로컬 DB 준비

프로젝트 루트에서 실행합니다.

```bash
docker compose up -d postgres

docker exec -i justcommit-postgres \
  psql -U justcommit -d justcommit -v ON_ERROR_STOP=1 \
  < docker/postgres/01-service-databases.sql
```

- 서비스별 DB와 계정을 생성하는 SQL입니다.
- 기존 `justcommit` DB와 데이터는 유지합니다.
- 이미 생성된 DB와 계정은 다시 만들지 않도록 구성되어 있습니다.
- 로컬 DB 비밀번호는 각 계정 이름과 같습니다.

**주의:** `docker compose down -v`는 사용하지 마세요. PostgreSQL 외에 Redis·Kafka·RustFS 볼륨까지 삭제될 수 있습니다.

### 1-3. 서비스 실행

```bash
./gradlew :services:member:bootRun
```

`member` 대신 본인 서비스명을 입력하면 됩니다.

서비스 실행 전에 해당 서비스에 필요한 환경변수와 DB 테이블이 준비되어 있어야 합니다. Flyway V1이 아직 없는 서비스는 `ddl-auto: validate` 설정 때문에 시작하지 못할 수 있습니다.

### 1-4. 빌드 확인

```bash
./gradlew :services:member:build
```

전체 프로젝트 확인:

```bash
./gradlew build
```

서비스 테스트에서는 Testcontainers를 사용하므로 Docker Desktop이 실행 중이어야 합니다.

</details>

---

<a name="section-2"></a>

<details>
<summary><h2>2. 현재 프로젝트 구조</h2></summary>

### 2-1. 디렉터리 구성

```text
beadv8_8_JustCommit_BE/
├── settings.gradle
├── build.gradle
├── common/
│   ├── common-core/
│   ├── common-web/
│   ├── common-security-core/
│   └── common-security-servlet/
├── services/
│   ├── member/
│   ├── product/
│   ├── market/
│   ├── payment/
│   ├── settlement/
│   └── notification/
├── docker/
├── docs/
└── src/                  # 기존 모놀리스 코드
```

**루트 `src/`는 이전 작업을 위한 원본 코드입니다.** 더 이상 빌드되지 않으며, 코드 이동(`git mv`) 외에는 수정하지 않습니다.

각 서비스는 독립적인 Spring Boot 애플리케이션으로 빌드·실행합니다. 서비스끼리 Gradle 프로젝트 의존성을 추가하지 않고 공통 코드는 `common/`을 통해 사용합니다.

### 2-2. 공통 모듈 역할

| 모듈 | 담당 기능 |
| --- | --- |
| `common-core` | ApiResponse, ErrorCode 등 공통 타입 |
| `common-web` | 공통 예외 처리, 페이징, 내부 API 호출 |
| `common-security-core` | JWT 공개키 검증, AuthMember 등 |
| `common-security-servlet` | JWT 인증 필터, 401/403 처리, 보안 기본 설정 |

Gateway용 WebFlux 보안 모듈과 common-messaging은 별도 작업 예정입니다.

### 2-3. 서비스 이전 현황

11월 9일 문서 기준입니다.

| 서비스 | 진행 상태 |
| --- | --- |
| member | 코드 이전 · RS256 발급 · V1 완료 (PR #312) |
| product | 코드 이전 · 보안 연결 완료 (PR #308), V1 별도 작업 |
| market | 코드 이전 · V1 · 내부 API 클라이언트 적용 |
| settlement | 이전 진행 중 (PR #310) |
| payment | 이전 예정 |
| notification | 이전 예정 |

관련 작업: 서비스 골격·DB 설정 PR #269, 공통 보안 PR #271.

</details>

---

<a name="section-3"></a>

<details>
<summary><h2>3. 기존 코드를 서비스로 옮기는 방법</h2></summary>

### 3-1. 코드 이동

기존 패키지 구조를 유지한 상태로 `services/` 아래로 옮깁니다.

member 예시:

```text
이전
src/main/java/com/justcommit/backend/member/

이후
services/member/src/main/java/com/justcommit/backend/member/
```

가능하면 `git mv`를 사용하세요. 테스트 코드도 함께 이동합니다.

대상 폴더가 이미 있다면 폴더 전체를 한 번에 옮기지 말고 내부 파일·하위 패키지 단위로 이동해야 합니다.

**권장:** 이동 작업만 먼저 커밋하고, 코드 수정은 다음 커밋으로 구분합니다. 리뷰 시 어떤 코드가 이동됐고 무엇이 변경됐는지 확인하기 쉽습니다.

### 3-2. 이동하면서 확인할 것

- `build.gradle`에 필요한 의존성 추가 (Security, Redis, Kafka, S3, Mail 등)
- 기존 Spring Modulith의 `@ApplicationModule` 선언 제거
- 다른 서비스의 Entity·Repository·Service를 직접 참조하는 코드 수정
- 서비스 고유의 `SecurityConfig`, `JpaAuditingConfig`, `OpenApiConfig` 구성
- `BaseTimeEntity`는 서비스별로 관리
- Flyway V1 작성 후 DB 스키마 검증
- 테스트 및 서비스 단독 실행 확인

기존 의존성은 `modulith-final` 태그의 루트 `build.gradle`을 참고하되, 본인 서비스에서 실제로 사용하는 것만 추가합니다.

### 3-3. 서비스 간 호출

기존 모놀리스처럼 다른 서비스의 Java 클래스를 직접 호출할 수 없습니다.

- 즉시 결과가 필요한 호출 → 내부 REST API (`common-web`)
- 비동기 처리가 가능한 작업 → Kafka 이벤트 (common-messaging 적용 후)

다른 서비스 코드를 복사해서 해결하지 않습니다.

### 3-4. 코드 이동 시 주의

IntelliJ에서 파일 전체를 복사·붙여넣으면 들여쓰기나 import가 대량으로 변경될 수 있습니다.

커밋 전에 확인하세요.

```bash
git status
git diff --stat
git diff -w --stat
git diff --check
```

공백을 무시한 변경량과 일반 변경량이 크게 다르다면 불필요한 서식 변경이 포함됐는지 확인하세요.

</details>

---

<a name="section-4"></a>

<details>
<summary><h2>4. 서비스별 DB와 Flyway</h2></summary>

### 4-1. 로컬 DB 정보

| 서비스 | DB | 계정 | 포트 |
| --- | --- | --- | --- |
| member | `member_db` | `member_app` | 8081 |
| product | `product_db` | `product_app` | 8082 |
| market | `market_db` | `market_app` | 8083 |
| payment | `payment_db` | `payment_app` | 8084 |
| settlement | `settlement_db` | `settlement_app` | 8085 |
| notification | `notification_db` | `notification_app` | 8086 |

서비스 계정은 다른 서비스 DB에 접속할 수 없도록 권한을 분리했습니다. 기존 `justcommit` DB는 기존 권한을 유지합니다.

### 4-2. Flyway 작성 규칙

경로:

```text
services/<서비스>/src/main/resources/db/migration/
```

파일 예시:

```text
V1__create_member_tables.sql
```

작성할 때 확인할 사항:

- 현재 엔티티를 기준으로 테이블·PK·UNIQUE·NOT NULL·인덱스 생성
- 동일 서비스 DB 안에서만 FK 사용
- 서비스별 V1부터 시작
- 다른 환경에 적용된 마이그레이션 파일은 수정하지 않고 새 버전 추가
- 중복 가입 오류처럼 제약 이름으로 예외를 구분하는 코드가 있다면 SQL에도 동일한 제약 이름 사용

서비스 시작 시 Flyway가 마이그레이션을 적용하고, Hibernate는 `ddl-auto: validate`로 스키마를 검사합니다.

**엔티티가 있다면 V1도 함께 작성하는 것이 기본입니다.** V1이 없는 상태로 먼저 PR을 올려야 하는 경우에는 테스트에서 `ddl-auto: none` 등을 임시로 적용하고 후속 이슈를 남겨야 합니다.

### 4-3. 테스트

Testcontainers PostgreSQL을 사용합니다.

- `@Container` + `@ServiceConnection`
- 테스트 전용 설정: `src/test/resources/application-test.yml`
- 테스트 클래스에서 `@ActiveProfiles("test")`
- JWT 테스트 키는 필요하면 `@DynamicPropertySource`에서 생성

`./gradlew build`가 성공해도 데이터 제약이나 중복 가입 처리까지 모두 검증된 것은 아닙니다. 업무상 중요한 제약은 별도 통합 테스트로 확인해야 합니다.

</details>

---

<a name="section-5"></a>

<details>
<summary><h2>5. 서비스에 JWT 인증 적용하기</h2></summary>

사용 모듈: `common-security-core`, `common-security-servlet`

### 5-1. Gradle 의존성

서비스의 `build.gradle`에 추가합니다.

```groovy
implementation project(':common:common-security-servlet')
```

`common-security-core`와 필요한 Spring Security 의존성이 함께 연결됩니다.

### 5-2. JWT 공개키 설정

`application.yml`:

```yaml
jwt:
  public-key: ${JWT_PUBLIC_KEY}
```

- member가 RSA 개인키로 Access Token을 발급합니다.
- Gateway와 각 서비스는 공개키로 검증합니다.
- 모든 서비스의 공개키는 member의 개인키와 대응해야 합니다.
- JWT 키에는 개발용 기본값을 넣지 않습니다.

member만 `JWT_PRIVATE_KEY`가 필요합니다.

### 5-3. SecurityConfig

각 서비스는 공개 경로와 권한 정책을 직접 정의합니다.

```java
@Configuration
public class SecurityConfig {

    @Bean
    SecurityFilterChain securityFilterChain(
            HttpSecurity http,
            CommonSecurityConfigurer common
    ) throws Exception {

        common.apply(http);

        return http.authorizeHttpRequests(auth -> auth
                .requestMatchers(
                        HttpMethod.GET,
                        "/api/v1/products",
                        "/api/v1/products/**"
                ).permitAll()
                .requestMatchers(
                        "/swagger-ui/**",
                        "/swagger-ui.html",
                        "/v3/api-docs/**"
                ).permitAll()
                .anyRequest().authenticated()
        ).build();
    }
}
```

위 공개 경로는 product 서비스 예시입니다. 각 서비스의 API 명세에 맞게 수정해야 합니다.

`common.apply(http)`는 JWT 필터, 401/403 JSON 응답, Stateless 설정 등을 적용합니다. member는 추가로 카카오 `oauth2Login` 설정을 사용합니다.

### 5-4. 인증 오류

| 상황 | HTTP 상태 | 에러 코드 |
| --- | --- | --- |
| 토큰 없음 | 401 | `UNAUTHORIZED` |
| 토큰 만료 | 401 | `TOKEN_EXPIRED` |
| 잘못된 토큰·Signup Token | 401 | `INVALID_TOKEN` |
| 권한 없음 | 403 | `FORBIDDEN` |

현재 서비스에서는 JWT 서명·만료·타입을 검증합니다. 블랙리스트 및 회원 단위 토큰 폐기는 Gateway 작업(#229)에서 적용할 예정입니다.

</details>

---

<a name="section-6"></a>

<details>
<summary><h2>6. 다른 서비스의 내부 API 호출하기</h2></summary>

사용 모듈: `common-web`

Spring Boot 4의 HTTP Service Client 그룹을 사용합니다. 실제 적용 사례는 market의 PR #311을 참고하면 됩니다.

### 6-1. API 인터페이스 정의

```java
@HttpExchange("/internal/v1/payments")
public interface PaymentClient {

    @PostExchange("/orders/{orderId}")
    ApiResponse<PaymentResult> pay(
            @PathVariable Long orderId,
            @RequestHeader(InternalApiHeaders.IDEMPOTENCY_KEY)
            String idempotencyKey,
            @RequestBody PaymentRequest request
    );
}
```

설명용 예시입니다. 실제 경로와 요청 DTO는 payment API 명세에 맞춰야 합니다.

### 6-2. 클라이언트 그룹 등록

```java
@Configuration
@ImportHttpServices(
        group = "payment",
        types = PaymentClient.class
)
class InternalClientsConfig {
}
```

### 6-3. application.yml 설정

```yaml
internal-api:
  key: ${INTERNAL_API_KEY:}
  groups:
    - payment

spring:
  http:
    serviceclient:
      payment:
        base-url: ${PAYMENT_SERVICE_URL:http://localhost:8084}
```

**`internal-api`는 최상위에 작성해야 합니다.** `jwt`나 `spring` 아래에 잘못 넣으면 의도한 설정이 적용되지 않습니다.

`payment`라는 그룹 이름은 Java 등록 코드와 YAML에서 일치해야 합니다.

현재 구현에서는 `${INTERNAL_API_KEY:}`처럼 빈 기본값을 지정하고, 내부 그룹의 키가 비어 있으면 시작 시 실패하도록 처리합니다.

### 6-4. common-web이 처리하는 것

| 항목 | 동작 |
| --- | --- |
| `X-Internal-Key` | 내부 API 그룹에만 전달 |
| `Authorization` | 사용자 요청에서 호출하면 JWT 전달 |
| 타임아웃 | 연결 1초, 응답 3초 기본값 |
| 재시도 | 연결 실패 시 1회 재시도 |
| 예외 처리 | 내부 호출 실패를 공통 예외로 변환 |

외부 API(토스 등)는 내부 그룹에 등록하지 않습니다.

`Idempotency-Key`는 자동 생성하지 않습니다. 주문 ID 등 업무 기준으로 정한 값을 호출 시 전달해야 합니다.

### 6-5. 내부 API 실패 처리

| 상황 | 예외 | 기본 응답 |
| --- | --- | --- |
| 연결 실패 | `InternalApiUnavailableException` | 503 |
| 상대 서비스가 503 응답 | `InternalApiErrorException` | 503 |
| 응답 시간 초과·연결 중단 | `InternalApiResultUnknownException` | 504 |
| 기타 HTTP 오류 | `InternalApiErrorException` | 공통 처리 또는 업무 예외 변환 |

특히 응답 시간 초과는 **요청이 실제로 처리됐을 수도 있는 상태**입니다. 결제·환불 같은 작업에서는 실패로 확정하고 바로 재시도하지 않도록 주의해야 합니다.

### 6-6. 현재 확인된 문제와 대응 방법

| 확인된 사항 | 현재 대응 | 이후 작업 |
| --- | --- | --- |
| 환경변수 누락 시 `${INTERNAL_API_KEY}`가 그대로 바인딩될 가능성 | `${INTERNAL_API_KEY:}` 사용 | 공통 키 검증 강화 및 테스트 |
| 응답 본문을 읽는 중 발생한 오류가 공통 예외로 변환되지 않는 경우 | 호출 서비스에서 추가 예외 처리 | 네트워크 타임아웃과 역직렬화 오류 구분하여 보완 |
| 받는 서비스에서 내부 키 검증 미구현 | 사용자 JWT가 필요한 내부 API는 기존 인증 규칙 적용 | `/internal/**` 내부 키 필터 추가 |

세 번째 문제 때문에 **스케줄러나 Kafka 리스너에서 사용자 토큰 없이 내부 API를 호출하면 401이 발생할 수 있습니다.** 내부 키 인증 필터가 적용되기 전까지는 해당 호출이 완전히 연결된 상태가 아닙니다.

</details>

---

<a name="section-7"></a>

<details>
<summary><h2>7. 새 공통 모듈 추가하기</h2></summary>

### 7-1. 기본 순서

1. `common/` 아래 새 모듈 생성
2. `settings.gradle`에 모듈 등록
3. `build.gradle` 작성 (`java-library` 사용)
4. 필요한 공통 코드 이동
5. 사용하는 서비스에 프로젝트 의존성 추가
6. 자동 설정 등록이 필요하면 별도 구성
7. 전체 빌드 및 테스트

`settings.gradle` 예시:

```groovy
include 'common:common-messaging'
```

서비스 의존성 예시:

```groovy
implementation project(':common:common-messaging')
```

공통 라이브러리는 실행 애플리케이션이 아니므로 Spring Boot 플러그인을 적용하지 않습니다.

### 7-2. 의존성 구분

| 선언 | 사용 기준 |
| --- | --- |
| `api` | 공통 모듈의 공개 타입이 다른 의존성의 클래스를 사용하는 경우 |
| `implementation` | 모듈 내부 구현에서만 필요한 경우 |
| `compileOnly` | 컴파일 시에만 필요한 경우 |
| `runtimeOnly` | 실행 시에만 필요한 경우 |
| `testImplementation` | 테스트에서 필요한 경우 |
| `testRuntimeOnly` | 테스트 실행기에 필요한 경우 |

Lombok을 사용한다면 `compileOnly`와 `annotationProcessor`를 모두 설정합니다.

### 7-3. 자동 설정이 필요한 경우

서비스가 별도 설정 없이 공통 기능을 사용해야 한다면 Spring Boot 자동 설정을 등록합니다.

```text
META-INF/spring/
└── org.springframework.boot.autoconfigure.AutoConfiguration.imports
```

해당 파일에 `@AutoConfiguration` 클래스의 전체 이름을 작성합니다.

설정의 기본값을 애플리케이션 초기 단계에 등록해야 한다면 `EnvironmentPostProcessor`를 검토합니다.

### 7-4. 검증

```bash
./gradlew projects
./gradlew :common:common-messaging:build
./gradlew clean build
```

공통 모듈 변경은 여러 서비스에 영향을 줄 수 있으므로, 해당 모듈만 빌드하는 것으로 끝내지 말고 전체 프로젝트 테스트까지 확인하는 것이 좋습니다.

</details>

---

<a name="section-8"></a>

<details>
<summary><h2>8. 자주 발생한 오류와 해결 방법</h2></summary>

모노레포 전환 과정에서 실제로 겪었던 문제를 중심으로 정리했습니다.

### 8-1. Gradle · IntelliJ

| 증상 | 확인할 것 |
| --- | --- |
| 새 모듈이 Gradle에 보이지 않음 | `settings.gradle` 등록 및 Gradle 새로고침 |
| `build` 대신 `buildEnvironment`가 실행됨 | 해당 모듈의 `build.gradle`과 `build` 태스크 확인 |
| `package lombok does not exist` | Lombok 의존성과 annotationProcessor 설정 |
| `Failed to load JUnit Platform` | `junit-platform-launcher` 의존성 |
| `IDE modules ... were removed` | 루트 앱 빌드 제외로 인한 정상 알림 |
| `JustCommitApplication` 실행 불가 | 서비스별 Application 실행 |

### 8-2. DB · 환경변수

| 증상 | 확인할 것 |
| --- | --- |
| `permission denied for database` | 서비스 DB·계정 생성 SQL 실행 여부 |
| `Could not resolve placeholder` | 필수 환경변수 등록 여부 |
| `Schema-validation: missing table` | Flyway V1 작성·적용 여부 |
| `Could not find a valid Docker environment` | Docker Desktop 실행 여부 |
| YAML에 값을 넣었는데 적용 안 됨 | YAML 들여쓰기 및 설정 계층 |
| `custom.kafka.topics...` placeholder 오류 | Kafka 토픽 설정 누락 여부 |

IntelliJ 실행 설정에 넣은 환경변수는 터미널의 `bootRun`에 자동으로 전달되지 않습니다.

### 8-3. Security · 내부 API

| 증상 | 확인할 것 |
| --- | --- |
| Swagger가 401 반환 | SecurityConfig의 Swagger 공개 경로 |
| `Using generated security password` | common-security-servlet 적용 여부 |
| 내부 API 그룹 설정이 적용되지 않음 | `internal-api` 최상위 위치 확인 |
| 내부 호출의 오류가 공통 예외로 변환되지 않음 | 클라이언트 그룹 설정과 인터셉터 적용 여부 |
| 카카오 로그인 KOE006 | Gateway 경유 주소 및 카카오 콘솔 등록 URL |
| `oauth2Login` 실행 실패 | OAuth2 Client 설정 및 YAML 들여쓰기 |

### 8-4. 코드 이동 · Git

| 증상 | 해결 방법 |
| --- | --- |
| 삭제한 import가 다시 생김 | 관련 파일의 package 선언과 IntelliJ 자동 import 확인 |
| `git mv` 후 예상하지 않은 폴더 중첩 | 대상 폴더 존재 여부 확인 후 항목별 이동 |
| diff가 수백 줄로 증가 | 자동 서식 변경 여부 확인 (`git diff -w --stat`) |
| 의도하지 않은 파일까지 커밋됨 | `git status`, staged diff 확인 후 파일별 스테이징 |
| PR 작성 직전에 develop이 변경됨 | 최신 develop 반영 후 다시 빌드·테스트 |

**Git 변경사항을 되돌릴 때는 원본 상태와 미커밋 작업부터 확인하세요.** `reset`, `restore`, `checkout`을 무조건 실행하면 필요한 변경사항까지 사라질 수 있습니다.

</details>

---

<a name="section-9"></a>

<details>
<summary><h2>9. 전환 당시 남아 있던 작업</h2></summary>

### 우선 진행할 작업

- **common-security:** `/internal/**`의 `X-Internal-Key` 검증 필터 추가
- **common-web:** 내부 키 환경변수 검증 보완, 응답 본문 처리 예외 검토
- **common-messaging:** EventEnvelope · Outbox · DLT · 토픽 상수
- **Gateway (#229):** JWT 1차 검증, 블랙리스트, 회원 단위 토큰 폐기, RateLimiter

### 정리 또는 결정이 필요한 사항

- Resilience4j: 팀 문서(ADR 0011)의 미사용 결정과 현재 common-web Retry 구현이 다름 → 구현 또는 문서 정리 필요
- `UserIdMdcFilter` 위치 및 적용
- 서비스별 Dockerfile과 MSA용 `.env.example`
- 반복되는 Gradle 설정의 공통화
- 서비스 이전 완료 후 루트 `src/` 제거
- 필요한 경우 이 페이지의 사용법·문제 해결 내용을 `docs/`로 이관

### 완료된 작업

- common-core 분리 (PR #261)
- common-web 분리 (PR #263, #266)
- 서비스 골격 및 DB 설정 (PR #269)
- common-security 분리 (PR #271)
- member 이전 및 RS256 전환 (PR #312)
- 팀 설계 문서 `docs/` 반영 (#305)

</details>

---

<a name="references"></a>

<details>
<summary><h2>참고</h2></summary>

- **설계·정책:** `docs/`
- **기존 모놀리스:** `modulith-final`
- **서비스 이전 예시:** member PR #312
- **내부 API 클라이언트 사용 예시:** market PR #311
- **환경변수 목록:** `docs/reference/env-vars.md`

새로운 문제가 발견되면 8절에 해결 방법을 추가하고, 아직 해결되지 않은 공통 모듈 문제는 9절에도 남겨 둡니다.

</details>
