# [L4] verification-service Class Diagram

> verification-service (수급 자격 검증)의 핵심 클래스 구조를 보여준다. 주인공은 신청 Aggregate Root (복제본)다.

| 항목 | 설명 |
|---|---|
| 주인공 | OilSubsidyApplication |
| 역할 | 외부 연계(행안부, 국세청)를 통한 수급 자격 검증 상태를 관리하는 Aggregate Root다. |
| 상세화 | 외부 연계 포트(MoisVerificationPort, NtsVerificationPort)를 포함한다. |

```mermaid
classDiagram

classDef protagonist fill:#FFF4B8,stroke:#C9A227,color:#000000,stroke-width:2px;
classDef neighbor fill:#F3F4F6,stroke:#9CA3AF,color:#000000,stroke-width:1px;
classDef datastore fill:#DBEAFE,stroke:#2563EB,color:#000000,stroke-width:1px;
classDef external fill:#EDE9FE,stroke:#7C3AED,color:#000000,stroke-width:1px;

namespace kr_go_sido_verification_domain_model {
    class OilSubsidyApplication {
        <<Aggregate Root>>
        -ApplicationId applicationId
        -ApplicationStatus status
        -VerificationResult verificationResult
        +startVerification() void
        +completeVerification(VerificationResult) void
        +holdVerification(String) void
    }
}

namespace kr_go_sido_verification_domain_vo {
    class VerificationResult {
        <<Value Object>>
        -boolean eligible
        -String reason
        +eligible(...)$ VerificationResult
        +ineligible(...)$ VerificationResult
    }
}

namespace kr_go_sido_verification_application_service {
    class ApplicationVerificationService {
        <<Service>>
        -LoadApplicationPort loadApplicationPort
        -MoisVerificationPort moisVerificationPort
        -NtsVerificationPort ntsVerificationPort
        +verifyEligibility(VerifyEligibilityCommand) VerificationResult
    }
}

namespace kr_go_sido_verification_application_port_out_external {
    class MoisVerificationPort {
        <<interface>>
        +verify(String, String) boolean
    }

    class NtsVerificationPort {
        <<interface>>
        +verify(String) boolean
    }
}

namespace kr_go_sido_verification_adapter_out_external {
    class MoisVerificationAdapter {
        <<Adapter>>
        +verify(String, String) boolean
    }

    class NtsVerificationAdapter {
        <<Adapter>>
        +verify(String) boolean
    }
}

ApplicationVerificationService --> OilSubsidyApplication : manages
OilSubsidyApplication --> VerificationResult
ApplicationVerificationService --> MoisVerificationPort
ApplicationVerificationService --> NtsVerificationPort
MoisVerificationAdapter ..|> MoisVerificationPort
NtsVerificationAdapter ..|> NtsVerificationPort

class OilSubsidyApplication:::protagonist
class VerificationResult:::neighbor
class ApplicationVerificationService:::neighbor
class MoisVerificationPort:::neighbor
class NtsVerificationPort:::neighbor
class MoisVerificationAdapter:::neighbor
class NtsVerificationAdapter:::neighbor
```
