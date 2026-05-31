# [L4] payment-service Class Diagram

> payment-service (지급 및 통계)의 핵심 클래스 구조를 보여준다. 주인공은 지급 명부 Aggregate Root다.

| 항목 | 설명 |
|---|---|
| 주인공 | DisbursementList |
| 역할 | 승인된 신청 건을 묶어 파트너사에 전달하고 상태를 관리하는 Aggregate Root다. |
| 상세화 | 현장 지급 기록(FieldDisbursementRecord) 및 통계 보고서(StatisticsReport)를 포함한다. |

```mermaid
classDiagram

classDef protagonist fill:#FFF4B8,stroke:#C9A227,color:#000000,stroke-width:2px;
classDef neighbor fill:#F3F4F6,stroke:#9CA3AF,color:#000000,stroke-width:1px;
classDef datastore fill:#DBEAFE,stroke:#2563EB,color:#000000,stroke-width:1px;
classDef external fill:#EDE9FE,stroke:#7C3AED,color:#000000,stroke-width:1px;

namespace kr_go_sido_payment_domain_model {
    class DisbursementList {
        <<Aggregate Root>>
        -DisbursementListId listId
        -RegionCode regionCode
        -PaymentMethod paymentMethod
        -List~String~ applicationIds
        -DisbursementListStatus status
        +create(RegionCode, PaymentMethod, List~String~)$ DisbursementList
        +transmit() void
        +confirm() void
    }

    class FieldDisbursementRecord {
        <<Aggregate Root>>
        -FieldDisbursementRecordId recordId
        -String applicationId
        -FieldDisbursementStatus status
        +record(String, RegionCode, String, String)$ FieldDisbursementRecord
    }

    class StatisticsReport {
        <<Aggregate Root>>
        -StatisticsReportId reportId
        -int totalCount
        -long totalAmount
        +compile(RegionCode, int, long, Map)$ StatisticsReport
    }
}

namespace kr_go_sido_payment_application_service {
    class DisbursementService {
        <<Service>>
        -SaveDisbursementListPort savePort
        -PaymentPartnerPort partnerPort
        +generateDisbursementList(...) String
    }

    class FieldDisbursementService {
        <<Service>>
        -SaveFieldDisbursementPort savePort
        +registerFieldDisbursement(...) void
    }

    class StatisticsService {
        <<Service>>
        -SaveStatisticsReportPort savePort
        +compileStatistics(...) void
    }
}

DisbursementService --> DisbursementList : manages
FieldDisbursementService --> FieldDisbursementRecord : manages
StatisticsService --> StatisticsReport : manages

class DisbursementList:::protagonist
class FieldDisbursementRecord:::neighbor
class StatisticsReport:::neighbor
class DisbursementService:::neighbor
class FieldDisbursementService:::neighbor
class StatisticsService:::neighbor
```
