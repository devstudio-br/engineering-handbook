
# Requirements Engineering

### `{Software Documentation — Dev Studio}`

## 1. Overview

Este documento estabelece os padrões de engenharia
de requisitos utilizados nos projetos da Dev Studio.

A engenharia de requisitos compreende a identificação,
análise, especificação, validação e gerenciamento
das necessidades relacionadas aos produtos de software.

## 2. Objectives

- Compreender as necessidades dos usuários.
- Definir o escopo dos produtos.
- Documentar comportamentos esperados.
- Identificar regras de negócio.
- Reduzir ambiguidades e retrabalho.
- Garantir rastreabilidade.
- Apoiar arquitetura, desenvolvimento e testes.
- Gerenciar alterações de escopo.

## 3. Requirements Engineering Lifecycle

```mermaid
flowchart TD
    A[Requirements Elicitation] --> B[Requirements Analysis]
    B --> C[Requirements Specification]
    C --> D[Requirements Validation]
    D --> E[Requirements Management]
    E --> F[Implementation]
    F --> G[Verification and Testing]
    G --> E
    D -->|Changes required| B
```

A engenharia de requisitos é um processo contínuo.

## 4. Stakeholder Identification

Identificar pessoas ou organizações
que possuem interesse no produto.

| Stakeholder | Responsibility |
|-------------|----------------|
| End User | Utilização do produto. |
| Product Owner | Priorização e objetivos. |
| Developer | Implementação da solução. |
| Quality Assurance | Validação dos requisitos. |
| Administrator | Administração do sistema. |
| External Provider | Disponibilização de serviços externos. |

Os stakeholders devem refletir
o contexto real de cada produto.

## 5. Requirements Elicitation

Técnicas recomendadas:

- Interviews.
- Questionnaires.
- Document analysis.
- Observation.
- Benchmarking.
- Prototyping.
- Brainstorming.
- Process mapping.
- User feedback.

Em projetos individuais, pesquisas,
análises de mercado e hipóteses de produto
podem apoiar o levantamento inicial.

Hipóteses não devem ser apresentadas
como necessidades já validadas com usuários.

## 6. Product Vision

A visão do produto deve apresentar:

- Product name.
- Problem statement.
- Target audience.
- Value proposition.
- Business objectives.
- Expected outcomes.
- Product limitations.

## 7. Product Scope

O escopo deve identificar:

- Included functionality.
- Excluded functionality.
- Product boundaries.
- External integrations.
- Technical constraints.
- Initial release objectives.

## 8. Requirements Classification

| Type | Prefix | Description |
|------|--------|-------------|
| Business Requirement | BREQ | Objetivo ou necessidade de negócio. |
| Functional Requirement | FR | Comportamento esperado do sistema. |
| Non-functional Requirement | NFR | Característica de qualidade ou restrição. |
| Business Rule | BR | Regra relacionada ao domínio. |
| User Story | US | Necessidade sob a perspectiva do usuário. |
| Use Case | UC | Interação entre ator e sistema. |
| Constraint | CON | Limitação técnica ou operacional. |
| Assumption | ASM | Hipótese considerada no planejamento. |

## 9. Requirements Identification

Recommended format:

```text
BREQ-001
FR-001
NFR-001
BR-001
US-001
UC-001
CON-001
ASM-001
```

Identificadores devem ser únicos
dentro do contexto do produto.

Evitar reutilizar identificadores
de requisitos removidos.

## 10. Functional Requirements

Requisitos funcionais descrevem
o comportamento esperado do sistema.

Recommended structure:

```text
The system shall [expected behavior].
```

Portuguese structure:

```text
O sistema deve [comportamento esperado].
```

### FareRadar Example

| ID | Requirement |
|----|-------------|
| FR-001 | O sistema deve permitir pesquisar rotas aéreas. |
| FR-002 | O sistema deve apresentar os preços disponíveis. |
| FR-003 | O sistema deve disponibilizar o histórico de preços. |
| FR-004 | O sistema deve classificar preços conforme regras definidas. |
| FR-005 | O sistema deve permitir configurar alertas de preços. |

Os requisitos são exemplos iniciais
e devem ser validados antes da implementação.

## 11. Non-functional Requirements

Requisitos não funcionais descrevem
características de qualidade e restrições.

Categories:

