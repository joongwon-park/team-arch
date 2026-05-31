# [Hexagonal] Common Architecture Structure Class Diagram

> 모든 서비스에 공통으로 적용되는 헥사고날 아키텍처(Ports and Adapters)의 표준 구조를 보여준다. 각 서비스는 이 구조를 기반으로 비즈니스 로직을 구현한다.

```mermaid
classDiagram

classDef protagonist fill:#FFF4B8,stroke:#C9A227,color:#000000,stroke-width:2px;
classDef neighbor fill:#F3F4F6,stroke:#9CA3AF,color:#000000,stroke-width:1px;
classDef datastore fill:#DBEAFE,stroke:#2563EB,color:#000000,stroke-width:1px;
classDef external fill:#EDE9FE,stroke:#7C3AED,color:#000000,stroke-width:1px;

namespace kr_go_sido_service_adapter_in_web {
    class GenericController {
        <<Controller>>
        -GenericUseCase useCase
        +handleRequest(Request) Response
    }
}

namespace kr_go_sido_service_application_port_in {
    class GenericUseCase {
        <<interface>>
        +executeTask(Command) Result
    }
}

namespace kr_go_sido_service_application_service {
    class GenericApplicationService {
        <<Service>>
        -GenericPersistencePort persistencePort
        -GenericEventPort eventPort
        +executeTask(Command) Result
    }
}

namespace kr_go_sido_service_domain_model {
    class GenericAggregate {
        <<Aggregate Root>>
        -Id id
        -Status status
        +businessMethod() void
    }
}

namespace kr_go_sido_service_application_port_out {
    class GenericPersistencePort {
        <<interface>>
        +save(GenericAggregate) GenericAggregate
        +findById(Id) GenericAggregate
    }
    class GenericEventPort {
        <<interface>>
        +publish(DomainEvent) void
    }
}

namespace kr_go_sido_service_adapter_out_persistence {
    class GenericPersistenceAdapter {
        <<Adapter>>
        -JpaRepository repository
        -EntityMapper mapper
        +save(GenericAggregate) GenericAggregate
    }
}

namespace kr_go_sido_service_adapter_out_messaging {
    class GenericEventPublisherAdapter {
        <<Adapter>>
        -MessageTemplate template
        +publish(DomainEvent) void
    }
}

%% Relationships
GenericController --> GenericUseCase : invokes
GenericApplicationService ..|> GenericUseCase : implements
GenericApplicationService --> GenericAggregate : manages
GenericApplicationService --> GenericPersistencePort : uses
GenericApplicationService --> GenericEventPort : uses

GenericPersistenceAdapter ..|> GenericPersistencePort : implements
GenericEventPublisherAdapter ..|> GenericEventPort : implements

class GenericAggregate:::protagonist
class GenericUseCase:::neighbor
class GenericApplicationService:::neighbor
class GenericPersistencePort:::neighbor
class GenericPersistenceAdapter:::neighbor
class GenericController:::neighbor
```

---

### 레이어별 역할 및 책임 (Responsibilities)

| 레이어 (Layer) | 역할 (Role) | 책임 및 설명 |
|:---|:---|:---|
| `adapter.in.web` | **Inbound Adapter** | 외부(HTTP/REST) 요청을 받아 명령(Command)으로 변환하여 유스케이스를 호출 |
| `application.port.in` | **Inbound Port** | 외부에서 도메인 내부로 진입할 수 있는 유스케이스 인터페이스 정의 (API) |
| `application.service` | **Application Service** | 비즈니스 유스케이스를 오케스트레이션하고, 도메인 모델과 아웃바운드 포트를 조정 |
| `domain.model` | **Domain Model** | 핵심 비즈니스 로직과 상태 전이를 담당하는 순수 도메인 객체 (엔티티/값 객체) |
| `application.port.out` | **Outbound Port** | 도메인 로직이 외부 시스템(DB, 메시지 등)에 의존하는 동작을 정의한 인터페이스 (SPI) |
| `adapter.out.persistence` | **Outbound Adapter** | JPA를 사용하여 도메인 모델을 영속화하거나 DB에서 데이터를 조회 |
| `adapter.out.messaging` | **Outbound Adapter** | Kafka 등을 통해 다른 마이크로서비스로 도메인 이벤트를 발행 |
