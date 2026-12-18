
# {{PRODUCT_NAME}} — Software Architecture

### `{Software Architecture — Dev Studio}`

<!--
Replace all placeholders with actual project information.

This template combines:
- C4 Model
- Clean Architecture
- SOLID Principles
- UML
- Architecture Decision Records

Adapt diagrams to the implemented architecture.
Remove sections that do not apply.

Distinguish planned architecture from implemented architecture.
Do not claim architectural compliance without evidence.
-->

## 1. Document Information

| Field | Information |
|-------|-------------|
| Product | {{PRODUCT_NAME}} |
| Document ID | ARCH-001 |
| Version | {{DOCUMENT_VERSION}} |
| Author | {{AUTHOR}} |
| Reviewer | {{REVIEWER_OR_NA}} |
| Created At | {{YYYY-MM-DD}} |
| Last Updated | {{YYYY-MM-DD}} |
| Status | Draft |
| Architecture Baseline | {{TAG_OR_COMMIT_SHA}} |

## 2. Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1.0 | {{YYYY-MM-DD}} | {{AUTHOR}} | Initial architecture draft |

## 3. Introduction

### 3.1 Purpose

{{DOCUMENT_PURPOSE}}

### 3.2 Product Overview

{{PRODUCT_DESCRIPTION}}

### 3.3 Architectural Scope

{{ARCHITECTURAL_SCOPE}}

### 3.4 Intended Audience

- Software Developers
- Software Architects
- Requirements Analysts
- Quality Assurance
- DevOps Engineers
- Technical Stakeholders

### 3.5 Related Documents

| Document | Reference |
|----------|-----------|
| Product Vision | {{PRODUCT_VISION_PATH}} |
| Requirements Specification | {{REQUIREMENTS_PATH}} |
| Database Design | {{DATABASE_DESIGN_PATH}} |
| OpenAPI Specification | {{OPENAPI_PATH}} |
| Architecture Decision Records | {{ADR_PATH}} |
| Traceability Matrix | {{TRACEABILITY_MATRIX_PATH}} |

## 4. Architectural Goals

- Separation of Concerns
- Maintainability
- Testability
- Security
- Reliability
- Scalability
- Modularity
- Accessibility
- Observability
- Extensibility

### 4.1 Quality Attribute Scenarios

| ID | Attribute | Stimulus | Environment | Expected Response | Measure |
|----|-----------|----------|-------------|-------------------|---------|
| NFR-{{NUMBER}} | Performance | {{STIMULUS}} | {{ENVIRONMENT}} | {{RESPONSE}} | {{TARGET}} |
| NFR-{{NUMBER}} | Security | {{STIMULUS}} | {{ENVIRONMENT}} | {{RESPONSE}} | {{TARGET}} |
| NFR-{{NUMBER}} | Reliability | {{STIMULUS}} | {{ENVIRONMENT}} | {{RESPONSE}} | {{TARGET}} |
| NFR-{{NUMBER}} | Maintainability | {{STIMULUS}} | {{ENVIRONMENT}} | {{RESPONSE}} | {{TARGET}} |

## 5. Architectural Drivers

### 5.1 Functional Requirements

| Requirement | Description | Architectural Impact |
|-------------|-------------|----------------------|
| FR-{{NUMBER}} | {{DESCRIPTION}} | {{IMPACT}} |

### 5.2 Non-functional Requirements

| Requirement | Quality Attribute | Architectural Impact |
|-------------|-------------------|----------------------|
| NFR-{{NUMBER}} | {{ATTRIBUTE}} | {{IMPACT}} |

### 5.3 Business Constraints

- {{BUSINESS_CONSTRAINT}}

### 5.4 Technical Constraints

- {{TECHNICAL_CONSTRAINT}}

### 5.5 Assumptions

| ID | Assumption | Validation Status |
|----|------------|-------------------|
| ASM-001 | {{ASSUMPTION}} | Pending |

## 6. Architecture Overview

### 6.1 Architectural Style

