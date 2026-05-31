# [Full] approval-service Class Diagram

> approval-service (심사 결재)의 전체 클래스 구조를 보여준다. 모든 패키지와 클래스 간의 관계를 포함한다.

```mermaid
classDiagram

namespace kr_go_sido_approval_domain {
    class ApprovalRequest { <<Aggregate Root>> }
    class ApprovalStep { <<Value Object>> }
    class ApprovalState { <<enumeration>> }
    class StepStatus { <<enumeration>> }
    class ApprovalEvent { <<enumeration>> }
    class ApprovalRequestId { <<Value Object>> }
    class ApprovalSubmittedEvent { <<Domain Event>> }
    class ApprovalRejectedEvent { <<Domain Event>> }
    class ApprovalCompletedEvent { <<Domain Event>> }
    class ApprovalDomainException { <<Exception>> }
    class ApprovalErrorCode { <<enumeration>> }
}

namespace kr_go_sido_approval_application_port_in {
    class SubmitApprovalUseCase { <<interface>> }
    class ProcessApprovalStepUseCase { <<interface>> }
    class WithdrawApprovalUseCase { <<interface>> }
    class GetApprovalStatusQuery { <<interface>> }
    class SubmitApprovalCommand { <<Command>> }
    class ApproveStepCommand { <<Command>> }
    class RejectStepCommand { <<Command>> }
}

namespace kr_go_sido_approval_application_service {
    class ApprovalWorkflowService { <<Service>> }
    class ApprovalStateMachineService { <<Service>> }
}

namespace kr_go_sido_approval_application_port_out {
    class SaveApprovalRequestPort { <<interface>> }
    class LoadApprovalRequestPort { <<interface>> }
    class PublishApprovalEventPort { <<interface>> }
    class UpdateApplicationStatusPort { <<interface>> }
}

namespace kr_go_sido_approval_adapter_in_web {
    class ApprovalController { <<Controller>> }
    class SubmitApprovalRequest { <<DTO>> }
    class ApproveStepRequest { <<DTO>> }
    class RejectStepRequest { <<DTO>> }
    class ApprovalStatusResponse { <<DTO>> }
}

namespace kr_go_sido_approval_adapter_in_messaging {
    class ApprovalEventConsumer { <<Consumer>> }
}

namespace kr_go_sido_approval_adapter_out_persistence {
    class ApprovalPersistenceAdapter { <<Adapter>> }
    class ApprovalRequestJpaEntity { <<Entity>> }
    class ApprovalStepJpaEntity { <<Entity>> }
    class ApprovalRequestJpaRepository { <<interface>> }
    class ApprovalMapper { <<Component>> }
    class ApprovalStateMachineRepository { <<interface>> }
    class ApprovalStateMachineEntity { <<Entity>> }
}

namespace kr_go_sido_approval_adapter_out_outbox {
    class OutboxRelayService { <<Service>> }
    class ApprovalOutboxRepository { <<interface>> }
    class ApprovalOutboxEntity { <<Entity>> }
}

namespace kr_go_sido_approval_adapter_out_inbox {
    class InboxProcessorService { <<Service>> }
    class InboxEventRepository { <<interface>> }
    class InboxEventEntity { <<Entity>> }
}

namespace kr_go_sido_approval_adapter_out_messaging {
    class ApprovalKafkaEventPublisher { <<Adapter>> }
}

namespace kr_go_sido_approval_adapter_out_client {
    class ApplicationStatusUpdateAdapter { <<Adapter>> }
}

namespace kr_go_sido_approval_config {
    class ApprovalStateMachineConfig
    class BulkheadConfig
    class SecurityConfig
}

%% Relationships
ApprovalWorkflowService ..|> SubmitApprovalUseCase
ApprovalWorkflowService ..|> ProcessApprovalStepUseCase
ApprovalWorkflowService ..|> WithdrawApprovalUseCase

ApprovalWorkflowService --> SaveApprovalRequestPort
ApprovalWorkflowService --> LoadApprovalRequestPort
ApprovalWorkflowService --> PublishApprovalEventPort
ApprovalWorkflowService --> UpdateApplicationStatusPort
ApprovalWorkflowService --> ApprovalStateMachineService

ApprovalPersistenceAdapter ..|> SaveApprovalRequestPort
ApprovalPersistenceAdapter ..|> LoadApprovalRequestPort
ApprovalKafkaEventPublisher ..|> PublishApprovalEventPort
ApplicationStatusUpdateAdapter ..|> UpdateApplicationStatusPort

ApprovalController --> SubmitApprovalUseCase
ApprovalController --> ProcessApprovalStepUseCase
ApprovalController --> GetApprovalStatusQuery

ApprovalPersistenceAdapter --> ApprovalRequestJpaRepository
ApprovalPersistenceAdapter --> ApprovalMapper
ApprovalMapper --> ApprovalRequest
ApprovalMapper --> ApprovalRequestJpaEntity
ApprovalRequest "1" *-- "many" ApprovalStep

ApprovalStateMachineService --> ApprovalStateMachineRepository
```
