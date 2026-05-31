# [Full] management-service Class Diagram

> management-service (사용자 및 기관 관리)의 전체 클래스 구조를 보여준다. 모든 패키지와 클래스 간의 관계를 포함한다.

```mermaid
classDiagram

namespace kr_go_sido_management_domain {
    class SystemUser { <<Aggregate Root>> }
    class Agency { <<Aggregate Root>> }
    class SubsidyPolicy { <<Aggregate Root>> }
    class ExternalLinkConfig { <<Aggregate Root>> }
    class UserRole { <<enumeration>> }
    class UserStatus { <<enumeration>> }
    class AgencyType { <<enumeration>> }
    class LinkType { <<enumeration>> }
    class TargetSystem { <<enumeration>> }
    class SystemUserId { <<Value Object>> }
    class AgencyId { <<Value Object>> }
    class SubsidyPolicyId { <<Value Object>> }
    class ExternalLinkConfigId { <<Value Object>> }
    class Department { <<Value Object>> }
    class CommonCode { <<Value Object>> }
    class EligibilityCriteria { <<Value Object>> }
}

namespace kr_go_sido_management_application_service {
    class UserManagementService { <<Service>> }
    class AgencyService { <<Service>> }
    class SubsidyPolicyService { <<Service>> }
    class ExternalLinkConfigService { <<Service>> }
}

namespace kr_go_sido_management_application_port_in {
    class RegisterUserUseCase { <<interface>> }
    class ChangeUserStatusUseCase { <<interface>> }
    class ManageSubsidyPolicyUseCase { <<interface>> }
    class ManageExternalLinkConfigUseCase { <<interface>> }
    class GetUserQuery { <<interface>> }
    class RegisterUserCommand { <<Command>> }
    class ChangeUserStatusCommand { <<Command>> }
    class SaveSubsidyPolicyCommand { <<Command>> }
}

namespace kr_go_sido_management_application_port_out {
    class SaveUserPort { <<interface>> }
    class LoadUserPort { <<interface>> }
    class UserCachePort { <<interface>> }
    class SaveAgencyPort { <<interface>> }
    class LoadAgencyPort { <<interface>> }
}

namespace kr_go_sido_management_adapter_in_web {
    class UserController { <<Controller>> }
    class AgencyController { <<Controller>> }
    class SubsidyPolicyController { <<Controller>> }
    class ExternalLinkConfigController { <<Controller>> }
    class AuthController { <<Controller>> }
    class RegisterUserRequest { <<DTO>> }
    class LoginRequest { <<DTO>> }
}

namespace kr_go_sido_management_adapter_out_persistence {
    class UserPersistenceAdapter { <<Adapter>> }
    class AgencyPersistenceAdapter { <<Adapter>> }
    class SubsidyPolicyPersistenceAdapter { <<Adapter>> }
    class ExternalLinkConfigPersistenceAdapter { <<Adapter>> }
    class UserAgencyMapper { <<Component>> }
    class SystemUserJpaEntity { <<Entity>> }
    class AgencyJpaEntity { <<Entity>> }
    class SubsidyPolicyJpaEntity { <<Entity>> }
    class ExternalLinkConfigJpaEntity { <<Entity>> }
}

namespace kr_go_sido_management_adapter_out_cache {
    class UserCacheAdapter { <<Adapter>> }
}

%% Relationships
UserManagementService ..|> RegisterUserUseCase
UserManagementService ..|> ChangeUserStatusUseCase
AgencyService --> SaveAgencyPort
SubsidyPolicyService ..|> ManageSubsidyPolicyUseCase

UserManagementService --> SaveUserPort
UserManagementService --> UserCachePort
UserPersistenceAdapter ..|> SaveUserPort
UserCacheAdapter ..|> UserCachePort

UserController --> RegisterUserUseCase
AgencyController --> AgencyService
SubsidyPolicyController --> ManageSubsidyPolicyUseCase

UserPersistenceAdapter --> UserAgencyMapper
UserAgencyMapper --> SystemUser
UserAgencyMapper --> SystemUserJpaEntity
```