| Field | Decision |
|-------|----------|
| Primary Architecture | {{ARCHITECTURAL_STYLE}} |
| Backend Organization | {{BACKEND_STYLE}} |
| Frontend Organization | {{FRONTEND_STYLE}} |
| Communication Style | {{COMMUNICATION_STYLE}} |
| Data Persistence | {{PERSISTENCE_STYLE}} |
| Deployment Strategy | {{DEPLOYMENT_STYLE}} |

### 6.2 Architecture Rationale

{{ARCHITECTURE_RATIONALE}}

### 6.3 Architectural Principles

- Clean Architecture
- Clean Code
- SOLID
- Object Calisthenics
- Dependency Inversion
- Separation of Concerns
- High Cohesion
- Low Coupling
- YAGNI
- KISS
- DRY

<!--
Retain only principles adopted by the project.
Document relevant exceptions and trade-offs.
-->

## 7. C4 Model — Level 1: System Context

### 7.1 System Description

{{SYSTEM_CONTEXT_DESCRIPTION}}

### 7.2 Actors

| Actor | Type | Responsibility |
|-------|------|----------------|
| End User | Person | {{RESPONSIBILITY}} |
| Administrator | Person | {{RESPONSIBILITY}} |
| {{EXTERNAL_SYSTEM}} | External System | {{RESPONSIBILITY}} |

### 7.3 System Context Diagram

```mermaid
flowchart LR
    User["End User<br/>Person"]
    Admin["Administrator<br/>Person"]
    System["{{PRODUCT_NAME}}<br/>Software System"]
    External["External Service<br/>Software System"]

    User -->|Uses| System
    Admin -->|Manages| System
    System -->|Exchanges data| External
```

### 7.4 System Boundaries

#### In Scope

- {{IN_SCOPE_COMPONENT}}

#### Out of Scope

- {{OUT_OF_SCOPE_COMPONENT}}

### 7.5 External Dependencies

| System | Purpose | Protocol | Criticality |
|--------|---------|----------|-------------|
| {{SYSTEM}} | {{PURPOSE}} | HTTPS | {{CRITICALITY}} |

## 8. C4 Model — Level 2: Containers

<!--
In the C4 Model, a container is an independently
running application or data store.

It does not necessarily represent a Docker container.
-->

### 8.1 Container Diagram

```mermaid
flowchart LR
    User["User"]

    subgraph System["{{PRODUCT_NAME}}"]
        Frontend["Web Application<br/>React + TypeScript"]
        Backend["REST API<br/>Node.js + TypeScript"]
        Database[("Database<br/>PostgreSQL")]
    end

    External["External API"]

    User -->|Uses via browser| Frontend
    Frontend -->|HTTPS / JSON| Backend
    Backend -->|SQL / TLS| Database
    Backend -->|HTTPS / JSON| External
```

### 8.2 Container Catalog

| ID | Container | Technology | Responsibility |
|----|-----------|------------|----------------|
| CNT-001 | Frontend | {{TECHNOLOGY}} | User interface |
| CNT-002 | Backend | {{TECHNOLOGY}} | Business operations |
| CNT-003 | Database | {{TECHNOLOGY}} | Data persistence |

### 8.3 Communication

| Source | Destination | Protocol | Authentication |
|--------|-------------|----------|----------------|
| Frontend | Backend | HTTPS / JSON | {{AUTH_METHOD}} |
| Backend | Database | {{PROTOCOL}} | {{AUTH_METHOD}} |
| Backend | External API | HTTPS | {{AUTH_METHOD}} |

## 9. C4 Model — Level 3: Components

### 9.1 Frontend Component Diagram

```mermaid
flowchart TD
    Router["Application Router"]
    Pages["Pages"]
    Features["Feature Modules"]
    Components["Shared Components"]
    Hooks["Custom Hooks"]
    Services["API Services"]
    State["State Management"]
    API["Backend API"]

    Router --> Pages
    Pages --> Features
    Features --> Components
    Features --> Hooks
    Features --> State
    Hooks --> Services
    Services --> API
```

### 9.2 Backend Component Diagram

