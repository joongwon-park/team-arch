# [L4] application-service Class Diagram

> application-service (민원 접수)의 핵심 클래스 구조를 보여준다. 주인공은 신청 Aggregate Root다.

| 항목 | 설명 |
|---|---|
| 주인공 | OilSubsidyApplication |
| 역할 | 고유가 피해지원금 신청의 상태 전이 및 도메인 이벤트 생성을 담당하는 Aggregate Root다. |
| 상세화 | 헥사고날 아키텍처의 포트 및 어댑터 관계를 포함한다. |

```mermaid
classDiagram

classDef protagonist fill:#FFF4B8,stroke:#C9A227,color:#000000,stroke-width:2px;
classDef neighbor fill:#F3F4F6,stroke:#9CA3AF,color:#000000,stroke-width:1px;
classDef datastore fill:#DBEAFE,stroke:#2563EB,color:#000000,stroke-width:1px;
classDef external fill:#EDE9FE,stroke:#7C3AED,color:#000000,stroke-width:1px;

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
        +readyForDisbursement() void
        +disburse() void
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
        +receivePortalApplication(...) String
        +registerFieldApplication(...) String
    }
}

namespace kr_go_sido_application_application_port_out {
    class SaveApplicationPort {
        <<interface>>
        +save(OilSubsidyApplication) OilSubsidyApplication
    }
}

namespace kr_go_sido_application_adapter_out_persistence {
    class ApplicationPersistenceAdapter {
        <<Adapter>>
        -ApplicationJpaRepository repository
        -ApplicationMapper mapper
        +save(OilSubsidyApplication) OilSubsidyApplication
    }
}

namespace kr_go_sido_application_adapter_in_web {
    class ApplicationReceptionController {
        <<Controller>>
        -ReceivePortalApplicationUseCase portalUseCase
        -RegisterFieldApplicationUseCase fieldUseCase
        +receivePortal(PortalApplicationRequest) ApplicationResponse
    }
}

ApplicationReceptionService ..|> ReceivePortalApplicationUseCase
ApplicationReceptionService ..|> RegisterFieldApplicationUseCase
ApplicationReceptionService --> SaveApplicationPort
ApplicationPersistenceAdapter ..|> SaveApplicationPort
ApplicationReceptionController --> ReceivePortalApplicationUseCase
ApplicationReceptionController --> RegisterFieldApplicationUseCase
ApplicationReceptionService --> OilSubsidyApplication : manages

class OilSubsidyApplication:::protagonist
class ReceivePortalApplicationUseCase:::neighbor
class RegisterFieldApplicationUseCase:::neighbor
class ApplicationReceptionService:::neighbor
class SaveApplicationPort:::neighbor
class ApplicationPersistenceAdapter:::neighbor
class ApplicationReceptionController:::neighbor
```