- Performance.
- Security.
- Reliability.
- Availability.
- Accessibility.
- Usability.
- Maintainability.
- Scalability.
- Compatibility.
- Portability.

## 12. Measurable Requirements

Requisitos devem possuir critérios verificáveis.

Bad example:

```text
The application must be fast.
```

Better example:

```text
The flight history endpoint shall respond
within 500 milliseconds at the 95th percentile,
under a load of 50 concurrent users,
using the defined test dataset.
```

Os valores apresentados são ilustrativos.

Metas reais devem considerar infraestrutura,
volume de dados e necessidades do produto.

## 13. Non-functional Requirements Example

| ID | Category | Requirement |
|----|----------|-------------|
| NFR-001 | Performance | Atender ao tempo de resposta definido para o cenário de carga. |
| NFR-002 | Accessibility | Atender aos critérios aplicáveis de WCAG 2.2 AA. |
| NFR-003 | Security | Proteger recursos privados por autenticação e autorização. |
| NFR-004 | Reliability | Disponibilizar verificações de saúde dos serviços. |
| NFR-005 | Maintainability | Respeitar os padrões técnicos definidos no Handbook. |

## 14. Business Rules

Regras de negócio representam condições,
restrições e políticas do domínio.

### FareRadar Example

| ID | Rule |
|----|------|
| BR-001 | Origem e destino devem ser diferentes. |
| BR-002 | Preços registrados devem ser positivos. |
| BR-003 | Comparações devem utilizar moedas e condições compatíveis. |
| BR-004 | Classificações devem considerar histórico suficiente. |
| BR-005 | Alertas devem respeitar os critérios definidos pelo usuário. |

Regras de negócio devem permanecer
independentes de detalhes de interface.

## 15. Requirements Specification

Recommended template:

```markdown
## FR-001 - Search Flight Routes

### Description

The system shall allow users to search
for flight routes.

### Source

Product discovery.

### Priority

High.

### Related Business Rules

- BR-001

### Preconditions

- Valid origin and destination.

### Acceptance Criteria

- [ ] Accept valid route information.
- [ ] Reject identical origin and destination.
- [ ] Display an informative result.

### Dependencies

- Flight data provider.

### Status

Draft.
```

## 16. User Stories

User Stories devem representar
necessidades e benefícios identificáveis.

```text
As a traveler,
I want to access historical flight prices,
so that I can evaluate purchasing opportunities.
```

Consultar o padrão de User Stories
para critérios adicionais.

## 17. Use Cases

Use Cases descrevem interações
entre atores e o sistema.

Recommended structure:

```markdown
## UC-001 - Search Flight Prices

### Primary Actor

Traveler.

### Preconditions

Valid route information.

### Trigger

The user submits a flight search.

### Main Flow

1. The user selects the origin.
2. The user selects the destination.
3. The user submits the search.
4. The system validates the information.
5. The system retrieves available prices.
6. The system displays the results.

### Alternative Flow

A1 - No prices available.

The system displays an empty state.

### Exception Flow

E1 - Invalid route.

The system displays a validation message.

### Postconditions

The search result is presented.
```

## 18. Acceptance Criteria

Critérios de aceitação devem ser:

- Specific.
- Observable.
- Testable.
- Consistent.
- Relevant.

Example:

```gherkin
Feature: Flight route search

  Scenario: Invalid route

    Given the user selects GRU as the origin
    And GRU as the destination
    When the user submits the search
    Then the system should reject the route
    And display a validation message
```

## 19. Requirements Prioritization

A priorização pode utilizar MoSCoW.

| Category | Description |
|----------|-------------|
| Must Have | Essencial para o escopo definido. |
| Should Have | Importante, mas não indispensável. |
| Could Have | Desejável conforme disponibilidade. |
| Won't Have | Não incluído no escopo atual. |

MoSCoW representa importância no escopo.

Os níveis P0, P1, P2 e P3 do GitHub Projects
representam prioridade operacional.

Não realizar conversões automáticas
entre as duas classificações.

## 20. Requirements Status

| Status | Description |
|--------|-------------|
| Draft | Requisito em elaboração. |
| Under Review | Requisito em análise. |
| Approved | Requisito aceito para o escopo. |
| Implemented | Implementação realizada. |
| Verified | Implementação validada. |
| Deferred | Requisito adiado. |
| Rejected | Requisito descartado. |
| Deprecated | Requisito substituído ou descontinuado. |

