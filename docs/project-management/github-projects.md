
# GitHub Projects

## 1. Overview

Este documento estabelece os padrões de gerenciamento
de projetos utilizando GitHub Projects na Dev Studio.

GitHub Projects será utilizado para centralizar
o planejamento, acompanhamento e organização
das atividades relacionadas aos produtos.

## 2. Objectives

- Centralizar o gerenciamento de demandas.
- Organizar o Product Backlog.
- Acompanhar Sprints.
- Visualizar o fluxo de desenvolvimento.
- Gerenciar prioridades.
- Identificar impedimentos.
- Acompanhar entregas.
- Garantir rastreabilidade.

## 3. Project Organization

Cada produto deve possuir preferencialmente
um GitHub Project no nível da organização.

Examples:

```text
Dev Studio
├── FareRadar - Project Management
├── Tasker - Project Management
└── Maply - Project Management
```

Projetos podem agregar issues de múltiplos
repositórios quando necessário.

## 4. Project Naming

Recommended format:

```text
<Product Name> - Project Management
```

Examples:

```text
FareRadar - Project Management
Tasker - Project Management
Maply - Project Management
```

## 5. Work Item Hierarchy

```mermaid
flowchart TD
    A[Product Goal] --> B[Epic]
    B --> C[Feature]
    C --> D[User Story]
    D --> E[Technical Task]
    D --> F[Acceptance Criteria]
```

A hierarquia deve ser adaptada
à complexidade de cada produto.

Bugs, documentação e atividades técnicas
também podem existir como itens independentes.

## 6. Issue Types

| Type | Purpose |
|------|---------|
| Epic | Objetivo amplo ou conjunto de funcionalidades. |
| Feature | Funcionalidade do produto. |
| User Story | Necessidade sob a perspectiva do usuário. |
| Task | Atividade técnica ou operacional. |
| Bug | Correção de comportamento incorreto. |
| Refactor | Melhoria estrutural do código. |
| Documentation | Criação ou atualização documental. |
| Spike | Investigação técnica com objetivo definido. |

Os tipos podem ser representados por issue types,
labels ou campos personalizados.

## 7. Workflow Status

| Status | Description |
|--------|-------------|
| Backlog | Item identificado, ainda não preparado. |
| Ready | Item preparado para desenvolvimento. |
| In Progress | Item em desenvolvimento. |
| In Review | Item aguardando revisão técnica. |
| Testing | Item em validação. |
| Done | Item concluído conforme a Definition of Done. |

Impedimentos devem ser identificados
por um campo ou label específico.

## 8. Workflow Transitions

```mermaid
flowchart LR
    A[Backlog] --> B[Ready]
    B --> C[In Progress]
    C --> D[In Review]
    D --> E[Testing]
    E --> F[Done]
    D --> C
    E --> C
```

Itens podem retornar ao desenvolvimento
quando forem identificadas falhas.

## 9. Custom Fields

| Field | Type | Purpose |
|-------|------|---------|
| Status | Single select | Estado atual do item. |
| Priority | Single select | Prioridade. |
| Estimate | Number | Estimativa em Story Points. |
| Sprint | Iteration | Sprint associada. |
| Area | Single select | Área técnica responsável. |
| Risk | Single select | Nível de risco. |
| Blocked | Single select | Existência de impedimento. |
| Start Date | Date | Data planejada de início. |
| Target Date | Date | Data planejada de conclusão. |

Utilizar também os campos nativos
de assignee, repository, labels e milestone.

Evitar duplicar informações existentes.

## 10. Priority Classification

| Priority | Description |
|----------|-------------|
| P0 - Critical | Problema crítico ou impedimento imediato. |
| P1 - High | Item de alta relevância para o produto. |
| P2 - Medium | Item importante, sem urgência imediata. |
| P3 - Low | Melhoria ou atividade de menor prioridade. |

A prioridade não representa
a complexidade da implementação.

## 11. Area Classification

| Area | Description |
|------|-------------|
| Frontend | Interface e experiência do usuário. |
| Backend | APIs e regras de negócio. |
| Database | Modelagem e persistência. |
| DevOps | Infraestrutura e automação. |
| Quality | Testes e qualidade. |
| Documentation | Documentação técnica. |
| Product | Requisitos e planejamento. |
| Design | Interface e identidade visual. |
| Security | Segurança da aplicação. |

## 12. Label Strategy

Examples:

```text
type:feature
type:bug
type:task
type:refactor
type:documentation

area:frontend
area:backend
area:database
area:devops
area:quality

blocked
technical-debt
good-first-issue
breaking-change
```

Labels devem possuir nomenclatura consistente.

Evitar duplicar campos personalizados
sem uma necessidade de filtragem no repositório.

## 13. Project Views

| View | Layout | Purpose |
|------|--------|---------|
| Product Backlog | Table | Gerenciar todos os itens. |
| Development Board | Board | Visualizar o fluxo de trabalho. |
| Current Sprint | Board | Acompanhar a Sprint atual. |
| Roadmap | Roadmap | Visualizar planejamento temporal. |
| Bugs | Table | Acompanhar defeitos. |
| Technical Debt | Table | Acompanhar melhorias técnicas. |
| Releases | Table | Organizar entregas por milestone. |

## 14. Product Backlog View

Recommended configuration:

- Layout: Table.
- Grouping: Priority.
- Sorting: According to backlog order.
- Visible fields: Status, Priority, Estimate, Area, Sprint.

A visualização deve permitir
a identificação dos próximos itens.