```mermaid
flowchart TD
    Routes["HTTP Routes"]
    Middleware["Middleware"]
    Controllers["Controllers"]
    UseCases["Application Use Cases"]
    Entities["Domain Entities"]
    Ports["Repository Interfaces"]
    Repositories["Repository Implementations"]
    Database[("Database")]
    Providers["External Service Adapters"]

    Routes --> Middleware
    Middleware --> Controllers
    Controllers --> UseCases
    UseCases --> Entities
    UseCases --> Ports
    Repositories -. Implements .-> Ports
    Repositories --> Database
    Providers -. Implements application ports .-> Ports
```

### 9.3 Component Catalog

| ID | Component | Layer | Responsibility |
|----|-----------|-------|----------------|
| CMP-001 | {{COMPONENT}} | {{LAYER}} | {{RESPONSIBILITY}} |
| CMP-002 | {{COMPONENT}} | {{LAYER}} | {{RESPONSIBILITY}} |

## 10. C4 Model — Level 4: Code

<!--
Optional section.

Use class diagrams only for complex or
architecturally significant components.
-->

### 10.1 Class Diagram

```mermaid
classDiagram
    class ResourceController {
        +handle(request)
    }

    class CreateResourceUseCase {
        -repository
        +execute(input)
    }

    class Resource {
        -id
        -name
        +rename(name)
    }

    class ResourceRepository {
        <<interface>>
        +save(resource)
        +findById(id)
    }

    class DatabaseResourceRepository {
        +save(resource)
        +findById(id)
    }

    ResourceController --> CreateResourceUseCase
    CreateResourceUseCase --> Resource
    CreateResourceUseCase --> ResourceRepository
    DatabaseResourceRepository ..|> ResourceRepository
```

### 10.2 Component Responsibilities

| Class or Interface | Responsibility |
|--------------------|----------------|
| ResourceController | Translate HTTP input and output |
| CreateResourceUseCase | Coordinate application behavior |
| Resource | Encapsulate domain rules |
| ResourceRepository | Define persistence contract |
| DatabaseResourceRepository | Implement persistence contract |

## 11. Clean Architecture

### 11.1 Architectural Layers

| Layer | Responsibility |
|-------|----------------|
| Domain | Entities, value objects and business rules |
| Application | Use cases, ports and orchestration |
| Infrastructure | Persistence and external integrations |
| Presentation | HTTP controllers and interface adapters |
| Main | Dependency composition and startup |

### 11.2 Dependency Rule

```mermaid
flowchart TD
    Main["Main / Composition Root"]
    Presentation["Presentation"]
    Infrastructure["Infrastructure"]
    Application["Application"]
    Domain["Domain"]

    Main --> Presentation
    Main --> Infrastructure
    Main --> Application

    Presentation --> Application
    Infrastructure --> Application
    Infrastructure --> Domain
    Application --> Domain
```

Dependencies must point toward inner layers.

The domain must not depend on:

- HTTP frameworks
- Database drivers
- ORM implementations
- External APIs
- User interface frameworks
- Infrastructure configuration

### 11.3 Dependency Injection

{{DEPENDENCY_INJECTION_STRATEGY}}

### 11.4 Design Patterns

| Pattern | Application | Justification |
|---------|-------------|---------------|
| Repository | {{APPLICATION}} | {{JUSTIFICATION}} |
| Adapter | {{APPLICATION}} | {{JUSTIFICATION}} |
| Factory | {{APPLICATION}} | {{JUSTIFICATION}} |
| {{PATTERN}} | {{APPLICATION}} | {{JUSTIFICATION}} |

<!--
Remove patterns that are not actually used.
-->

## 12. Frontend Architecture

### 12.1 Technology Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| {{FRAMEWORK}} | {{VERSION}} | User interface |
| {{LANGUAGE}} | {{VERSION}} | Application development |
| {{BUILD_TOOL}} | {{VERSION}} | Build and development |
| {{STYLING_LIBRARY}} | {{VERSION}} | Styling |
| {{ROUTING_LIBRARY}} | {{VERSION}} | Navigation |
| {{SERVER_STATE_LIBRARY}} | {{VERSION}} | Server state |
| {{FORM_LIBRARY}} | {{VERSION}} | Form management |
| {{VALIDATION_LIBRARY}} | {{VERSION}} | Data validation |

### 12.2 Directory Structure

