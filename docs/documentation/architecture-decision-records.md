
# Architecture Decision Records

### `{Software Documentation — Dev Studio}`

## 1. Overview

Este documento estabelece os padrões
de registro de decisões arquiteturais
nos projetos da Dev Studio.

Architecture Decision Records (ADRs)
documentam decisões técnicas relevantes,
seus contextos, alternativas e consequências.

## 2. Objectives

- Registrar decisões técnicas.
- Preservar conhecimento arquitetural.
- Documentar justificativas.
- Avaliar alternativas.
- Identificar trade-offs.
- Facilitar manutenção.
- Garantir rastreabilidade.
- Apoiar a evolução dos produtos.

## 3. Decision Principles

Decisões devem considerar:

- Product requirements.
- Business objectives.
- Technical constraints.
- Maintainability.
- Security.
- Performance.
- Scalability.
- Development effort.
- Operational cost.
- Team experience.

Não selecionar tecnologias
exclusivamente por popularidade.

## 4. When to Create an ADR

Criar um ADR para decisões relevantes sobre:

- Architecture style.
- Programming languages.
- Frameworks.
- Database technologies.
- Authentication mechanisms.
- External integrations.
- Deployment strategies.
- Infrastructure.
- Security architecture.
- Testing strategies.
- Significant architectural changes.

## 5. When an ADR Is Not Required

Normalmente não é necessário criar ADRs para:

- Minor bug fixes.
- Formatting changes.
- Routine dependency updates.
- Small internal refactoring.
- Typographical corrections.

Exceções podem ocorrer
quando houver impacto arquitetural.

## 6. ADR Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Proposed
    Proposed --> UnderReview
    UnderReview --> Accepted
    UnderReview --> Rejected
    UnderReview --> Deferred
    Deferred --> Proposed
    Accepted --> Superseded
    Accepted --> Deprecated
```

## 7. ADR Status

| Status | Description |
|--------|-------------|
| Proposed | Decisão em elaboração. |
| Under Review | Decisão em avaliação. |
| Accepted | Decisão aprovada. |
| Rejected | Alternativa ou decisão rejeitada. |
| Deferred | Decisão adiada. |
| Superseded | Decisão substituída por outra. |
| Deprecated | Decisão não recomendada para novos usos. |

## 8. ADR Identification

Recommended format:

```text
ADR-0001
ADR-0002
ADR-0003
```

Utilizar numeração sequencial.

Não reutilizar identificadores.

## 9. File Naming

Recommended format:

```text
<sequence>-<decision-description>.md
```

Examples:

```text
0001-adopt-clean-architecture.md
0002-use-typescript.md
0003-select-postgresql.md
0004-adopt-docker.md
0005-use-github-actions.md
```

## 10. ADR Organization

```text
docs/
└── architecture/
    └── adr/
        ├── README.md
        ├── 0001-adopt-clean-architecture.md
        ├── 0002-use-typescript.md
        ├── 0003-select-postgresql.md
        └── 0004-adopt-docker.md
```

O README deve funcionar
como índice das decisões.

## 11. ADR Index

| ID | Decision | Status |
|----|----------|--------|
| ADR-0001 | Adopt Clean Architecture | Proposed |
| ADR-0002 | Use TypeScript | Proposed |
| ADR-0003 | Select PostgreSQL | Proposed |
| ADR-0004 | Adopt Docker | Proposed |

Os estados acima são ilustrativos.

## 12. Standard ADR Structure

Cada ADR deve apresentar:

1. Title.
2. Metadata.
3. Context.
4. Decision Drivers.
5. Considered Options.
6. Decision.
7. Rationale.
8. Positive Consequences.
9. Negative Consequences.
10. Risks and Mitigations.
11. Validation Criteria.
12. Related Requirements.
13. Related Decisions.
14. References.

A estrutura pode ser simplificada
conforme a complexidade da decisão.

## 13. ADR Template

```markdown
# ADR-XXXX - Decision Title

## Metadata

- Status: Proposed
- Date: YYYY-MM-DD
- Author:
- Related Issue:
- Supersedes:

## Context

Describe the problem and relevant constraints.

