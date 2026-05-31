# [L4] approval-service Class Diagram

> approval-service (심사 결재)의 핵심 클래스 구조를 보여준다. 주인공은 결재 요청 Aggregate Root다.

| 항목 | 설명 |
|---|---|
| 주인공 | ApprovalRequest |
| 역할 | 결재선 순차 처리와 상태 전이를 관리하는 Aggregate Root다. |
| 상세화 | Spring Statemachine과의 연계 및 헥사고날 구조를 표현한다. |

```mermaid
classDiagram

classDef protagonist fill:#FFF4B8,stroke:#C9A227,color:#000000,stroke-width:2px;
classDef neighbor fill:#F3F4F6,stroke:#9CA3AF,color:#000000,stroke-width:1px;
classDef datastore fill:#DBEAFE,stroke:#2563EB,color:#000000,stroke-width:1px;
classDef external fill:#EDE9FE,stroke:#7C3AED,color:#000000,stroke-width:1px;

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

namespace kr_go_sido_approval_application_service {
    class ApprovalWorkflowService {
        <<Service>>
        -LoadApprovalRequestPort loadPort
        -SaveApprovalRequestPort savePort
        -ApprovalStateMachineService stateMachineService
        +submitApproval(SubmitApprovalCommand) String
        +approveStep(ApproveStepCommand) void
    }

    class ApprovalStateMachineService {
        <<Service>>
        +sendEvent(ApprovalRequestId, ApprovalEvent) void
    }
}

namespace kr_go_sido_approval_application_port_out {
    class SaveApprovalRequestPort {
        <<interface>>
        +save(ApprovalRequest) ApprovalRequest
    }
}

namespace kr_go_sido_approval_adapter_out_persistence {
    class ApprovalPersistenceAdapter {
        <<Adapter>>
        -ApprovalRequestJpaRepository repository
        +save(ApprovalRequest) ApprovalRequest
    }
}

namespace kr_go_sido_approval_adapter_in_web {
    class ApprovalController {
        <<Controller>>
        -SubmitApprovalUseCase submitUseCase
        -ProcessApprovalStepUseCase processUseCase
    }
}

ApprovalRequest "1" *-- "many" ApprovalStep
ApprovalWorkflowService --> SaveApprovalRequestPort
ApprovalWorkflowService --> ApprovalStateMachineService
ApprovalPersistenceAdapter ..|> SaveApprovalRequestPort
ApprovalWorkflowService --> ApprovalRequest : manages
ApprovalController --> ApprovalWorkflowService

class ApprovalRequest:::protagonist
class ApprovalStep:::neighbor
class ApprovalWorkflowService:::neighbor
class ApprovalStateMachineService:::neighbor
class SaveApprovalRequestPort:::neighbor
class ApprovalPersistenceAdapter:::neighbor
class ApprovalController:::neighbor
```