```text
frontend/
├── public/
├── src/
│   ├── app/
│   │   ├── providers/
│   │   └── routes/
│   ├── assets/
│   ├── features/
│   │   └── {{FEATURE_NAME}}/
│   │       ├── components/
│   │       ├── hooks/
│   │       ├── services/
│   │       ├── schemas/
│   │       └── types/
│   ├── pages/
│   ├── shared/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── styles/
│   │   └── utils/
│   └── main.tsx
├── tests/
├── package.json
└── vite.config.ts
```

### 12.3 Routing

| Route | Page | Access | Requirement |
|-------|------|--------|-------------|
| / | {{PAGE}} | Public | FR-{{NUMBER}} |
| /login | Login | Public | FR-{{NUMBER}} |
| /dashboard | Dashboard | Authenticated | FR-{{NUMBER}} |
| {{ROUTE}} | {{PAGE}} | {{ACCESS}} | FR-{{NUMBER}} |

### 12.4 State Management

| State Type | Strategy | Examples |
|------------|----------|----------|
| Local State | {{STRATEGY}} | Component interaction |
| Server State | {{STRATEGY}} | API data and cache |
| Global State | {{STRATEGY}} | Shared application state |
| URL State | {{STRATEGY}} | Filters and pagination |
| Form State | {{STRATEGY}} | Form values and validation |

### 12.5 Design System

- Color palette: {{REFERENCE}}
- Typography: {{REFERENCE}}
- Spacing scale: {{REFERENCE}}
- Component library: {{REFERENCE}}
- Theme management: {{STRATEGY}}
- Responsive breakpoints: {{REFERENCE}}

### 12.6 Accessibility

| Requirement | Target | Verification |
|-------------|--------|--------------|
| NFR-{{NUMBER}} | WCAG 2.2 AA, when adopted | {{METHOD}} |
| NFR-{{NUMBER}} | Keyboard navigation | {{METHOD}} |
| NFR-{{NUMBER}} | Screen reader support | {{METHOD}} |
| NFR-{{NUMBER}} | Accessible form feedback | {{METHOD}} |

### 12.7 Frontend Error Handling

{{FRONTEND_ERROR_HANDLING_STRATEGY}}

### 12.8 Frontend Performance

- {{LAZY_LOADING_STRATEGY}}
- {{CODE_SPLITTING_STRATEGY}}
- {{CACHING_STRATEGY}}
- {{ASSET_OPTIMIZATION_STRATEGY}}

## 13. Backend Architecture

### 13.1 Technology Stack

| Technology | Version | Purpose |
|------------|---------|---------|
| {{RUNTIME}} | {{VERSION}} | Application runtime |
| {{LANGUAGE}} | {{VERSION}} | Application development |
| {{FRAMEWORK}} | {{VERSION}} | HTTP API |
| {{ORM}} | {{VERSION}} | Data persistence |
| {{VALIDATION_LIBRARY}} | {{VERSION}} | Input validation |
| {{LOGGING_LIBRARY}} | {{VERSION}} | Structured logging |

### 13.2 Directory Structure

```text
backend/
├── src/
│   ├── modules/
│   │   └── {{MODULE_NAME}}/
│   │       ├── domain/
│   │       │   ├── entities/
│   │       │   ├── value-objects/
│   │       │   └── errors/
│   │       ├── application/
│   │       │   ├── use-cases/
│   │       │   ├── ports/
│   │       │   └── dtos/
│   │       ├── infrastructure/
│   │       │   ├── repositories/
│   │       │   └── providers/
│   │       └── presentation/
│   │           ├── controllers/
│   │           ├── routes/
│   │           └── schemas/
│   ├── shared/
│   └── main/
│       ├── config/
│       ├── factories/
│       ├── app.ts
│       └── server.ts
├── prisma/
│   ├── migrations/
│   └── schema.prisma
├── tests/
├── package.json
└── tsconfig.json
```

### 13.3 Module Catalog

| Module | Responsibility | Dependencies | Requirements |
|--------|----------------|--------------|--------------|
| {{MODULE}} | {{RESPONSIBILITY}} | {{DEPENDENCIES}} | FR-{{NUMBER}} |

