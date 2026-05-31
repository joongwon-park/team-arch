# Common Library Functional Overview

> `common/*` 모듈은 전 서비스에 걸쳐 공통적으로 사용되는 핵심 기능들을 제공하며, 기술적 복잡성을 추상화하고 일관된 구현 패턴을 강제한다.

```mermaid
classDiagram
    class common_core {
        +DomainEvent
        +AggregateId
        +BaseException
        +ErrorCode
    }
    class common_web {
        +ApiResponse
        +ErrorResponse
        +GlobalExceptionHandler
    }
    class common_security {
        +JwtProvider
        +AuditLogAspect
        +SecurityContextHolder
    }
    class common_domain {
        +RegionCode
    }
    class common_egov {
        +AbstractEgovController
        +EgovAbstractServiceImpl
    }

    common_core <.. common_web : depends on
    common_security ..> common_web : secures
    common_domain ..> common_security : provides context
    common_egov ..> common_web : extends
```

### 공통 라이브러리 주요 기능 설명

| 모듈 명 | 주요 기능 (Capabilities) | 설명 |
| :--- | :--- | :--- |
| **common-core** | **DDD 기반 기술 인프라** | 도메인 이벤트(`DomainEvent`), 식별자(`AggregateId`), 표준 예외 구조(`BaseException`, `ErrorCode`) 등 비즈니스 로직 구현을 위한 핵심 추상 계층 제공 |
| **common-web** | **표준 통신 규격** | 전 서비스 공통 응답 포맷(`ApiResponse`), 에러 응답(`ErrorResponse`), 전역 예외 처리(`GlobalExceptionHandler`)를 통해 일관된 API 규격 보장 |
| **common-security** | **보안 및 인증/인가** | JWT 생성 및 검증(`JwtProvider`), 요청 컨텍스트 관리, AOP 기반의 감사 로그(`AuditLog`) 생성 기능을 통해 무상태(Stateless) 보안 환경 구축 |
| **common-domain** | **공통 도메인 모델** | `RegionCode`(지역 코드)와 같은 전사 공통 가치 객체(VO)를 관리하며, 데이터 샤딩 및 지역별 접근 제어의 기준 데이터로 활용 |
| **common-egov** | **전자정부 호환 계층** | 전자정부 프레임워크(`eGovFrame`)의 서비스/컨트롤러 구조와 연동되는 어댑터 클래스를 제공하여 표준 준수 및 마이그레이션 용이성 확보 |

