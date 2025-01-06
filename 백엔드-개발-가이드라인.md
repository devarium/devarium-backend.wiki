## 1. 멀티 모듈 아키텍처

프로젝트는 네 가지 모듈로 구성되어 있습니다.

- api: 사용자 대상 REST API
- backoffice-api: 관리자 대상 REST API (TODO)
- core: 도메인 모델과 비즈니스 로직
- infrastructure: 외부 시스템 연동 및 기술적 구현

### 1.1 모듈 간 의존성

- core는 다른 모듈에 의존하지 않음
- 동일 계층 내 순환 참조 금지
- 상위 계층에서 하위 계층으로만 참조


```mermaid
flowchart TB
    subgraph Presentation Layer
        A[api]
        B[backoffice-api]
    end
    
    subgraph Domain Layer
        C[core]
        style C fill:#e1f5fe,stroke:#333,stroke-width:2px
    end
    
    subgraph Technical Layer
        D[infrastructure]
    end
    
    A --> C
    B --> C
    D --> C
    
    classDef module fill:#fff,stroke:#333,stroke-width:2px
    class A,B,D module
```

### 1.2 api

사용자게 제공되는 REST API를 담당하는 모듈입니다.

- 외부로 노출되는 HTTP 요청/응답 DTO 정의
- RESTful API 엔드포인트 정의 및 컨트롤러 설계
- OpenAPI 문서 제공
- 요청 유효성 검증 처리
- 보안 설정 및 인증/인가 처리
- 컨트롤러는 반드시 통합 테스트 되어야 함

### 1.3 backoffice-api (TODO)

관리자용 API를 담당할 모듈입니다.

예정된 기능

- 사용자 관리
- 콘텐츠 관리
- 통계 및 모니터링

### 1.4 core

비즈니스 로직과 도메인 모델을 포함하는 핵심 모듈입니다.

- POJO 프로그래밍 지향
- 도메인 모델 정의
- 도메인 예외 정의
- 서비스에서 비즈니스 로직 구현
- 외부 모듈에 의존하지 않음 - 인터페이스 정의하여 사용
  - inbound port: 외부에서 core 모듈을 사용하기 위한 진입점 인터페이스 (외부 모듈에서 사용)
  - outbound port: core 모듈이 외부 시스템을 사용하기 위한 인터페이스 (외부 모듈에서 구현)
- 서비스는 반드시 단위 테스트 되어야 함

### 1.5 infrastructure

외부 시스템과의 연동을 담당하는 모듈입니다.

- core 모듈의 outbound port 구현
- 트랜잭션 처리 및 서비스 계층 프록시
- 기술적 구현에 필요한 설정 추가
- 영속성 관련 엔티티 및 도메인 모델 매핑 정의

## 2. Tech Spec

### 2.1 프로그래밍 언어: Java 21

- LTS(Long Term Support) 버전 사용

### 2.2 프레임워크: Spring Boot 3.3.x

- Spring Framework 6.x 기반
- Spring Security 6.x: OAuth2, JWT 기반 인증
- Spring Data JPA: 타입 세이프한 데이터 접근
- Spring REST Docs: 테스트와 문서화 통합

### 2.3 빌드 도구: Gradle 8.11

- 멀티 모듈 구조 지원
- Maven 대비 간결한 빌드 스크립트
- 유연한 의존성 관리

### 2.4 DB: MySQL 8.0

- InnoDB 엔진의 안정적인 트랜잭션 지원
- JPA/Hibernate와의 뛰어난 호환성
- 풍부한 레퍼런스와 커뮤니티 지원
- 무중단 스키마 변경 지원 (Online DDL)

### 2.5 인프라: AWS

- 클라우드 서비스 표준으로 자리잡은 검증된 플랫폼
- 다양한 관리형 서비스 제공
- 탄력적인 확장성과 비용 효율성

아래와 같은 목적으로 사용됩니다:

- S3: 이미지 저장
- CloudFront: CDN
- RDS: MySQL 호스팅
- EC2: 애플리케이션 서버

### 2.6 캐시: Redis 7.2

- 고성능 캐싱: 인메모리 데이터 저장으로 빠른 응답 속도
- 분산 환경 지원
- 다양한 자료구조

아래와 같은 목적으로 사용됩니다:

- API 응답 캐싱
- 토큰 저장소

### 2.7 코드 품질 (TODO)

- SonarQube
- JaCoCo: 코드 커버리지
- CheckStyle: 코드 스타일 검사

### 2.8 모니터링 (TODO)

- Prometheus: 메트릭 수집
- Grafana: 대시보드
- ELK Stack: 로그 관리

### 2.9 개발 환경

- IntelliJ IDEA Ultimate
- Postman
- GitHub

## 3. Java 코드 스타일

구글 Java 스타일 가이드 적용: https://github.com/google/styleguide/blob/gh-pages/intellij-java-google-style.xml

### 3.1 명명 규칙
```java
// 클래스: PascalCase
public class UserService {
    // 상수: UPPER_SNAKE_CASE 명사형
    private static final int MAX_RETRY_COUNT = 3;
    
    // 변수: camelCase 명사형
    private final UserRepository userRepository;
    
    // 메서드: camelCase 동사형
    public User createUser(CreateUserRequest request) {
        // 구현
    }
}
```

### 3.2 패키지 구조

- 도메인 중심 패키지 구조
- 기능별 하위 패키지 구성

### 3.3 애너테이션

하나의 필드, 매개변수 또는 클래스에 여러 애너테이션 적용 시 `import` 순서대로 애너테이션을 적용합니다.

```java
import jakarta.persistence.Entity;
import jakarta.persistence.Table;
import lombok.Getter;
import lombok.NoArgsConstructor;
...

@Entity
@Table(name = "users")
@Getter
@NoArgsConstructor(access = AccessLevel.PROTECTED)
public class UserEntity extends BaseEntity {

    ...
}
```

단, 중요도에 의해 순서가 변경될 수 있습니다.


### 3.4 클래스 구조

클래스 구조는 아래 순서대로 정의됩니다.

- 필드 선언: `private` -> `protected` -> `public` 순서
  - 상수 필드
  - 인스턴스 필드
- 생성자: 매개변수가 적은 것부터 큰 순서대로 정의
- 메서드
  - Getter와 Setter: 필드 접근 메서드
  - 정적 메서드
  - 핵심 비즈니스 로직 메서드: 메서드 중요도 순서대로 정의
  - 헬퍼 메서드

## 4. 도메인 객체 설계

비즈니스 로직에 사용되는 도메인 모델과 DB와 상호작용 하는 JPA 엔티티를 분리합니다.
도메인 모델은 core 모듈에서 정의하고 엔티티는 infrastructure 모듈에서 정의합니다.

### 4.1 엔티티

### 4.2 도메인 모델

## 5. API 설계

### 5.1 컨트롤러

### 5.2 DTO

## 6. 테스트 코드

given-when-then 형식과 BDD 스타일을 준수합니다. `@Nested` 애너테이션 사용으로 테스트 범위를 구조화하고, `@DisplayNmae` 애너테이션을 사용하여 가독성을 향상시키고 문서화합니다.

### 6.1 단위 테스트

### 6.2 통합 테스트

## 7. 예외 처리

### 7.1 커스텀 예외

```java
public class UserException extends RuntimeException {
    private final UserErrorCode errorCode;
    
    public UserException(UserErrorCode errorCode) {
        super(errorCode.getMessage());
        this.errorCode = errorCode;
    }
}
```

### 7.2 예외 핸들러

## 8. 로깅

### 8.1 로그 레벨