## 15. Development Board View

Recommended configuration:

- Layout: Board.
- Grouping: Status.
- Visible fields: Priority, Estimate, Area.
- Filter: According to product scope.

O quadro deve refletir
o estado real das atividades.

## 16. Current Sprint View

Recommended configuration:

- Layout: Board.
- Grouping: Status.
- Filter: sprint:@current
- Visible fields: Estimate, Priority, Assignee.

O nome do campo utilizado no filtro
deve corresponder ao campo de iteração configurado.

## 17. Roadmap View

Recommended configuration:

- Layout: Roadmap.
- Start date: Start Date.
- Target date: Target Date.
- Grouping: Milestone or product area.

O roadmap deve representar planejamento,
não compromissos imutáveis.

## 18. Sprint Configuration

Recommended iteration duration:

```text
2 weeks
```

Example:

```text
Sprint 01 - Foundation
Sprint 02 - Core Features
Sprint 03 - Price Analysis
Sprint 04 - Dashboard
Sprint 05 - Quality and Release
```

A configuração deve considerar
a capacidade real disponível.

## 19. Milestones

Milestones podem representar
objetivos ou releases do produto.

Examples:

```text
v0.1.0 - Project Foundation
v0.2.0 - Flight Search
v0.3.0 - Price Analysis
v0.4.0 - Dashboard
v1.0.0 - First Stable Release
```

Milestones representam entregas.

Sprints representam períodos de trabalho.

Uma milestone pode abranger várias Sprints.

## 20. Issue Templates

Os projetos devem utilizar os templates
disponibilizados pela organização.

Examples:

```text
.github/ISSUE_TEMPLATE/
├── bug.yml
├── documentation.yml
├── feature.yml
├── refactor.yml
└── task.yml
```

Templates específicos podem ser adicionados
conforme as necessidades do produto.

## 21. Issue Relationships

Utilizar relacionamentos para representar:

- Parent issues.
- Sub-issues.
- Dependencies.
- Blocking relationships.
- Related issues.

A hierarquia deve facilitar a organização
sem gerar níveis desnecessários.

## 22. Branch and Issue Integration

Branches devem possuir referências
às respectivas issues quando aplicável.

Examples:

```text
feature/42-flight-search
fix/57-price-validation
docs/63-api-documentation
refactor/71-price-service
```

A nomenclatura deve respeitar
o padrão de Git Flow da organização.

## 23. Pull Request Integration

Pull Requests devem referenciar
as issues relacionadas.

Example:

```text
Related to #42
```

Para fechamento automático quando aplicável:

```text
Closes #42
```

O fechamento automático por palavras-chave
depende da integração à branch padrão.

A issue somente deve ser considerada Done
quando atender à Definition of Done.

## 24. Project Automations

Automações recomendadas:

| Event | Action |
|-------|--------|
| Issue added | Set initial status to Backlog. |
| Issue assigned | Evaluate readiness for development. |
| Pull Request opened | Move related work to In Review when appropriate. |
| Validation failed | Return item to In Progress. |
| Definition of Done satisfied | Move item to Done. |
| Issue reopened | Return item to an appropriate active status. |

Algumas automações podem exigir GitHub Actions
ou integração com a API do GitHub Projects.

A conclusão automática não deve ignorar
os critérios de qualidade.

## 25. Work in Progress

Limitar a quantidade de atividades simultâneas.

Recommended initial limits for individual projects:

| Status | WIP Limit |
|--------|-----------|
| In Progress | 2 |
| In Review | 2 |
| Testing | 2 |

Os limites são orientações iniciais
e podem ser ajustados conforme o fluxo.

GitHub Projects pode exigir acompanhamento
manual ou automação adicional desses limites.

## 26. Blocked Items

Itens bloqueados devem registrar:

- Motivo do impedimento.
- Dependência relacionada.
- Próxima ação necessária.
- Data de identificação.

O impedimento deve permanecer visível
até sua resolução.

## 27. Project Insights

Indicadores recomendados:

- Items by status.
- Items by priority.
- Completed items.
- Sprint progress.
- Work in progress.
- Blocked items.
- Cycle time.
- Lead time.

A disponibilidade dos indicadores depende
dos recursos e configurações do GitHub Projects.

Métricas adicionais podem exigir coleta
por API ou ferramentas externas.

## 28. Quality Requirements

- Issues devem possuir informações suficientes.
- O status deve refletir o progresso real.
- Prioridades devem permanecer atualizadas.
- Pull Requests devem possuir rastreabilidade.
- Impedimentos devem ser registrados.
- Itens concluídos devem atender à Definition of Done.

## 29. Anti-patterns

Evitar:

- Criar issues sem descrição.
- Manter atividades fora do backlog sem justificativa.
- Utilizar status desatualizados.
- Criar campos sem finalidade.
- Marcar itens incompletos como Done.
- Duplicar issues.
- Confundir milestones com Sprints.
- Automatizar decisões que exigem validação.

## 30. Related Documents

- [Scrum](./scrum.md)
- [User Stories](./user-stories.md)
- [Definition of Ready](./definition-of-ready.md)
- [Definition of Done](./definition-of-done.md)
- [Estimation](./estimation.md)
- [Metrics](./metrics.md)
- [Git Flow](../version-control/git-flow.md)

## 31. References

- [GitHub Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects)
- [GitHub Issues](https://docs.github.com/en/issues)
- [GitHub Actions](https://docs.github.com/en/actions)

---

Dev Studio | Engineering Handbook