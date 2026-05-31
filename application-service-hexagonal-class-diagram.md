# [Hexagonal] application-service Class Diagram

> application-service (민원 접수)의 헥사고날 아키텍처 구조를 중심으로 주요 클래스 간의 관계를 보여준다.

```mermaid
classDiagram

classDef protagonist fill:#FFF4B8,stroke:#C9A227,color:#000000,stroke-width:2px;
classDef neighbor fill:#F3F4F6,stroke:#9CA3AF,color:#000000,stroke-width:1px;
classDef datastore fill:#DBEAFE,stroke:#2563EB,color:#000000,stroke-width:1px;
classDef external fill:#EDE9FE,stroke:#7C3AED,color:#000000,stroke-width:1px;

namespace kr_go_sido_application_adapter_in_web {
    class ApplicationReceptionController {
        <<Controller>>
        -ReceivePortalApplicationUseCase portalUseCase
        -RegisterFieldApplicationUseCase fieldUseCase
        +receivePortal(PortalApplicationRequest) ApplicationResponse
        +registerField(FieldApplicationRequest) ApplicationResponse
    }
}

namespace kr_go_sido_application_application_port_in {
    class ReceivePortalApplicationUseCase {
        <<interface>>
        +receivePortalApplication(ReceivePortalApplicationCommand) String
    }
    class RegisterFieldApplicationUseCase {
        <<interface>>
        +registerFieldApplication(RegisterFieldApplicationCommand) String
    }
}

namespace kr_go_sido_application_application_service {
    class ApplicationReceptionService {
        <<Service>>
        -SaveApplicationPort saveApplicationPort
        -CheckDuplicateApplicationPort checkDuplicateApplicationPort
        -PublishApplicationEventPort publishApplicationEventPort
        +receivePortalApplication(ReceivePortalApplicationCommand) String
        +registerFieldApplication(RegisterFieldApplicationCommand) String
    }
}

namespace kr_go_sido_application_domain_model {
    class OilSubsidyApplication {
        <<Aggregate Root>>
        -ApplicationId applicationId
        -ApplicantInfo applicantInfo
        -RegionCode regionCode
        -ApplicationChannel applicationChannel
        -PaymentMethod paymentMethod
        -ApplicationStatus status
        -VerificationResult verificationResult
        -String duplicateCheckKey
        +receive(ApplicantInfo, RegionCode, ApplicationChannel, PaymentMethod)$ OilSubsidyApplication
        +startVerification() void
        +completeVerification(VerificationResult) void
        +holdVerification(String) void
        +pendApproval() void
        +approve() void
        +reject(String) void
    }
}

namespace kr_go_sido_application_application_port_out {
    class SaveApplicationPort {
        <<interface>>
        +save(OilSubsidyApplication) OilSubsidyApplication
    }
    class PublishApplicationEventPort {
        <<interface>>
        +publishEvent(DomainEvent) void
    }
    class CheckDuplicateApplicationPort {
        <<interface>>
        +isDuplicateInProgress(String) boolean
    }
}

namespace kr_go_sido_application_adapter_out_persistence {
    class ApplicationPersistenceAdapter {
        <<Adapter>>
        -ApplicationJpaRepository repository
        -ApplicationMapper mapper
        +save(OilSubsidyApplication) OilSubsidyApplication
        +isDuplicateInProgress(String) boolean
    }
}

namespace kr_go_sido_application_adapter_out_messaging {
    class ApplicationEventPublisherAdapter {
        <<Adapter>>
        +publishEvent(DomainEvent) void
    }
}

%% Relationships
ApplicationReceptionController --> ReceivePortalApplicationUseCase
ApplicationReceptionController --> RegisterFieldApplicationUseCase

ApplicationReceptionService ..|> ReceivePortalApplicationUseCase
ApplicationReceptionService ..|> RegisterFieldApplicationUseCase

ApplicationReceptionService --> OilSubsidyApplication : manages
ApplicationReceptionService --> SaveApplicationPort
ApplicationReceptionService --> CheckDuplicateApplicationPort
ApplicationReceptionService --> PublishApplicationEventPort

ApplicationPersistenceAdapter ..|> SaveApplicationPort
ApplicationPersistenceAdapter ..|> CheckDuplicateApplicationPort
ApplicationEventPublisherAdapter ..|> PublishApplicationEventPort

class OilSubsidyApplication:::protagonist
class ReceivePortalApplicationUseCase:::neighbor
class RegisterFieldApplicationUseCase:::neighbor
class ApplicationReceptionService:::neighbor
class SaveApplicationPort:::neighbor
class ApplicationPersistenceAdapter:::neighbor
class ApplicationReceptionController:::neighbor
```

---

### 주요 클래스 및 역할 정의

| 패키지 (Package) | 클래스 (Class) | 역할 및 설명 |
|:---|:---|:---|
| `adapter.in.web` | **ApplicationReceptionController** | 외부 HTTP 요청(정부24 포털/현장 창구)을 받아 유스케이스로 전달하는 인바운드 어댑터 |
| `application.port.in` | **ReceivePortalApplicationUseCase** | 포털 신청 접수 처리를 정의한 인바운드 포트 (인터페이스) |
| `application.port.in` | **RegisterFieldApplicationUseCase** | 현장 신청 등록 처리를 정의한 인바운드 포트 (인터페이스) |
| `application.service` | **ApplicationReceptionService** | 신청 접수 비즈니스 로직을 조정하고, 중복 체크 및 도메인 이벤트를 관리하는 애플리케이션 서비스 |
| `domain.model` | **OilSubsidyApplication** | 고유가 피해지원금 신청 정보를 관리하고 상태 전이를 담당하는 Aggregate Root (도메인 핵심) |
| `application.port.out` | **SaveApplicationPort** | 신청 정보를 저장소에 저장하기 위해 정의된 아웃바운드 포트 |
| `application.port.out` | **PublishApplicationEventPort** | 신청 완료 등 도메인 이벤트를 메시징 시스템에 발행하기 위한 아웃바운드 포트 |
| `application.port.out` | **CheckDuplicateApplicationPort** | 동일 신청자의 중복 접수 여부를 확인하기 위해 정의된 아웃바운드 포트 |
| `adapter.out.persistence` | **ApplicationPersistenceAdapter** | JPA를 사용하여 DB에 신청 정보를 영속화하고 중복을 확인하는 아웃바운드 어댑터 |
| `adapter.out.messaging` | **ApplicationEventPublisherAdapter** | Kafka 등을 통해 타 서비스로 도메인 이벤트를 발행하는 아웃바운드 어댑터 |
