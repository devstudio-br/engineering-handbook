
# Scrum

## 1. Overview

Este documento estabelece as práticas de gerenciamento
ágil adotadas pelos projetos da Dev Studio.

A organização utiliza Scrum como referência para
o planejamento, desenvolvimento e entrega incremental
de produtos de software.

Projetos individuais podem utilizar uma abordagem
inspirada no Scrum, adaptando suas práticas ao contexto
e à disponibilidade de recursos.

## 2. Objectives

- Organizar o desenvolvimento dos produtos.
- Entregar valor de maneira incremental.
- Priorizar funcionalidades relevantes.
- Facilitar a identificação de impedimentos.
- Aumentar a transparência do desenvolvimento.
- Reduzir riscos.
- Promover melhoria contínua.
- Garantir rastreabilidade das entregas.

## 3. Scrum Pillars

| Pillar | Description |
|--------|-------------|
| Transparency | Tornar o trabalho e seus resultados visíveis. |
| Inspection | Avaliar regularmente o progresso e os resultados. |
| Adaptation | Ajustar processos conforme as necessidades identificadas. |

## 4. Scrum Values

- Commitment.
- Focus.
- Openness.
- Respect.
- Courage.

Esses valores devem orientar as decisões
e os processos de desenvolvimento.

## 5. Scrum Accountabilities

| Accountability | Responsibility |
|----------------|----------------|
| Product Owner | Maximizar o valor do produto e gerenciar o Product Backlog. |
| Scrum Master | Promover a efetividade do Scrum Team e apoiar a aplicação do Scrum. |
| Developers | Planejar e construir incrementos de software utilizáveis. |

## 6. Individual Project Adaptation

Nos projetos individuais da Dev Studio,
o responsável pelo produto poderá desempenhar
atividades relacionadas a:

- Product Management.
- Requirements Analysis.
- Project Planning.
- Software Development.
- Quality Assurance.
- DevOps.
- Technical Documentation.

Essa adaptação não representa a existência
de um Scrum Team completo.

As práticas devem ser utilizadas para organizar
o trabalho sem introduzir burocracia desnecessária.

## 7. Product Vision

Cada produto deve possuir uma visão documentada.

A visão deve apresentar:

- Problema identificado.
- Público-alvo.
- Proposta de valor.
- Objetivos do produto.
- Principais funcionalidades.
- Restrições.
- Resultados esperados.

### FareRadar Example

| Attribute | Description |
|-----------|-------------|
| Product | FareRadar |
| Problem | Dificuldade de identificar preços vantajosos de passagens aéreas. |
| Target Audience | Pessoas interessadas em acompanhar preços de passagens. |
| Value Proposition | Apoiar decisões por meio de análises e históricos de preços. |
| Product Goal | Disponibilizar uma plataforma de análise de preços de passagens aéreas. |

## 8. Scrum Artifacts

| Artifact | Commitment |
|----------|------------|
| Product Backlog | Product Goal |
| Sprint Backlog | Sprint Goal |
| Increment | Definition of Done |

Os artefatos devem permanecer atualizados
e representar o estado real do produto.

## 9. Product Backlog

O Product Backlog representa uma lista ordenada
do trabalho necessário para melhorar o produto.

Pode incluir:

- Epics.
- User Stories.
- Features.
- Bugs.
- Technical Tasks.
- Refactoring.
- Documentation.
- Security Improvements.
- Technical Debt.

Os itens devem ser priorizados conforme
valor, risco, dependências e objetivos.

## 10. Sprint Backlog

O Sprint Backlog contém:

- Sprint Goal.
- Itens selecionados do Product Backlog.
- Plano para entregar o incremento.

O Sprint Backlog pode ser atualizado
durante a execução da Sprint.

## 11. Increment

Um incremento representa uma evolução
utilizável do produto.

Cada incremento deve:

- Integrar-se aos incrementos anteriores.
- Atender aos critérios de aceitação.
- Respeitar a Definition of Done.
- Possuir qualidade suficiente para utilização.

Um incremento pode ser disponibilizado
antes do encerramento da Sprint.

## 12. Sprint Duration

A duração inicial recomendada para
os projetos da Dev Studio é de duas semanas.

| Attribute | Default |
|-----------|---------|
| Sprint Duration | 2 weeks |
| Sprint Planning | Beginning of Sprint |
| Progress Review | Daily or according to availability |
| Sprint Review | End of Sprint |
| Retrospective | End of Sprint |

A duração pode ser adaptada ao contexto,
respeitando o limite de um mês do Scrum.

## 13. Scrum Events