### 13.4 Request Lifecycle

```mermaid
sequenceDiagram
    actor User
    participant Frontend
    participant Middleware
    participant Controller
    participant UseCase
    participant Repository
    participant Database

    User->>Frontend: Submit request
    Frontend->>Middleware: HTTP request
    Middleware->>Middleware: Authenticate and validate
    Middleware->>Controller: Valid request
    Controller->>UseCase: Execute input
    UseCase->>UseCase: Validate business rules
    UseCase->>Repository: Persist entity
    Repository->>Database: Execute operation
    Database-->>Repository: Result
    Repository-->>UseCase: Domain result
    UseCase-->>Controller: Output DTO
    Controller-->>Frontend: HTTP response
    Frontend-->>User: Display result
```

### 13.5 Input Validation

{{VALIDATION_STRATEGY}}

### 13.6 Business Rule Enforcement

{{BUSINESS_RULE_STRATEGY}}

### 13.7 Error Handling

| Error Category | HTTP Status | Handling |
|----------------|-------------|----------|
| Invalid request | 400 | Problem Details |
| Authentication failure | 401 | Problem Details |
| Authorization failure | 403 | Problem Details |
| Resource not found | 404 | Problem Details |
| Business conflict | 409 | Problem Details |
| Validation failure | 422 | Problem Details |
| Unexpected failure | 500 | Sanitized Problem Details |

### 13.8 Background Processing

{{BACKGROUND_PROCESSING_STRATEGY_OR_NA}}

### 13.9 Transaction Management

{{TRANSACTION_STRATEGY}}

## 14. API Architecture

### 14.1 API Standards

| Field | Decision |
|-------|----------|
| Architectural Style | REST |
| Data Format | JSON |
| Transport | HTTPS |
| Versioning | URI-based |
| Base Path | /api/v1 |
| Documentation | OpenAPI 3.1 |
| Error Format | RFC 9457 Problem Details |
| Authentication | {{AUTHENTICATION_METHOD}} |

### 14.2 Endpoint Catalog

| Method | Endpoint | Module | Requirement |
|--------|----------|--------|-------------|
| GET | /health/live | Health | NFR-{{NUMBER}} |
| GET | /health/ready | Health | NFR-{{NUMBER}} |
| GET | /api/v1/{{RESOURCE}} | {{MODULE}} | FR-{{NUMBER}} |
| POST | /api/v1/{{RESOURCE}} | {{MODULE}} | FR-{{NUMBER}} |
| GET | /api/v1/{{RESOURCE}}/{id} | {{MODULE}} | FR-{{NUMBER}} |
| PATCH | /api/v1/{{RESOURCE}}/{id} | {{MODULE}} | FR-{{NUMBER}} |
| DELETE | /api/v1/{{RESOURCE}}/{id} | {{MODULE}} | FR-{{NUMBER}} |

### 14.3 API Contract

[OpenAPI Specification]({{OPENAPI_PATH}})

### 14.4 Pagination and Filtering

{{PAGINATION_AND_FILTERING_STRATEGY}}

### 14.5 Idempotency

{{IDEMPOTENCY_STRATEGY_OR_NA}}

## 15. Data Architecture

### 15.1 Persistence Technology

{{DATABASE_TECHNOLOGY_AND_RATIONALE}}

### 15.2 Main Data Entities

| Entity | Responsibility | Related Module |
|--------|----------------|----------------|
| {{ENTITY}} | {{RESPONSIBILITY}} | {{MODULE}} |

### 15.3 Data Ownership

{{DATA_OWNERSHIP_STRATEGY}}

### 15.4 Data Consistency

{{DATA_CONSISTENCY_STRATEGY}}

### 15.5 Database Documentation

[Database Design]({{DATABASE_DESIGN_PATH}})

## 16. Integration Architecture

### 16.1 External Integrations

| Integration | Purpose | Protocol | Authentication |
|-------------|---------|----------|----------------|
| {{PROVIDER}} | {{PURPOSE}} | HTTPS | {{METHOD}} |

### 16.2 Integration Diagram

