# [Hexagonal] management-service Class Diagram

> management-service (사용자 및 기관 관리)의 헥사고날 아키텍처 구조를 중심으로 주요 클래스 간의 관계를 보여준다.

```mermaid
classDiagram

classDef protagonist fill:#FFF4B8,stroke:#C9A227,color:#000000,stroke-width:2px;
classDef neighbor fill:#F3F4F6,stroke:#9CA3AF,color:#000000,stroke-width:1px;
classDef datastore fill:#DBEAFE,stroke:#2563EB,color:#000000,stroke-width:1px;
classDef external fill:#EDE9FE,stroke:#7C3AED,color:#000000,stroke-width:1px;

namespace kr_go_sido_management_adapter_in_web {
    class UserController {
        <<Controller>>
        -RegisterUserUseCase registerUseCase
        +register(RegisterUserRequest) String
    }
    class AgencyController {
        <<Controller>>
        -AgencyService agencyService
        +getAgency(String) AgencyResponse
    }
}

namespace kr_go_sido_management_application_port_in {
    class RegisterUserUseCase {
        <<interface>>
        +registerUser(RegisterUserCommand) String
    }
    class ManageSubsidyPolicyUseCase {
        <<interface>>
        +saveSubsidyPolicy(SaveSubsidyPolicyCommand) String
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
}

namespace kr_go_sido_management_application_port_out {
    class SaveUserPort {
        <<interface>>
        +save(SystemUser) SystemUser
    }
    class SaveAgencyPort {
        <<interface>>
        +save(Agency) Agency
    }
    class UserCachePort {
        <<interface>>
        +cacheUser(UserCacheDto) void
    }
}

namespace kr_go_sido_management_adapter_out_persistence {
    class UserPersistenceAdapter {
        <<Adapter>>
        -SystemUserJpaRepository repository
        -UserAgencyMapper mapper
        +save(SystemUser) SystemUser
    }
    class AgencyPersistenceAdapter {
        <<Adapter>>
        -AgencyJpaRepository repository
        +save(Agency) Agency
    }
}

%% Relationships
UserController --> RegisterUserUseCase
AgencyController --> AgencyService

UserManagementService ..|> RegisterUserUseCase
UserManagementService --> SystemUser : manages
UserManagementService --> SaveUserPort
UserManagementService --> UserCachePort

AgencyService --> Agency : manages
AgencyService --> SaveAgencyPort

UserPersistenceAdapter ..|> SaveUserPort
AgencyPersistenceAdapter ..|> SaveAgencyPort

class SystemUser:::protagonist
class Agency:::neighbor
class UserManagementService:::neighbor
class AgencyService:::neighbor
class UserController:::neighbor
```

---

### 주요 클래스 및 역할 정의

| 패키지 (Package) | 클래스 (Class) | 역할 및 설명 |
|:---|:---|:---|
| `adapter.in.web` | **UserController** | 사용자 등록 및 프로필 조회를 담당하는 웹 인바운드 어댑터 |
| `adapter.in.web` | **AgencyController** | 행정 기관 정보 조회 및 관리를 담당하는 웹 인바운드 어댑터 |
| `application.port.in` | **RegisterUserUseCase** | 공무원 사용자 등록 처리를 정의한 인바운드 포트 |
| `application.port.in` | **ManageSubsidyPolicyUseCase** | 지원금 수급 정책(기준) 설정을 정의한 인바운드 포트 |
| `application.service` | **UserManagementService** | 사용자 등록, 상태 관리 및 권한 할당 로직을 처리하는 애플리케이션 서비스 |
| `application.service` | **AgencyService** | 행정 기관(시도/시군구)의 생성 및 계층 구조 관리를 담당하는 애플리케이션 서비스 |
| `domain.model` | **SystemUser** | 공무원 사용자의 신원 및 소속 정보를 관리하는 Aggregate Root |
| `domain.model` | **Agency** | 행정 기관의 정보와 지역 코드(RegionCode)를 관리하는 Aggregate Root |
| `application.port.out` | **SaveUserPort** | 사용자 정보를 영속화하기 위한 아웃바운드 포트 |
| `application.port.out` | **SaveAgencyPort** | 기관 정보를 영속화하기 위한 아웃바운드 포트 |
| `application.port.out` | **UserCachePort** | 인증 성능 향상을 위해 사용자 정보를 캐시(Redis)에 저장하기 위한 포트 |
| `adapter.out.persistence` | **UserPersistenceAdapter** | JPA를 통해 DB에 사용자 정보를 저장하는 아웃바운드 어댑터 |
| `adapter.out.persistence` | **AgencyPersistenceAdapter** | JPA를 통해 DB에 기관 정보를 저장하는 아웃바운드 어댑터 |