O status do requisito não substitui
o status operacional da issue.

## 21. Requirements Traceability

```mermaid
flowchart TD
    A[Business Objective] --> B[Requirement]
    B --> C[Business Rule]
    B --> D[User Story]
    D --> E[GitHub Issue]
    E --> F[Implementation]
    F --> G[Pull Request]
    B --> H[Acceptance Criteria]
    H --> I[Test Case]
    G --> J[Verified Requirement]
    I --> J
```

## 22. Requirements Traceability Matrix

| Requirement | Story | Issue | Test | Status |
|-------------|-------|-------|------|--------|
| FR-001 | US-001 | #12 | E2E-001 | Draft |
| FR-002 | US-002 | #13 | INT-001 | Draft |
| BR-001 | US-001 | #12 | UNIT-001 | Draft |
| NFR-002 | US-001 | #12 | A11Y-001 | Draft |

Os identificadores acima são demonstrativos.

A matriz deve utilizar referências reais
durante a implementação.

## 23. Requirements Validation

Verificar se os requisitos são:

- Necessary.
- Clear.
- Complete.
- Consistent.
- Feasible.
- Verifiable.
- Traceable.
- Unambiguous.

Conflitos e incertezas devem ser registrados.

## 24. Requirements Change Management

Alterações relevantes devem registrar:

- Requirement identifier.
- Previous specification.
- Proposed specification.
- Reason for change.
- Impact analysis.
- Affected components.
- Affected tests.
- Decision.
- Responsible person.

## 25. Impact Analysis

Avaliar impactos sobre:

- Business rules.
- Product scope.
- User interface.
- API contracts.
- Database structure.
- Architecture.
- Security.
- Tests.
- Documentation.
- Release planning.

## 26. Requirements Baseline

Uma baseline representa uma versão
identificada e aprovada da especificação.

Example:

```text
Requirements Baseline v0.1.0
Scope: Project Foundation
```

Alterações posteriores devem ser rastreáveis.

Baselines podem ser registradas
por commits, tags ou releases.

## 27. Software Requirements Specification

Recommended structure:

```text
docs/
└── requirements/
    ├── README.md
    ├── product-vision.md
    ├── stakeholders.md
    ├── scope.md
    ├── functional-requirements.md
    ├── non-functional-requirements.md
    ├── business-rules.md
    ├── use-cases.md
    ├── constraints.md
    └── traceability-matrix.md
```

Projetos menores podem consolidar
essas informações em um único documento SRS.

## 28. AI-assisted Requirements Engineering

Ferramentas de inteligência artificial
podem auxiliar na elaboração de requisitos.

O responsável pelo produto deve:

- Validar necessidades propostas.
- Identificar requisitos inventados.
- Revisar regras de negócio.
- Verificar inconsistências.
- Confirmar viabilidade.
- Validar critérios de aceitação.
- Proteger informações sensíveis.

Requisitos gerados por IA não devem ser
considerados automaticamente aprovados.

## 29. Requirements Quality Checklist

- [ ] Product vision documented.
- [ ] Stakeholders identified.
- [ ] Scope defined.
- [ ] Functional requirements identified.
- [ ] Non-functional requirements identified.
- [ ] Business rules documented.
- [ ] Acceptance criteria defined.
- [ ] Dependencies identified.
- [ ] Requirements prioritized.
- [ ] Traceability established.
- [ ] Requirements validated.
- [ ] Changes versioned.

## 30. Anti-patterns

Evitar:

- Requisitos vagos ou contraditórios.
- Escopo indefinido.
- Requisitos não verificáveis.
- Misturar necessidades com soluções prematuras.
- Ignorar requisitos não funcionais.
- Alterar requisitos sem rastreabilidade.
- Inventar validações com stakeholders.
- Documentar funcionalidades inexistentes.

## 31. Related Documents

- [User Stories](../project-management/user-stories.md)
- [Definition of Ready](../project-management/definition-of-ready.md)
- [Definition of Done](../project-management/definition-of-done.md)
- [UML Diagrams](./uml-diagrams.md)
- [API Documentation](./api-documentation.md)

## 32. References

- ISO/IEC/IEEE 29148 — Requirements Engineering.
- ISO/IEC 25010 — Product Quality Model.
- [IREB](https://ireb.org/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [Cucumber](https://cucumber.io/docs/gherkin/reference/)

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026