```mermaid
flowchart LR
    UseCase["Application Use Case"]
    Port["External Service Port"]
    Adapter["Provider Adapter"]
    Provider["External Provider"]

    UseCase --> Port
    Adapter -. Implements .-> Port
    Adapter -->|HTTPS| Provider
```

### 16.3 Resilience Strategy

| Mechanism | Configuration | Justification |
|-----------|---------------|---------------|
| Timeout | {{TIMEOUT}} | {{RATIONALE}} |
| Retry | {{RETRY_POLICY}} | {{RATIONALE}} |
| Backoff | {{BACKOFF_POLICY}} | {{RATIONALE}} |
| Circuit Breaker | {{POLICY_OR_NA}} | {{RATIONALE}} |
| Rate Limiting | {{POLICY}} | {{RATIONALE}} |
| Fallback | {{POLICY_OR_NA}} | {{RATIONALE}} |

<!--
Retries must consider idempotency.
Avoid retrying non-idempotent operations blindly.
-->

## 17. Security Architecture

### 17.1 Authentication

{{AUTHENTICATION_STRATEGY}}

### 17.2 Authorization

{{AUTHORIZATION_STRATEGY}}

### 17.3 Access Control Matrix

| Resource | Role | Read | Create | Update | Delete |
|----------|------|------|--------|--------|--------|
| {{RESOURCE}} | {{ROLE}} | {{YES_NO}} | {{YES_NO}} | {{YES_NO}} | {{YES_NO}} |

### 17.4 Trust Boundaries

```mermaid
flowchart LR
    Browser["Untrusted Client"]

    subgraph Application["Application Boundary"]
        API["API / Validation"]
        Auth["Authorization"]
        Domain["Application and Domain"]
    end

    subgraph Data["Restricted Data Boundary"]
        DB[("Database")]
    end

    Browser -->|HTTPS| API
    API --> Auth
    Auth --> Domain
    Domain --> DB
```

### 17.5 Security Controls

| Control | Strategy | Verification |
|---------|----------|--------------|
| Password Protection | {{STRATEGY_OR_NA}} | {{METHOD}} |
| Input Validation | {{STRATEGY}} | {{METHOD}} |
| Authorization | {{STRATEGY}} | {{METHOD}} |
| Secret Management | {{STRATEGY}} | {{METHOD}} |
| Transport Encryption | {{STRATEGY}} | {{METHOD}} |
| Rate Limiting | {{STRATEGY}} | {{METHOD}} |
| Dependency Scanning | {{STRATEGY}} | {{METHOD}} |
| Security Logging | {{STRATEGY}} | {{METHOD}} |

### 17.6 Threat Assessment

| Threat | Affected Asset | Risk | Mitigation |
|--------|----------------|------|------------|
| {{THREAT}} | {{ASSET}} | {{RISK}} | {{MITIGATION}} |

### 17.7 Privacy and Data Protection

{{PRIVACY_AND_DATA_PROTECTION_STRATEGY}}

## 18. Infrastructure Architecture

### 18.1 Infrastructure Components

| Component | Technology | Responsibility |
|-----------|------------|----------------|
| Frontend Hosting | {{TECHNOLOGY}} | Serve application |
| Backend Hosting | {{TECHNOLOGY}} | Execute API |
| Database | {{TECHNOLOGY}} | Persist data |
| Reverse Proxy | {{TECHNOLOGY_OR_NA}} | Route traffic |
| Monitoring | {{TECHNOLOGY_OR_NA}} | Observe services |

### 18.2 Deployment Diagram

```mermaid
flowchart TD
    User["User Browser"]

    subgraph Hosting["Hosting Environment"]
        Proxy["HTTPS Reverse Proxy"]
        Frontend["Frontend Service"]
        Backend["Backend Service"]

        subgraph PrivateNetwork["Restricted Network"]
            Database[("Database")]
        end
    end

    User -->|HTTPS| Proxy
    Proxy --> Frontend
    Proxy --> Backend
    Backend --> Database
```

<!--
Adapt to actual deployment topology.
Managed services may not share the same network.
-->

### 18.3 Containerization

