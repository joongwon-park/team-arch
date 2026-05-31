# [Hexagonal] approval-service Class Diagram

> approval-service (심사 결재)의 헥사고날 아키텍처 구조를 중심으로 주요 클래스 간의 관계를 보여준다.

```mermaid
classDiagram

classDef protagonist fill:#FFF4B8,stroke:#C9A227,color:#000000,stroke-width:2px;
classDef neighbor fill:#F3F4F6,stroke:#9CA3AF,color:#000000,stroke-width:1px;
classDef datastore fill:#DBEAFE,stroke:#2563EB,color:#000000,stroke-width:1px;
classDef external fill:#EDE9FE,stroke:#7C3AED,color:#000000,stroke-width:1px;

namespace kr_go_sido_approval_adapter_in_web {
    class ApprovalController {
        <<Controller>>
        -SubmitApprovalUseCase submitUseCase
        -ProcessApprovalStepUseCase processUseCase
        +submit(SubmitApprovalRequest) String
        +approve(ApproveStepRequest) void
        +reject(RejectStepRequest) void
    }
}

namespace kr_go_sido_approval_application_port_in {
    class SubmitApprovalUseCase {
        <<interface>>
        +submitApproval(SubmitApprovalCommand) String
    }
    class ProcessApprovalStepUseCase {
        <<interface>>
        +approveStep(ApproveStepCommand) void
        +rejectStep(RejectStepCommand) void
    }
}

namespace kr_go_sido_approval_application_service {
    class ApprovalWorkflowService {
        <<Service>>
        -LoadApprovalRequestPort loadPort
        -SaveApprovalRequestPort savePort
        -ApprovalStateMachineService stateMachineService
        +submitApproval(SubmitApprovalCommand) String
        +approveStep(ApproveStepCommand) void
        +rejectStep(RejectStepCommand) void
    }
    class ApprovalStateMachineService {
        <<Service>>
        -StateMachineFactory factory
        +sendEvent(ApprovalRequestId, ApprovalEvent) void
    }
}

namespace kr_go_sido_approval_domain_model {
    class ApprovalRequest {
        <<Aggregate Root>>
        -ApprovalRequestId approvalRequestId
        -String applicationId
        -RegionCode regionCode
        -ApprovalState state
        -List~ApprovalStep~ approvalLine
        -int currentStepIndex
        +create(String, RegionCode, List~ApprovalStep~)$ ApprovalRequest
        +submit() void
        +approveCurrentStep(String, String) void
        +rejectCurrentStep(String, String) void
        +withdraw(String) void
    }
    class ApprovalStep {
        <<Value Object>>
        -String approverId
        -StepStatus status
        +approve(String, String) void
        +reject(String, String) void
    }
}

namespace kr_go_sido_approval_application_port_out {
    class SaveApprovalRequestPort {
        <<interface>>
        +save(ApprovalRequest) ApprovalRequest
    }
    class UpdateApplicationStatusPort {
        <<interface>>
        +updateStatus(String, String) void
    }
}

namespace kr_go_sido_approval_adapter_out_persistence {
    class ApprovalPersistenceAdapter {
        <<Adapter>>
        -ApprovalRequestJpaRepository repository
        -ApprovalMapper mapper
        +save(ApprovalRequest) ApprovalRequest
    }
}

namespace kr_go_sido_approval_adapter_out_client {
    class ApplicationStatusUpdateAdapter {
        <<Adapter>>
        -InternalApiClient client
        +updateStatus(String, String) void
    }
}

%% Relationships
ApprovalController --> SubmitApprovalUseCase
ApprovalController --> ProcessApprovalStepUseCase

ApprovalWorkflowService ..|> SubmitApprovalUseCase
ApprovalWorkflowService ..|> ProcessApprovalStepUseCase

ApprovalWorkflowService --> ApprovalRequest : manages
ApprovalWorkflowService --> SaveApprovalRequestPort
ApprovalWorkflowService --> UpdateApplicationStatusPort
ApprovalWorkflowService --> ApprovalStateMachineService

ApprovalPersistenceAdapter ..|> SaveApprovalRequestPort
ApplicationStatusUpdateAdapter ..|> UpdateApplicationStatusPort
ApprovalRequest "1" *-- "many" ApprovalStep

class ApprovalRequest:::protagonist
class ApprovalStep:::neighbor
class ApprovalWorkflowService:::neighbor
class ApprovalStateMachineService:::neighbor
class SaveApprovalRequestPort:::neighbor
class ApprovalPersistenceAdapter:::neighbor
class ApprovalController:::neighbor
```

---

### 주요 클래스 및 역할 정의

| 패키지 (Package) | 클래스 (Class) | 역할 및 설명 |
|:---|:---|:---|
| `adapter.in.web` | **ApprovalController** | 결재 상신 및 승인/반려 요청을 처리하는 웹 인바운드 어댑터 |
| `application.port.in` | **SubmitApprovalUseCase** | 결재 상신 처리를 정의한 인바운드 포트 |
| `application.port.in` | **ProcessApprovalStepUseCase** | 결재 단계별 승인/반려 처리를 정의한 인바운드 포트 |
| `application.service` | **ApprovalWorkflowService** | 결재 워크플로우 전반을 관리하고 State Machine을 통해 상태 전이를 조정하는 애플리케이션 서비스 |
| `application.service` | **ApprovalStateMachineService** | Spring Statemachine을 추상화하여 실제 상태 전이 검증 및 이벤트를 처리하는 서비스 |
| `domain.model` | **ApprovalRequest** | 결재 요청 정보 및 결재선(Line)을 관리하는 Aggregate Root (도메인 핵심) |
| `domain.model` | **ApprovalStep** | 개별 결재 단계의 상태와 결재자 정보를 담은 Value Object |
| `application.port.out` | **SaveApprovalRequestPort** | 결재 정보를 영속화하기 위한 아웃바운드 포트 |
| `application.port.out` | **UpdateApplicationStatusPort** | 결재 승인/반려 결과에 따라 타 서비스의 상태를 동기화하기 위한 아웃바운드 포트 |
| `adapter.out.persistence` | **ApprovalPersistenceAdapter** | JPA를 사용하여 DB에 결재 정보를 영속화하는 아웃바운드 어댑터 |
| `adapter.out.client` | **ApplicationStatusUpdateAdapter** | 신청 서비스(application-service) API를 호출하여 상태를 업데이트하는 아웃바운드 어댑터 |
