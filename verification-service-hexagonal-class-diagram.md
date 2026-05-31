# [Hexagonal] verification-service Class Diagram

> verification-service (수급 자격 검증)의 헥사고날 아키텍처 구조를 중심으로 주요 클래스 간의 관계를 보여준다.

```mermaid
classDiagram

classDef protagonist fill:#FFF4B8,stroke:#C9A227,color:#000000,stroke-width:2px;
classDef neighbor fill:#F3F4F6,stroke:#9CA3AF,color:#000000,stroke-width:1px;
classDef datastore fill:#DBEAFE,stroke:#2563EB,color:#000000,stroke-width:1px;
classDef external fill:#EDE9FE,stroke:#7C3AED,color:#000000,stroke-width:1px;

namespace kr_go_sido_verification_application_port_in {
    class VerifyApplicationEligibilityUseCase {
        <<interface>>
        +verifyEligibility(VerifyEligibilityCommand) VerificationResult
    }
}

namespace kr_go_sido_verification_application_service {
    class ApplicationVerificationService {
        <<Service>>
        -LoadApplicationPort loadApplicationPort
        -SaveApplicationPort saveApplicationPort
        -MoisVerificationPort moisVerificationPort
        -NtsVerificationPort ntsVerificationPort
        +verifyEligibility(VerifyEligibilityCommand) VerificationResult
    }
}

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

namespace kr_go_sido_verification_application_port_out {
    class SaveApplicationPort {
        <<interface>>
        +save(OilSubsidyApplication) OilSubsidyApplication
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

namespace kr_go_sido_verification_adapter_out_persistence {
    class ApplicationPersistenceAdapter {
        <<Adapter>>
        -ApplicationJpaRepository repository
        -ApplicationMapper mapper
        +save(OilSubsidyApplication) OilSubsidyApplication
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

%% Relationships
ApplicationVerificationService ..|> VerifyApplicationEligibilityUseCase

ApplicationVerificationService --> OilSubsidyApplication : manages
ApplicationVerificationService --> SaveApplicationPort
ApplicationVerificationService --> MoisVerificationPort
ApplicationVerificationService --> NtsVerificationPort

ApplicationPersistenceAdapter ..|> SaveApplicationPort
MoisVerificationAdapter ..|> MoisVerificationPort
NtsVerificationAdapter ..|> NtsVerificationPort

class OilSubsidyApplication:::protagonist
class ApplicationVerificationService:::neighbor
class MoisVerificationPort:::neighbor
class NtsVerificationPort:::neighbor
class MoisVerificationAdapter:::neighbor
class NtsVerificationAdapter:::neighbor
```

---

### 주요 클래스 및 역할 정의

| 패키지 (Package) | 클래스 (Class) | 역할 및 설명 |
|:---|:---|:---|
| `application.port.in` | **VerifyApplicationEligibilityUseCase** | 수급 자격 검증 처리를 정의한 인바운드 포트 |
| `application.service` | **ApplicationVerificationService** | 외부 기관(행안부, 국세청) 연계를 통한 검증 비즈니스 로직을 총괄하는 애플리케이션 서비스 |
| `domain.model` | **OilSubsidyApplication** | 검증 대상 신청 정보 및 검증 결과(VerificationResult)를 관리하는 Aggregate Root |
| `application.port.out` | **SaveApplicationPort** | 검증 결과가 반영된 신청 정보를 영속화하기 위한 아웃바운드 포트 |
| `application.port.out.external` | **MoisVerificationPort** | 행정안전부 주민등록 정보 연계 검증을 위해 정의된 아웃바운드 포트 |
| `application.port.out.external` | **NtsVerificationPort** | 국세청 소득 정보 연계 검증을 위해 정의된 아웃바운드 포트 |
| `adapter.out.persistence` | **ApplicationPersistenceAdapter** | JPA를 통해 DB에 검증 상태 및 결과를 저장하는 아웃바운드 어댑터 |
| `adapter.out.external` | **MoisVerificationAdapter** | 행안부 시스템과 실제 통신하여 주민등록 정보를 확인하는 외부 연계 어댑터 |
| `adapter.out.external` | **NtsVerificationAdapter** | 국세청 시스템과 실제 통신하여 소득 정보를 확인하는 외부 연계 어댑터 |