| Service | Docker Image | Internal Port | Persistent Data |
|---------|--------------|---------------|-----------------|
| Frontend | {{IMAGE}} | {{PORT}} | No |
| Backend | {{IMAGE}} | {{PORT}} | {{YES_NO}} |
| Database | {{IMAGE}} | {{PORT}} | Yes |

### 18.4 Network Configuration

{{NETWORK_CONFIGURATION}}

### 18.5 Storage Strategy

{{STORAGE_STRATEGY}}

## 19. Environment Architecture

| Environment | Purpose | Data Source | Deployment |
|-------------|---------|-------------|------------|
| Development | Local development | Development database | Local |
| Testing | Automated verification | Isolated test database | CI / Local |
| Staging | Pre-production validation | Isolated staging database | {{METHOD}} |
| Production | Stable product delivery | Production database | {{METHOD}} |

### 19.1 Configuration Management

{{CONFIGURATION_STRATEGY}}

### 19.2 Secret Management

{{SECRET_MANAGEMENT_STRATEGY}}

### 19.3 Environment Isolation

{{ENVIRONMENT_ISOLATION_STRATEGY}}

## 20. CI/CD Architecture

### 20.1 Pipeline Diagram

```mermaid
flowchart TD
    PR["Pull Request"]
    Lint["Lint and Type Check"]
    Unit["Unit Tests"]
    Integration["Integration Tests"]
    Build["Application Build"]
    E2E["End-to-End Tests"]
    Merge["Approved Merge"]
    Image["Build Versioned Image"]
    Staging["Deploy to Staging"]
    Validation["Environment Validation"]
    Approval["Production Approval"]
    Production["Production Deployment"]

    PR --> Lint
    Lint --> Unit
    Unit --> Integration
    Integration --> Build
    Build --> E2E
    E2E --> Merge
    Merge --> Image
    Image --> Staging
    Staging --> Validation
    Validation --> Approval
    Approval --> Production
```

### 20.2 Pipeline Responsibilities

| Stage | Trigger | Quality Gate |
|-------|---------|--------------|
| Static Analysis | Pull Request | {{CRITERION}} |
| Automated Tests | Pull Request | {{CRITERION}} |
| Build | Pull Request | {{CRITERION}} |
| Container Build | {{TRIGGER}} | {{CRITERION}} |
| Staging Deployment | {{TRIGGER}} | {{CRITERION}} |
| Production Deployment | {{TRIGGER}} | {{CRITERION}} |

### 20.3 Rollback Strategy

{{ROLLBACK_STRATEGY}}

## 21. Observability

### 21.1 Logging

{{STRUCTURED_LOGGING_STRATEGY}}

### 21.2 Metrics

| Metric | Target | Collection Method |
|--------|--------|-------------------|
| Request Latency | {{TARGET}} | {{METHOD}} |
| Error Rate | {{TARGET}} | {{METHOD}} |
| Availability | {{TARGET}} | {{METHOD}} |
| Resource Usage | {{TARGET}} | {{METHOD}} |

### 21.3 Distributed Tracing

{{TRACING_STRATEGY_OR_NA}}

### 21.4 Health Checks

| Endpoint | Purpose |
|----------|---------|
| /health/live | Process liveness |
| /health/ready | Dependency readiness |

### 21.5 Alerting

| Condition | Threshold | Action |
|-----------|-----------|--------|
| {{CONDITION}} | {{THRESHOLD}} | {{ACTION}} |

## 22. Quality Assurance Architecture

### 22.1 Testing Strategy

| Test Type | Scope | Technology |
|-----------|-------|------------|
| Unit | Domain and isolated components | {{FRAMEWORK}} |
| Integration | Database, repositories and API | {{FRAMEWORK}} |
| End-to-End | Critical user journeys | {{FRAMEWORK}} |
| Environment | Runtime and deployment validation | {{FRAMEWORK}} |

### 22.2 Testing Boundaries

```mermaid
flowchart LR
    Domain["Domain"]
    Application["Application"]
    Infrastructure["Infrastructure"]
    Presentation["Presentation"]
    Frontend["Frontend"]

    Unit["Unit Tests"]
    Integration["Integration Tests"]
    E2E["E2E Tests"]

    Unit -.-> Domain
    Unit -.-> Application
    Integration -.-> Infrastructure
    Integration -.-> Presentation
    E2E -.-> Frontend
    E2E -.-> Presentation
```

