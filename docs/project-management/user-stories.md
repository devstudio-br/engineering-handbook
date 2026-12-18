
# User Stories

## 1. Overview

Este documento estabelece os padrões de identificação,
descrição e gerenciamento de histórias de usuário
nos projetos da Dev Studio.

User Stories representam necessidades do produto
sob a perspectiva de seus usuários ou stakeholders.

## 2. Objectives

- Identificar necessidades reais.
- Facilitar a comunicação dos requisitos.
- Organizar funcionalidades.
- Definir critérios de aceitação.
- Garantir rastreabilidade.
- Apoiar o planejamento.
- Facilitar a elaboração de testes.

## 3. Requirements Classification

| Type | Description |
|------|-------------|
| Functional Requirement | Comportamento esperado do sistema. |
| Non-functional Requirement | Característica de qualidade ou restrição. |
| Business Rule | Regra relacionada ao domínio do produto. |
| User Story | Necessidade descrita sob uma perspectiva de valor. |
| Technical Requirement | Necessidade técnica da solução. |

Nem todo requisito precisa ser representado
por uma história de usuário.

## 4. User Story Structure

Recommended format:

```text
As a [type of user],
I want [goal or functionality],
so that [benefit or value].
```

Portuguese format:

```text
Como [tipo de usuário],
quero [objetivo ou funcionalidade],
para [benefício ou valor].
```

## 5. FareRadar Example

```text
Como viajante,
quero consultar o histórico de preços de uma rota,
para identificar se o preço atual é vantajoso.
```

A história deve representar uma necessidade,
não uma implementação técnica específica.

## 6. INVEST Principles

| Principle | Description |
|-----------|-------------|
| Independent | Independente sempre que possível. |
| Negotiable | Permite discussão e refinamento. |
| Valuable | Entrega valor identificável. |
| Estimable | Pode ser estimada. |
| Small | Possui tamanho adequado. |
| Testable | Possui critérios verificáveis. |

## 7. The Three Cs

| Element | Description |
|---------|-------------|
| Card | Registro resumido da necessidade. |
| Conversation | Discussão e refinamento. |
| Confirmation | Critérios que confirmam a entrega. |

Uma User Story não substitui
toda a documentação de requisitos.

## 8. Acceptance Criteria

Critérios de aceitação representam
condições específicas que devem ser atendidas
para validar uma história.

Devem ser:

- Claros.
- Objetivos.
- Verificáveis.
- Relevantes.
- Independentes de detalhes desnecessários de implementação.

## 9. Given, When, Then

Utilizar Gherkin quando a estrutura
facilitar a descrição do comportamento.

```gherkin
Given an initial condition
When an action is performed
Then an expected result should occur
```

## 10. Acceptance Criteria Example

```gherkin
Feature: Flight price history

  Scenario: Search for a route with historical prices

    Given that historical prices exist for the GRU-GIG route
    When the user searches for that route
    Then the system should display the historical prices

  Scenario: Search for a route without historical prices

    Given that no historical prices exist for the selected route
    When the user searches for that route
    Then the system should display an informative empty state

  Scenario: Search with missing origin

    Given that the user has not selected an origin
    When the user submits the search
    Then the system should display a validation message
```

Os cenários devem respeitar
os requisitos efetivamente definidos.

## 11. Business Rules

Regras de negócio devem possuir
identificadores rastreáveis.

Example:

| ID | Rule |
|----|------|
| BR-001 | A origem e o destino devem ser diferentes. |
| BR-002 | O preço registrado deve ser positivo. |
| BR-003 | A classificação deve utilizar dados históricos compatíveis. |
| BR-004 | A ausência de histórico deve impedir classificações não fundamentadas. |

As regras acima são exemplos propostos
para o FareRadar.

## 12. Non-functional Requirements

Requisitos não funcionais devem possuir
critérios mensuráveis sempre que possível.

Example:

| ID | Category | Requirement |
|----|----------|-------------|
| NFR-001 | Performance | Definir tempo de resposta aceitável sob carga especificada. |
| NFR-002 | Accessibility | Atender aos critérios aplicáveis de WCAG 2.2 AA. |
| NFR-003 | Security | Proteger endpoints que exigem autenticação. |
| NFR-004 | Reliability | Disponibilizar verificações de saúde dos serviços. |

