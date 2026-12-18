
# UML Diagrams

### `{Software Documentation — Dev Studio}`

## 1. Overview

Este documento estabelece os padrões de modelagem
visual dos sistemas desenvolvidos pela Dev Studio.

A organização utiliza UML e outras representações
visuais para documentar estrutura, comportamento,
arquitetura e processos.

## 2. Objectives

- Facilitar a compreensão dos sistemas.
- Representar regras e fluxos de negócio.
- Documentar relacionamentos.
- Apoiar a análise de requisitos.
- Comunicar decisões arquiteturais.
- Reduzir ambiguidades.
- Facilitar manutenção e evolução.

## 3. Modeling Principles

Diagramas devem possuir:

- Clear purpose.
- Defined scope.
- Consistent notation.
- Appropriate abstraction.
- Readable labels.
- Relevant relationships.
- Traceability.
- Updated information.

Evitar diagramas excessivamente complexos.

## 4. Modeling Tools

| Tool | Purpose |
|------|---------|
| Mermaid | Diagramas versionados em Markdown. |
| PlantUML | Modelagem com notação UML mais completa. |
| Draw.io | Diagramas visuais personalizados. |
| GitHub | Visualização e versionamento. |

Mermaid deve ser priorizado quando
sua representação for suficiente.

## 5. UML Classification

### Structural Diagrams

- Class Diagram.
- Component Diagram.
- Package Diagram.
- Deployment Diagram.
- Object Diagram.

### Behavioral Diagrams

- Use Case Diagram.
- Activity Diagram.
- State Machine Diagram.

### Interaction Diagrams

- Sequence Diagram.
- Communication Diagram.
- Timing Diagram.
- Interaction Overview Diagram.

Utilizar apenas os diagramas relevantes
para o contexto do produto.

## 6. Diagram Selection

| Diagram | Purpose |
|---------|---------|
| Use Case | Identificar atores e funcionalidades. |
| Class | Representar estrutura do domínio. |
| Sequence | Representar interações ordenadas. |
| Activity | Representar processos e decisões. |
| State Machine | Representar estados e transições. |
| Component | Representar componentes e interfaces. |
| Deployment | Representar infraestrutura e execução. |
| ERD | Representar entidades e relacionamentos de dados. |

ERD não é um diagrama UML.

## 7. Use Case Diagram

Diagramas de casos de uso representam
interações entre atores e funcionalidades.

Utilizar PlantUML para a notação formal.

```plantuml
@startuml

left to right direction

actor Traveler

rectangle FareRadar {
    usecase "Search flights" as UC1
    usecase "View price history" as UC2
    usecase "Configure price alert" as UC3
}

Traveler --> UC1
Traveler --> UC2
Traveler --> UC3

@enduml
```

Casos de uso devem possuir relação
com requisitos funcionais.

## 8. Class Diagram

Representa classes, atributos,
operações e relacionamentos.

```mermaid
classDiagram
    class FlightRoute {
        -String origin
        -String destination
        +validate() void
    }

    class PriceRecord {
        -int amountInCents
        -String currency
        -Date recordedAt
        +getAmount() int
    }

    class PriceHistory {
        +addRecord(record) void
        +getRecords() PriceRecord[]
    }

    FlightRoute "1" --> "0..1" PriceHistory
    PriceHistory "1" --> "0..*" PriceRecord
```

O modelo é conceitual e não representa
uma implementação definitiva do FareRadar.

## 9. UML Visibility

| Symbol | Visibility |
|--------|------------|
| + | Public |
| - | Private |
| # | Protected |
| ~ | Package |

Utilizar visibilidade quando relevante
para o objetivo do diagrama.

## 10. Class Relationships

| Relationship | Meaning |
|--------------|---------|
| Association | Relacionamento entre elementos. |
| Aggregation | Relação todo-parte compartilhada. |
| Composition | Relação todo-parte com propriedade forte. |
| Generalization | Relação de especialização. |
| Realization | Implementação de um contrato. |
| Dependency | Dependência entre elementos. |

