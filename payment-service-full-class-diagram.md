# [Full] payment-service Class Diagram

> payment-service (지급 및 통계)의 전체 클래스 구조를 보여준다. 모든 패키지와 클래스 간의 관계를 포함한다.

```mermaid
classDiagram

namespace kr_go_sido_payment_domain {
    class DisbursementList { <<Aggregate Root>> }
    class FieldDisbursementRecord { <<Aggregate Root>> }
    class StatisticsReport { <<Aggregate Root>> }
    class DisbursementListStatus { <<enumeration>> }
    class FieldDisbursementStatus { <<enumeration>> }
    class PaymentMethod { <<enumeration>> }
    class DisbursementListId { <<Value Object>> }
    class FieldDisbursementRecordId { <<Value Object>> }
    class StatisticsReportId { <<Value Object>> }
    class DisbursementListCreatedEvent { <<Domain Event>> }
    class FieldDisbursementRecordedEvent { <<Domain Event>> }
    class DocumentDomainException { <<Exception>> }
    class DocumentErrorCode { <<enumeration>> }
}

namespace kr_go_sido_payment_application_service {
    class DisbursementService { <<Service>> }
    class FieldDisbursementService { <<Service>> }
    class StatisticsService { <<Service>> }
}

namespace kr_go_sido_payment_application_port_in {
    class GenerateDisbursementListUseCase { <<interface>> }
    class RegisterFieldDisbursementResultUseCase { <<interface>> }
    class CompileStatisticsUseCase { <<interface>> }
    class QueryStatisticsUseCase { <<interface>> }
    class GenerateDisbursementListCommand { <<Command>> }
    class RegisterFieldDisbursementCommand { <<Command>> }
}

namespace kr_go_sido_payment_application_port_out {
    class SaveDisbursementListPort { <<interface>> }
    class LoadDisbursementListPort { <<interface>> }
    class SaveFieldDisbursementPort { <<interface>> }
    class SaveStatisticsReportPort { <<interface>> }
}

namespace kr_go_sido_payment_application_port_out_external {
    class PaymentPartnerPort { <<interface>> }
    class LocalVoucherSystemPort { <<interface>> }
}

namespace kr_go_sido_payment_adapter_in_web {
    class DisbursementController { <<Controller>> }
    class FieldDisbursementController { <<Controller>> }
    class StatisticsController { <<Controller>> }
    class GenerateDisbursementListRequest { <<DTO>> }
    class DisbursementListResponse { <<DTO>> }
}

namespace kr_go_sido_payment_adapter_out_persistence {
    class DisbursementListPersistenceAdapter { <<Adapter>> }
    class FieldDisbursementPersistenceAdapter { <<Adapter>> }
    class StatisticsReportPersistenceAdapter { <<Adapter>> }
    class DocumentMapper { <<Component>> }
    class DisbursementListJpaEntity { <<Entity>> }
    class FieldDisbursementJpaEntity { <<Entity>> }
    class StatisticsReportJpaEntity { <<Entity>> }
}

namespace kr_go_sido_payment_adapter_out_external {
    class PaymentPartnerAdapter { <<Adapter>> }
    class LocalVoucherSystemAdapter { <<Adapter>> }
}

%% Relationships
DisbursementService ..|> GenerateDisbursementListUseCase
FieldDisbursementService ..|> RegisterFieldDisbursementResultUseCase
StatisticsService ..|> CompileStatisticsUseCase
StatisticsService ..|> QueryStatisticsUseCase

DisbursementService --> SaveDisbursementListPort
DisbursementService --> PaymentPartnerPort
FieldDisbursementService --> SaveFieldDisbursementPort
FieldDisbursementService --> LocalVoucherSystemPort
StatisticsService --> SaveStatisticsReportPort

DisbursementListPersistenceAdapter ..|> SaveDisbursementListPort
PaymentPartnerAdapter ..|> PaymentPartnerPort
FieldDisbursementPersistenceAdapter ..|> SaveFieldDisbursementPort
LocalVoucherSystemAdapter ..|> LocalVoucherSystemPort
StatisticsReportPersistenceAdapter ..|> SaveStatisticsReportPort

DisbursementController --> GenerateDisbursementListUseCase
FieldDisbursementController --> RegisterFieldDisbursementResultUseCase
StatisticsController --> QueryStatisticsUseCase

DisbursementListPersistenceAdapter --> DocumentMapper
DocumentMapper --> DisbursementList
DocumentMapper --> DisbursementListJpaEntity
```