```mermaid
flowchart TD
    A[Product Backlog] --> B[Sprint Planning]
    B --> C[Sprint Backlog]
    C --> D[Sprint Execution]
    D --> E[Daily Scrum]
    E --> D
    D --> F[Increment]
    F --> G[Sprint Review]
    G --> H[Sprint Retrospective]
    H --> A
```

O refinamento do backlog é uma atividade contínua,
não um evento formal adicional do Scrum.

## 14. Sprint Planning

O planejamento deve responder:

- Por que esta Sprint é importante?
- O que pode ser entregue nesta Sprint?
- Como o trabalho será realizado?

Activities:

- Revisar o Product Backlog.
- Identificar prioridades.
- Verificar dependências.
- Avaliar capacidade disponível.
- Definir o Sprint Goal.
- Selecionar os itens da Sprint.

## 15. Sprint Goal

Cada Sprint deve possuir um objetivo claro.

Example:

```text
Sprint 01 - Project Foundation

Goal:
Estabelecer a estrutura inicial do FareRadar,
incluindo arquitetura, banco de dados,
containerização e pipeline de integração contínua.
```

O objetivo deve representar um resultado,
não apenas uma lista de atividades.

## 16. Daily Scrum

No Scrum, o Daily Scrum é um evento
de 15 minutos para os Developers.

Em projetos individuais, pode ser substituído
por uma revisão pessoal de progresso.

Perguntas opcionais:

- O que foi concluído?
- Qual será a próxima atividade?
- Existem impedimentos?
- O Sprint Goal permanece alcançável?

Registrar impedimentos relevantes no GitHub Projects.

## 17. Backlog Refinement

O refinamento deve considerar:

- Clareza dos requisitos.
- Critérios de aceitação.
- Dependências.
- Estimativas.
- Priorização.
- Riscos.
- Divisão de itens complexos.

A Definition of Ready pode apoiar
a preparação dos itens.

## 18. Sprint Review

A Sprint Review deve avaliar:

- Incrementos entregues.
- Funcionalidades concluídas.
- Resultados dos testes.
- Objetivos alcançados.
- Feedback disponível.
- Possíveis alterações no Product Backlog.

A revisão deve priorizar os resultados
do produto, não apenas atividades executadas.

## 19. Sprint Retrospective

A retrospectiva deve identificar
oportunidades de melhoria.

Modelo recomendado:

| Category | Question |
|----------|----------|
| Start | O que devemos começar a fazer? |
| Stop | O que devemos deixar de fazer? |
| Continue | O que devemos continuar fazendo? |

Melhorias relevantes devem ser registradas
como ações para as próximas Sprints.

## 20. Sprint Workflow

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

Itens bloqueados devem permanecer identificados
por um indicador de impedimento.

## 21. FareRadar Sprint Example

| Issue | Description | Estimate |
|-------|-------------|----------|
| FR-001 | Define initial requirements | 3 SP |
| FR-002 | Configure frontend architecture | 3 SP |
| FR-003 | Configure backend architecture | 5 SP |
| FR-004 | Configure database | 3 SP |
| FR-005 | Configure Docker Compose | 3 SP |
| FR-006 | Configure CI pipeline | 5 SP |

Os valores são ilustrativos e não representam
estimativas previamente validadas.

## 22. Sprint Documentation

Cada Sprint pode registrar:

- Sprint Goal.
- Planned scope.
- Completed work.
- Pending work.
- Identified risks.
- Review results.
- Retrospective actions.
- Relevant metrics.

O registro pode ser mantido no GitHub Projects
ou na documentação do produto.

## 23. Quality Requirements

- O backlog deve permanecer atualizado.
- Cada Sprint deve possuir um objetivo.
- Itens devem possuir critérios verificáveis.
- Impedimentos devem ser identificados.
- Incrementos devem respeitar a Definition of Done.
- Melhorias devem ser acompanhadas.

## 24. Anti-patterns

Evitar:

- Criar Sprints sem objetivos.
- Alterar prioridades continuamente sem avaliação.
- Considerar atividades incompletas como concluídas.
- Utilizar métricas para simular produtividade.
- Criar cerimônias sem propósito.
- Ignorar feedback e retrospectivas.
- Confundir quantidade de tarefas com valor entregue.

## 25. Related Documents

- [GitHub Projects](./github-projects.md)
- [User Stories](./user-stories.md)
- [Definition of Ready](./definition-of-ready.md)
- [Definition of Done](./definition-of-done.md)
- [Estimation](./estimation.md)
- [Metrics](./metrics.md)

## 26. References

- [The Scrum Guide](https://scrumguides.org/)
- [Agile Manifesto](https://agilemanifesto.org/)
- [Scrum.org](https://www.scrum.org/)

---

Dev Studio | Engineering Handbook