Não utilizar composição ou herança
sem justificativa no modelo.

## 11. Multiplicity

| Multiplicity | Meaning |
|--------------|---------|
| 1 | Exatamente um. |
| 0..1 | Zero ou um. |
| 0..* | Zero ou muitos. |
| 1..* | Um ou muitos. |

Multiplicidades devem refletir
as regras reais do domínio.

## 12. Sequence Diagram

Representa interações ordenadas
entre participantes.

```mermaid
sequenceDiagram
    actor User
    participant UI as Frontend
    participant API as REST API
    participant UC as SearchPricesUseCase
    participant DB as PriceRepository

    User->>UI: Search flight route
    UI->>API: GET /api/v1/prices
    API->>UC: Execute search
    UC->>DB: Find prices
    DB-->>UC: Price records
    UC-->>API: Search result

    alt Prices available
        API-->>UI: 200 OK
        UI-->>User: Display prices
    else No prices available
        API-->>UI: 200 OK with empty data
        UI-->>User: Display empty state
    end
```

Documentar fluxos alternativos
quando relevantes.

## 13. Activity Diagram

Representa atividades, decisões
e fluxos de execução.

Mermaid flowcharts podem representar
fluxos de atividade simplificados.

```mermaid
flowchart TD
    A([Start]) --> B[Select flight route]
    B --> C[Validate route]
    C --> D{Valid route?}
    D -->|No| E[Display validation error]
    E --> B
    D -->|Yes| F[Retrieve price records]
    F --> G{Records available?}
    G -->|Yes| H[Display prices]
    G -->|No| I[Display empty state]
    H --> J([End])
    I --> J
```

Para notação UML formal de atividades,
utilizar PlantUML ou ferramenta equivalente.

## 14. State Machine Diagram

Representa estados e transições
de entidades com ciclo de vida definido.

### Tasker Example

```mermaid
stateDiagram-v2
    [*] --> Open
    Open --> Assigned
    Assigned --> InProgress
    InProgress --> Waiting
    Waiting --> InProgress
    InProgress --> Resolved
    Resolved --> Closed
    Resolved --> InProgress: Reopened
    Closed --> [*]
```

Transições devem respeitar
as regras de negócio do produto.

## 15. Component Diagram

Representa componentes,
interfaces e dependências.

```plantuml
@startuml

component "React Frontend" as UI
component "REST API" as API
component "Application Services" as APP
component "Persistence Adapter" as INFRA
database "PostgreSQL" as DB

UI --> API : HTTPS
API --> APP
APP --> INFRA
INFRA --> DB

@enduml
```

O diagrama representa interações
entre componentes em execução.

Dependências de código devem respeitar
a arquitetura definida pelo produto.

## 16. Deployment Diagram

Representa ambientes,
nós computacionais e artefatos.

```plantuml
@startuml

node "Client Device" {
    artifact "Web Browser"
}

node "Application Host" {
    node "Docker" {
        artifact "Frontend Container"
        artifact "Backend Container"
    }
}

node "Database Host" {
    database "PostgreSQL"
}

"Web Browser" --> "Frontend Container"
"Web Browser" --> "Backend Container" : HTTPS
"Backend Container" --> "PostgreSQL"

@enduml
```

A topologia deve representar
a infraestrutura real ou planejada,
devidamente identificada.

## 17. Entity Relationship Diagram

ERD representa estruturas de dados.

```mermaid
erDiagram
    FLIGHT_ROUTE ||--o{ PRICE_RECORD : contains

    FLIGHT_ROUTE {
        uuid id PK
        string origin
        string destination
    }

    PRICE_RECORD {
        uuid id PK
        uuid route_id FK
        int amount_in_cents
        string currency
        datetime recorded_at
    }
```

O modelo deve permanecer consistente
com migrations e regras de integridade.

## 18. C4 Architecture Model

O modelo C4 pode complementar
a documentação arquitetural.

