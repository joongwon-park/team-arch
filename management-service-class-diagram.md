# [L4] management-service Class Diagram

> management-service (사용자 및 기관 관리)의 핵심 클래스 구조를 보여준다. 주인공은 시스템 사용자 Aggregate Root다.

| 항목 | 설명 |
|---|---|
| 주인공 | SystemUser |
| 역할 | 공무원 사용자 정보 및 권한(RegionCode 기반)을 관리하는 Aggregate Root다. |
| 상세화 | 기관(Agency), 정책(SubsidyPolicy), 연계설정(ExternalLinkConfig) 등 관리 대상을 포함한다. |

```mermaid
classDiagram

classDef protagonist fill:#FFF4B8,stroke:#C9A227,color:#000000,stroke-width:2px;
classDef neighbor fill:#F3F4F6,stroke:#9CA3AF,color:#000000,stroke-width:1px;
classDef datastore fill:#DBEAFE,stroke:#2563EB,color:#000000,stroke-width:1px;
classDef external fill:#EDE9FE,stroke:#7C3AED,color:#000000,stroke-width:1px;

namespace kr_go_sido_management_domain_model {
    class SystemUser {
        <<Aggregate Root>>
        -SystemUserId userId
        -String employeeNumber
        -String name
        -RegionCode regionCode
        -UserRole role
        -UserStatus status
        +register(String, String, String, String, RegionCode, UserRole)$ SystemUser
        +activate() void
        +changeRole(UserRole) void
    }

    class Agency {
        <<Aggregate Root>>
        -AgencyId agencyId
        -String name
        -RegionCode regionCode
        -AgencyType type
    }

    class SubsidyPolicy {
        <<Aggregate Root>>
        -SubsidyPolicyId policyId
        -EligibilityCriteria criteria
    }

    class ExternalLinkConfig {
        <<Aggregate Root>>
        -ExternalLinkConfigId configId
        -TargetSystem system
    }
}

namespace kr_go_sido_management_application_service {
    class UserManagementService {
        <<Service>>
        -SaveUserPort saveUserPort
        -UserCachePort userCachePort
        +registerUser(RegisterUserCommand) String
    }

    class AgencyService {
        <<Service>>
        -SaveAgencyPort saveAgencyPort
        +createAgency(CreateAgencyCommand) String
    }
}

namespace kr_go_sido_management_adapter_in_web {
    class UserController {
        <<Controller>>
        -RegisterUserUseCase registerUseCase
        +register(RegisterUserRequest) String
    }
}

UserManagementService --> SystemUser : manages
AgencyService --> Agency : manages
UserController --> UserManagementService

class SystemUser:::protagonist
class Agency:::neighbor
class SubsidyPolicy:::neighbor
class ExternalLinkConfig:::neighbor
class UserManagementService:::neighbor
class AgencyService:::neighbor
class UserController:::neighbor
```