## Decision Drivers

- Requirement.
- Maintainability.
- Security.
- Cost.
- Complexity.

## Considered Options

### Option A

Description.

Advantages:

- Advantage.

Disadvantages:

- Disadvantage.

### Option B

Description.

Advantages:

- Advantage.

Disadvantages:

- Disadvantage.

## Decision

Describe the selected option.

## Rationale

Explain why the option was selected.

## Positive Consequences

- Expected benefit.

## Negative Consequences

- Expected limitation.

## Risks and Mitigations

- Risk and mitigation strategy.

## Validation Criteria

- Expected evidence of success.

## Related Requirements

- Requirement identifiers.

## Related Decisions

- Related ADR identifiers.

## References

- Relevant documentation.
```

## 14. Decision Context

O contexto deve apresentar:

- Problem statement.
- Current architecture.
- Product requirements.
- Existing constraints.
- Technical limitations.
- Reason for the decision.

O contexto deve permitir compreender
a decisão mesmo após sua implementação.

## 15. Decision Drivers

Decision Drivers representam fatores
que influenciam a escolha.

Examples:

- Data consistency.
- Development productivity.
- Operational complexity.
- Security requirements.
- Infrastructure cost.
- Portability.
- Ecosystem maturity.
- Maintainability.

## 16. Alternative Analysis

Alternativas devem ser avaliadas
conforme os mesmos critérios.

Evitar comparações tendenciosas
ou justificativas elaboradas
somente após a decisão.

## 17. Trade-offs

Toda decisão relevante pode possuir
benefícios e limitações.

Documentar:

- Advantages.
- Disadvantages.
- Risks.
- Operational implications.
- Migration implications.
- Maintenance implications.

Não apresentar tecnologias
como soluções universalmente superiores.

## 18. Decision Matrix

Uma matriz pode apoiar
a comparação entre alternativas.

| Criterion | Weight |
|-----------|--------|
| Data consistency | 30% |
| Maintainability | 25% |
| Query capabilities | 20% |
| Operational complexity | 15% |
| Development experience | 10% |

Pesos devem refletir
as necessidades reais do produto.

Pontuações não substituem
a justificativa técnica.

## 19. FareRadar ADR Example

### ADR-0003 - Select PostgreSQL

Status: Proposed.

### Context

FareRadar necessita armazenar rotas,
registros históricos de preços,
configurações de alertas e usuários.

A solução deve suportar relacionamentos,
integridade de dados e consultas históricas.

### Considered Options

| Option | Advantages | Limitations |
|--------|------------|-------------|
| PostgreSQL | Integridade relacional e consultas analíticas. | Exige planejamento de schema e migrations. |
| MongoDB | Flexibilidade documental. | Relacionamentos e integridade podem exigir estratégias adicionais. |
| MySQL | Ecossistema relacional consolidado. | Recursos e comportamento devem ser avaliados conforme as consultas necessárias. |

### Proposed Decision

Utilizar PostgreSQL como banco de dados
principal do FareRadar.

### Rationale

A estrutura inicial do domínio apresenta
relacionamentos entre entidades e necessidade
de consultas históricas consistentes.

### Positive Consequences

- Referential integrity.
- Transaction support.
- Relational data modeling.
- SQL-based historical queries.
- Integration with Prisma.

### Negative Consequences

- Schema migration management.
- Database administration requirements.
- Need for index planning.
- Potential query optimization effort.

### Risks and Mitigations

Risk:

Crescimento significativo dos registros históricos.

Mitigation:

Monitorar consultas, avaliar índices,
retenção e particionamento quando necessário.

### Validation Criteria

- Validate representative historical queries.
- Validate migrations.
- Validate data integrity.
- Execute integration tests.
- Evaluate performance requirements.

A decisão permanece proposta até que
o contexto e os critérios sejam avaliados.

## 20. ADR Workflow

```mermaid
flowchart TD
    A[Identify Decision] --> B[Create ADR]
    B --> C[Analyze Context]
    C --> D[Evaluate Alternatives]
    D --> E[Document Trade-offs]
    E --> F[Review Decision]
    F --> G{Accepted?}
    G -->|Yes| H[Implement Decision]
    G -->|No| I[Revise, Reject or Defer]
    I --> D
    H --> J[Validate Results]
    J --> K[Maintain Decision Record]