| Level | Purpose |
|-------|---------|
| System Context | Sistema e ambiente externo. |
| Container | Aplicações e serviços executáveis. |
| Component | Componentes internos. |
| Code | Estruturas detalhadas de implementação. |

C4 não é uma classificação de diagramas UML.

## 19. System Context Example

```mermaid
flowchart LR
    U[Traveler] --> F[FareRadar]
    F --> P[Flight Data Provider]
    F --> N[Notification Provider]
```

O contexto deve identificar
limites e integrações relevantes.

## 20. Process Modeling

Processos de negócio podem utilizar:

- UML Activity Diagrams.
- BPMN.
- Simplified flowcharts.

BPMN deve ser utilizado quando
a representação formal de processos
for necessária.

Não confundir BPMN com UML.

## 21. Diagram Naming

Recommended format:

```text
<diagram-type>-<domain-or-feature>.<extension>
```

Examples:

```text
use-case-flight-search.puml
class-price-domain.md
sequence-flight-search.md
activity-price-analysis.md
state-support-ticket.md
deployment-production.puml
erd-financial-transactions.md
```

## 22. Diagram Organization

```text
docs/
└── diagrams/
    ├── README.md
    ├── use-cases/
    ├── classes/
    ├── sequences/
    ├── activities/
    ├── states/
    ├── components/
    ├── deployment/
    └── database/
```

Imagens exportadas podem ser armazenadas
em `assets/diagrams/`.

Manter os arquivos-fonte versionados.

## 23. Diagram Metadata

Cada diagrama relevante deve identificar:

- Title.
- Purpose.
- Scope.
- Related requirements.
- Related components.
- Status.
- Last relevant revision.

## 24. Requirements Traceability

Example:

| Diagram | Related Requirements |
|---------|----------------------|
| Use Case - Flight Search | FR-001, FR-002 |
| Sequence - Flight Search | FR-001, BR-001 |
| Class - Price Domain | FR-003, BR-002 |
| ERD - Price Records | FR-003, BR-003 |

## 25. Diagram Versioning

Diagramas devem acompanhar
as alterações do código e dos requisitos.

Alterações relevantes devem ser incluídas
no Pull Request correspondente.

Não manter diagramas desatualizados
como representação oficial do sistema.

## 26. Rendering and Export

- Validar diagramas Mermaid no GitHub.
- Validar arquivos PlantUML antes da publicação.
- Exportar SVG ou PNG quando necessário.
- Manter os arquivos editáveis.
- Garantir legibilidade em diferentes temas.
- Evitar exposição de informações sensíveis.

Blocos PlantUML não devem depender
de renderização nativa do GitHub.

## 27. Diagram Quality Checklist

- [ ] Purpose defined.
- [ ] Correct notation.
- [ ] Consistent terminology.
- [ ] Relevant relationships.
- [ ] Readable layout.
- [ ] Requirements referenced.
- [ ] Source file versioned.
- [ ] Diagram rendering validated.
- [ ] Architecture consistency verified.
- [ ] No sensitive information.

## 28. Anti-patterns

Evitar:

- Diagramas sem objetivo.
- Diagramas excessivamente detalhados.
- Notações inconsistentes.
- Relacionamentos incorretos.
- Diagramas incompatíveis com o código.
- Arquivos exclusivamente rasterizados.
- Modelagem de funcionalidades inexistentes
  sem identificação como proposta.

## 29. Related Documents

- [Requirements](./requirements.md)
- [Clean Architecture](../architecture/clean-architecture.md)
- [Database Design](../architecture/database-design.md)
- [Backend Architecture](../architecture/backend-architecture.md)
- [Architecture Decision Records](./architecture-decision-records.md)

## 30. References

- [OMG UML](https://www.omg.org/spec/UML/)
- [Mermaid](https://mermaid.js.org/)
- [PlantUML](https://plantuml.com/)
- [Draw.io](https://www.drawio.com/)
- [C4 Model](https://c4model.com/)

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026