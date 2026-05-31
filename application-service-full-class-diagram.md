# [Full] application-service Class Diagram

> application-service (민원 접수)의 전체 클래스 구조를 보여준다. 모든 패키지와 클래스 간의 관계를 포함한다.

```mermaid
classDiagram

namespace kr_go_sido_application_domain {
    class OilSubsidyApplication {
        <<Aggregate Root>>
    }
    class ApplicationStatus { <<enumeration>> }
    class ApplicationChannel { <<enumeration>> }
    class PaymentMethod { <<enumeration>> }
    class VerificationResult { <<Value Object>> }
    class ApplicationId { <<Value Object>> }
    class ApplicantInfo { <<Value Object>> }
    class ApplicationVerifiedEvent { <<Domain Event>> }
    class ApplicationReceivedEvent { <<Domain Event>> }
    class ApplicationApprovedEvent { <<Domain Event>> }
    class ApplicationDomainException { <<Exception>> }
    class ApplicationErrorCode { <<enumeration>> }
}

namespace kr_go_sido_application_application_port_in {
    class ReceivePortalApplicationUseCase { <<interface>> }
    class RegisterFieldApplicationUseCase { <<interface>> }
    class QueryApplicationStatusUseCase { <<interface>> }
    class ReceivePortalApplicationCommand { <<Command>> }
    class RegisterFieldApplicationCommand { <<Command>> }
    class ApplicationStatusQuery { <<Query>> }
}

namespace kr_go_sido_application_application_service {
    class ApplicationReceptionService { <<Service>> }
    class ApplicationQueryService { <<Service>> }
}

namespace kr_go_sido_application_application_port_out {
    class SaveApplicationPort { <<interface>> }
    class LoadApplicationPort { <<interface>> }
    class PublishApplicationEventPort { <<interface>> }
    class CheckDuplicateApplicationPort { <<interface>> }
}

namespace kr_go_sido_application_adapter_in_web {
    class ApplicationReceptionController { <<Controller>> }
    class ApplicationQueryController { <<Controller>> }
    class InternalApiController { <<Controller>> }
    class BulkheadTestController { <<Controller>> }
    class PortalApplicationRequest { <<DTO>> }
    class FieldApplicationRequest { <<DTO>> }
    class ApplicationResponse { <<DTO>> }
    class ApplicationStatusResponse { <<DTO>> }
}

namespace kr_go_sido_application_adapter_out_persistence {
    class ApplicationPersistenceAdapter { <<Adapter>> }
    class ApplicationJpaEntity { <<Entity>> }
    class ApplicationJpaRepository { <<interface>> }
    class ApplicationMapper { <<Component>> }
}

namespace kr_go_sido_application_adapter_out_outbox {
    class OutboxRelayService { <<Service>> }
    class ApplicationOutboxEventEntity { <<Entity>> }
    class ApplicationOutboxRepository { <<interface>> }
}

namespace kr_go_sido_application_adapter_out_messaging {
    class ApplicationEventPublisherAdapter { <<Adapter>> }
}

namespace kr_go_sido_application_adapter_out_cache {
    class ApplicationRateLimitAdapter { <<Adapter>> }
}

namespace kr_go_sido_application_config {
    class BulkheadConfig
    class KafkaConfig
    class RedisConfig
    class SecurityConfig
    class RegionAccessAspect
}

%% Relationships
ApplicationReceptionService ..|> ReceivePortalApplicationUseCase
ApplicationReceptionService ..|> RegisterFieldApplicationUseCase
ApplicationQueryService ..|> QueryApplicationStatusUseCase

ApplicationReceptionService --> SaveApplicationPort
ApplicationReceptionService --> CheckDuplicateApplicationPort
ApplicationReceptionService --> PublishApplicationEventPort
ApplicationQueryService --> LoadApplicationPort

ApplicationPersistenceAdapter ..|> SaveApplicationPort
ApplicationPersistenceAdapter ..|> LoadApplicationPort
ApplicationPersistenceAdapter ..|> CheckDuplicateApplicationPort
ApplicationEventPublisherAdapter ..|> PublishApplicationEventPort

ApplicationReceptionController --> ReceivePortalApplicationUseCase
ApplicationReceptionController --> RegisterFieldApplicationUseCase
ApplicationQueryController --> QueryApplicationStatusUseCase

ApplicationPersistenceAdapter --> ApplicationJpaRepository
ApplicationPersistenceAdapter --> ApplicationMapper
ApplicationMapper --> OilSubsidyApplication
ApplicationMapper --> ApplicationJpaEntity

OilSubsidyApplication --> ApplicationStatus
OilSubsidyApplication --> ApplicantInfo
OilSubsidyApplication --> VerificationResult
OilSubsidyApplication ..> ApplicationReceivedEvent

ApplicationOutboxRepository --> ApplicationOutboxEventEntity
OutboxRelayService --> ApplicationOutboxRepository
```