Metas quantitativas devem ser definidas
conforme os requisitos reais do produto.

## 13. User Story Template

```markdown
## User Story

As a [user],
I want [functionality],
so that [value].

## Context

Describe the problem and relevant information.

## Acceptance Criteria

- [ ] Criterion 01
- [ ] Criterion 02
- [ ] Criterion 03

## Business Rules

- BR-XXX

## Non-functional Requirements

- NFR-XXX

## Dependencies

- Related issues.

## Technical Notes

Relevant implementation considerations.

## Out of Scope

Explicitly excluded functionality.

## Test Scenarios

- Positive scenario.
- Negative scenario.
- Boundary scenario.
```

## 14. User Story Identification

Recommended identifiers:

```text
US-001
US-002
US-003

FR-001
FR-002

NFR-001
NFR-002

BR-001
BR-002
```

Identifiers:

| Prefix | Meaning |
|--------|---------|
| US | User Story |
| FR | Functional Requirement |
| NFR | Non-functional Requirement |
| BR | Business Rule |

Evitar confundir identificadores de requisitos
com números nativos das issues do GitHub.

## 15. Traceability

```mermaid
flowchart TD
    A[Product Goal] --> B[Requirement]
    B --> C[User Story]
    C --> D[GitHub Issue]
    D --> E[Branch]
    E --> F[Pull Request]
    C --> G[Acceptance Criteria]
    G --> H[Test Scenarios]
    F --> I[Increment]
    H --> I
```

## 16. Traceability Matrix

| Requirement | User Story | Issue | Test |
|-------------|------------|-------|------|
| FR-001 | US-001 | #12 | E2E-001 |
| FR-002 | US-002 | #13 | INT-001 |
| BR-001 | US-001 | #12 | UNIT-001 |
| NFR-002 | US-001 | #12 | A11Y-001 |

A matriz deve ser atualizada
conforme a evolução do produto.

## 17. Story Splitting

Histórias complexas devem ser divididas
em incrementos menores de valor.

Example:

```text
Epic: Flight Price Analysis

US-001: Search for a flight route.
US-002: Display available prices.
US-003: Display historical prices.
US-004: Classify the current price.
US-005: Configure price alerts.
```

Evitar dividir histórias exclusivamente
por camadas técnicas quando isso impedir
a entrega incremental de valor.

## 18. Technical Tasks

Atividades técnicas podem apoiar
uma ou mais histórias.

Examples:

- Create database migration.
- Implement repository.
- Implement REST endpoint.
- Configure Docker.
- Create integration tests.
- Update API documentation.

Não é necessário transformar toda atividade
técnica em uma User Story artificial.

## 19. Prioritization

A priorização deve considerar:

- Business value.
- User impact.
- Risk.
- Dependencies.
- Urgency.
- Implementation effort.

A ordem deve ser revisada
durante o refinamento do backlog.

## 20. Quality Requirements

- Histórias devem possuir valor identificável.
- Critérios devem ser verificáveis.
- Dependências devem estar documentadas.
- Regras de negócio devem ser rastreáveis.
- Escopo deve ser compreensível.
- Cenários relevantes devem possuir testes.

## 21. Anti-patterns

Evitar:

- Histórias sem benefício identificável.
- Critérios de aceitação subjetivos.
- Requisitos contraditórios.
- Histórias excessivamente grandes.
- Confundir solução técnica com necessidade.
- Ignorar cenários de erro.
- Alterar critérios sem registrar a decisão.

## 22. Related Documents

- [Scrum](./scrum.md)
- [GitHub Projects](./github-projects.md)
- [Definition of Ready](./definition-of-ready.md)
- [Definition of Done](./definition-of-done.md)
- [Requirements](../documentation/requirements.md)
- [End-to-End Testing](../quality/e2e-testing.md)

## 23. References

- [Agile Alliance](https://agilealliance.org/)
- [Cucumber Gherkin Reference](https://cucumber.io/docs/gherkin/reference/)
- [Scrum Guide](https://scrumguides.org/)

---

Dev Studio | Engineering Handbook