```

## 21. GitHub Integration

ADRs devem possuir rastreabilidade
com issues e Pull Requests relevantes.

Example:

```text
Issue #15 - Evaluate database technologies

ADR-0003 - Select PostgreSQL

Pull Request #18 - Configure database layer
```

Os números devem corresponder
aos recursos reais do repositório.

## 22. Commit Conventions

Examples:

```text
docs(adr): document database selection decision
docs(adr): establish authentication strategy
docs(adr): supersede initial deployment decision
```

Respeitar Conventional Commits.

## 23. Superseding Decisions

Decisões aceitas não devem ter
seu histórico reescrito.

Quando uma nova decisão substituir outra:

1. Criar um novo ADR.
2. Referenciar a decisão anterior.
3. Registrar o novo contexto.
4. Documentar a justificativa.
5. Atualizar o status do ADR anterior.
6. Registrar a relação de substituição.

Example:

```text
ADR-0003: Superseded by ADR-0012
ADR-0012: Supersedes ADR-0003
```

Correções editoriais podem ser realizadas
sem alterar o significado histórico.

## 24. Rejected Decisions

Decisões rejeitadas podem ser preservadas
quando suas análises forem relevantes.

Isso evita repetir investigações
sem considerar o contexto anterior.

## 25. Individual Projects

Em projetos individuais, o responsável
pode realizar a análise e aprovação.

Registrar claramente:

- Decision author.
- Review performed.
- Decision date.
- Supporting evidence.

Não simular aprovações independentes
ou participação de equipes inexistentes.

## 26. AI-assisted Architecture Decisions

Ferramentas de inteligência artificial
podem auxiliar na análise de alternativas.

O responsável deve:

- Validar informações técnicas.
- Consultar documentação oficial.
- Avaliar compatibilidade.
- Identificar riscos.
- Revisar custos e limitações.
- Executar provas de conceito quando necessário.
- Registrar a justificativa final.

A responsabilidade pela decisão
permanece com o responsável pelo produto.

## 27. Decision Validation

Decisões podem ser validadas por:

- Proof of Concept.
- Technical spikes.
- Integration tests.
- Performance tests.
- Security reviews.
- Architecture reviews.
- Operational measurements.

O nível de validação deve ser proporcional
ao impacto e risco da decisão.

## 28. ADR Quality Checklist

- [ ] Decision identifier.
- [ ] Clear title.
- [ ] Context documented.
- [ ] Decision drivers identified.
- [ ] Alternatives considered.
- [ ] Decision documented.
- [ ] Rationale explained.
- [ ] Positive consequences identified.
- [ ] Negative consequences identified.
- [ ] Risks evaluated.
- [ ] Validation criteria defined.
- [ ] Related requirements referenced.
- [ ] Status updated.
- [ ] Decision versioned.

## 29. Anti-patterns

Evitar:

- Decisões sem justificativa.
- Escolher tecnologias apenas por tendência.
- Ignorar alternativas.
- Ocultar consequências negativas.
- Reescrever decisões históricas.
- Criar ADRs para alterações triviais.
- Registrar aprovações inexistentes.
- Delegar decisões integralmente à IA.
- Confundir propostas com decisões aprovadas.

## 30. Related Documents

- [Clean Architecture](../architecture/clean-architecture.md)
- [Frontend Architecture](../architecture/frontend-architecture.md)
- [Backend Architecture](../architecture/backend-architecture.md)
- [Database Design](../architecture/database-design.md)
- [Requirements](./requirements.md)
- [UML Diagrams](./uml-diagrams.md)
- [Conventional Commits](../version-control/conventional-commits.md)

## 31. References

- [Architecture Decision Records](https://adr.github.io/)
- [Documenting Architecture Decisions - Michael Nygard](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
- [Markdown Architectural Decision Records](https://adr.github.io/madr/)
- [C4 Model](https://c4model.com/)

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026