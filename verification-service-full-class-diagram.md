# [Full] verification-service Class Diagram

> verification-service (수급 자격 검증)의 전체 클래스 구조를 보여준다. 모든 패키지와 클래스 간의 관계를 포함한다.

```mermaid
classDiagram

namespace kr_go_sido_verification_domain {
    class OilSubsidyApplication { <<Aggregate Root>> }
    class ApplicationStatus { <<enumeration>> }
    class VerificationResult { <<Value Object>> }
    class ApplicantInfo { <<Value Object>> }
    class ApplicationVerifiedEvent { <<Domain Event>> }
    class ApplicationDomainException { <<Exception>> }
    class ApplicationErrorCode { <<enumeration>> }
}

namespace kr_go_sido_verification_application_service {
    class ApplicationVerificationService { <<Service>> }
}

namespace kr_go_sido_verification_application_port_in {
    class VerifyApplicationEligibilityUseCase { <<interface>> }
    class VerifyEligibilityCommand { <<Command>> }
}

namespace kr_go_sido_verification_application_port_out {
    class SaveApplicationPort { <<interface>> }
    class LoadApplicationPort { <<interface>> }
    class PublishApplicationEventPort { <<interface>> }
}

namespace kr_go_sido_verification_application_port_out_external {
    class MoisVerificationPort { <<interface>> }
    class NtsVerificationPort { <<interface>> }
}

namespace kr_go_sido_verification_adapter_out_persistence {
    class ApplicationPersistenceAdapter { <<Adapter>> }
    class ApplicationMapper { <<Component>> }
    class ApplicationJpaEntity { <<Entity>> }
    class ApplicationJpaRepository { <<interface>> }
}

namespace kr_go_sido_verification_adapter_out_external {
    class MoisVerificationAdapter { <<Adapter>> }
    class NtsVerificationAdapter { <<Adapter>> }
}

namespace kr_go_sido_verification_adapter_out_outbox {
    class OutboxRelayService { <<Service>> }
    class ApplicationOutboxRepository { <<interface>> }
}

%% Relationships
ApplicationVerificationService ..|> VerifyApplicationEligibilityUseCase
ApplicationVerificationService --> LoadApplicationPort
ApplicationVerificationService --> SaveApplicationPort
ApplicationVerificationService --> MoisVerificationPort
ApplicationVerificationService --> NtsVerificationPort

ApplicationPersistenceAdapter ..|> SaveApplicationPort
ApplicationPersistenceAdapter ..|> LoadApplicationPort
MoisVerificationAdapter ..|> MoisVerificationPort
NtsVerificationAdapter ..|> NtsVerificationPort

ApplicationVerificationService --> OilSubsidyApplication : manages
OilSubsidyApplication --> VerificationResult
OilSubsidyApplication --> ApplicantInfo

ApplicationPersistenceAdapter --> ApplicationMapper
ApplicationMapper --> OilSubsidyApplication
ApplicationMapper --> ApplicationJpaEntity
```