### 22.3 Coverage Targets

| Metric | Target | Actual |
|--------|--------|--------|
| Statements | {{TARGET}} | {{ACTUAL_OR_NA}} |
| Branches | {{TARGET}} | {{ACTUAL_OR_NA}} |
| Functions | {{TARGET}} | {{ACTUAL_OR_NA}} |
| Lines | {{TARGET}} | {{ACTUAL_OR_NA}} |

### 22.4 Architecture Verification

| Rule | Verification Method |
|------|---------------------|
| Domain independence | {{METHOD}} |
| Dependency direction | {{METHOD}} |
| Module boundaries | {{METHOD}} |
| API contract compatibility | {{METHOD}} |

## 23. Architecture Decision Records

| ADR | Decision | Status | Reference |
|-----|----------|--------|-----------|
| ADR-001 | {{DECISION}} | Proposed | {{PATH}} |
| ADR-002 | {{DECISION}} | Proposed | {{PATH}} |

## 24. Architecture Risks

| ID | Risk | Probability | Impact | Mitigation |
|----|------|-------------|--------|------------|
| RISK-001 | {{RISK}} | {{LEVEL}} | {{LEVEL}} | {{MITIGATION}} |

## 25. Technical Debt

| ID | Description | Impact | Priority | Related Issue |
|----|-------------|--------|----------|---------------|
| TD-001 | {{DESCRIPTION}} | {{IMPACT}} | {{PRIORITY}} | {{ISSUE}} |

## 26. Requirements Traceability

| Requirement | Component | ADR | Verification |
|-------------|-----------|-----|--------------|
| FR-{{NUMBER}} | CMP-{{NUMBER}} | ADR-{{NUMBER}} | {{TEST_ID}} |
| NFR-{{NUMBER}} | CMP-{{NUMBER}} | ADR-{{NUMBER}} | {{TEST_ID}} |

## 27. Architecture Evolution

### Current Architecture

{{CURRENT_ARCHITECTURE}}

### Target Architecture

{{TARGET_ARCHITECTURE}}

### Evolution Roadmap

| Version | Architectural Change | Motivation | Status |
|---------|----------------------|------------|--------|
| {{VERSION}} | {{CHANGE}} | {{MOTIVATION}} | Planned |

## 28. Architecture Review Checklist

- [ ] System boundaries are defined.
- [ ] Architectural drivers are documented.
- [ ] C4 diagrams reflect the actual system.
- [ ] Component responsibilities are clear.
- [ ] Dependency direction is verified.
- [ ] Domain logic is independent of frameworks.
- [ ] External integrations are documented.
- [ ] API contracts are defined.
- [ ] Database design is documented.
- [ ] Security controls are identified.
- [ ] Privacy requirements are evaluated.
- [ ] Environment isolation is defined.
- [ ] Deployment topology is documented.
- [ ] Observability strategy is defined.
- [ ] Testing strategy is documented.
- [ ] Architectural decisions are traceable.
- [ ] Risks and technical debt are recorded.
- [ ] Documentation reflects the current implementation.

## 29. References

- [C4 Model](https://c4model.com/)
- [OpenAPI Specification](https://spec.openapis.org/oas/v3.1.0)
- [RFC 9457 — Problem Details](https://www.rfc-editor.org/rfc/rfc9457)
- [OWASP](https://owasp.org/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [Mermaid](https://mermaid.js.org/)

## 30. Engineering Standards

- [Clean Architecture](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/architecture/clean-architecture.md)
- [Frontend Architecture](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/architecture/frontend-architecture.md)
- [Backend Architecture](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/architecture/backend-architecture.md)
- [Database Design](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/architecture/database-design.md)
- [API Design](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/architecture/api-design.md)
- [SOLID Principles](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/coding-standards/solid.md)
- [Object Calisthenics](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/coding-standards/object-calisthenics.md)
- [Architecture Decision Records](https://github.com/devstudio-br/engineering-handbook/blob/main/docs/documentation/architecture-decision-records.md)

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026