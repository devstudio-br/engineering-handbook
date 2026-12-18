
# Metrics

## 1. Overview

Este documento estabelece os indicadores utilizados
para acompanhar o gerenciamento, qualidade e entrega
dos produtos da Dev Studio.

As métricas devem apoiar decisões
e promover melhoria contínua.

## 2. Objectives

- Acompanhar o progresso dos projetos.
- Melhorar previsibilidade.
- Identificar gargalos.
- Avaliar qualidade.
- Monitorar estabilidade das entregas.
- Identificar oportunidades de melhoria.
- Garantir transparência.

## 3. Measurement Principles

Métricas devem ser:

- Relevant.
- Measurable.
- Consistent.
- Traceable.
- Actionable.
- Contextualized.

Não utilizar métricas isoladas
como representação absoluta de produtividade.

## 4. Metric Categories

| Category | Purpose |
|----------|---------|
| Agile Metrics | Acompanhar planejamento e Sprints. |
| Flow Metrics | Avaliar o fluxo de trabalho. |
| Quality Metrics | Avaliar testes e qualidade técnica. |
| DevOps Metrics | Avaliar entrega e estabilidade. |
| Product Metrics | Avaliar resultados e valor entregue. |

## 5. Sprint Velocity

Representa a soma dos Story Points
dos itens concluídos durante uma Sprint.

```text
Velocity = Sum of completed Story Points
```

Example:

| Sprint | Completed Points |
|--------|------------------|
| Sprint 01 | 13 |
| Sprint 02 | 18 |
| Sprint 03 | 16 |
| Sprint 04 | 17 |

Average:

```text
(13 + 18 + 16 + 17) / 4 = 16 SP
```

Velocity deve apoiar previsões,
não metas individuais de produtividade.

## 6. Sprint Completion Rate

Representa a proporção do trabalho inicialmente
planejado que foi concluído.

```text
Completion Rate =
    Completed Planned Points / Initially Planned Points * 100
```

Example:

```text
Planned: 20 SP
Completed from planned scope: 17 SP

Completion Rate: 85%
```

Trabalho adicionado durante a Sprint
deve ser acompanhado separadamente.

## 7. Burndown Chart

Representa a quantidade de trabalho restante
ao longo da Sprint.

| Day | Ideal Remaining | Actual Remaining |
|-----|-----------------|------------------|
| Start | 20 | 20 |
| Day 2 | 16 | 17 |
| Day 4 | 12 | 14 |
| Day 6 | 8 | 11 |
| Day 8 | 4 | 8 |
| End | 0 | 3 |

O gráfico auxilia na identificação
de desvios e impedimentos.

Mudanças de escopo devem ser consideradas
durante a interpretação.

## 8. Burnup Chart

Representa o trabalho concluído
em relação ao escopo total.

Pode auxiliar na identificação
de alterações de escopo.

| Sprint | Completed Scope | Total Scope |
|--------|-----------------|-------------|
| Sprint 01 | 13 | 60 |
| Sprint 02 | 31 | 65 |
| Sprint 03 | 47 | 70 |
| Sprint 04 | 64 | 70 |

## 9. Lead Time

Representa o tempo decorrido
entre a entrada de uma demanda no sistema
e sua conclusão.

```text
Lead Time = Completion Date - Request Date
```

O ponto inicial deve ser definido
de maneira consistente.

## 10. Cycle Time

Representa o tempo decorrido
entre o início efetivo do trabalho
e sua conclusão.

```text
Cycle Time = Completion Date - Work Start Date
```

Inclui períodos de espera
após o início do trabalho.

## 11. Lead Time vs Cycle Time

```mermaid
flowchart LR
    A[Issue Created] --> B[Backlog]
    B --> C[Work Started]
    C --> D[Development]
    D --> E[Review and Testing]
    E --> F[Done]
```

| Metric | Start | End |
|--------|-------|-----|
| Lead Time | Request or issue creation | Done |
| Cycle Time | Work started | Done |

Utilizar datas reais de transição.

Datas planejadas não devem substituir
timestamps de execução.

## 12. Throughput

Representa a quantidade de itens concluídos
durante um período.

```text
Throughput = Completed Items / Period
```

Example:

```text
Completed items: 12
Period: 2 weeks

Throughput: 12 items per Sprint
```

Considerar diferenças de tamanho
e natureza dos itens.

## 13. Work in Progress

WIP representa a quantidade de itens
iniciados e ainda não concluídos.

Example:

```text
In Progress: 2
In Review: 1
Testing: 2

Total WIP: 5
```

WIP elevado pode indicar
sobrecarga ou gargalos.

## 14. Work Item Age

Representa o tempo decorrido
desde o início de um item ainda não concluído.

```text
Work Item Age = Current Date - Work Start Date
```

Pode auxiliar na identificação
de atividades que permanecem abertas
por períodos excessivos.

## 15. Blocked Time

Representa o tempo durante o qual
uma atividade permaneceu impedida.

```text
Blocked Time = Sum of blocked intervals
```

Registrar início e resolução
dos impedimentos relevantes.

## 16. Cumulative Flow Diagram

O Cumulative Flow Diagram permite visualizar
a distribuição de atividades ao longo do tempo.

Pode auxiliar na identificação de:

- Increasing backlog.
- Excessive WIP.
- Review bottlenecks.
- Testing bottlenecks.
- Delivery stability.

A interpretação deve considerar
o contexto do produto.

## 17. Quality Metrics

| Metric | Purpose |
|--------|---------|
| Code Coverage | Identificar código exercitado pelos testes. |
| Test Pass Rate | Acompanhar resultados dos testes. |
| Defect Count | Monitorar defeitos identificados. |
| Escaped Defects | Identificar defeitos encontrados após entrega. |
| Reopened Issues | Avaliar itens que exigiram nova intervenção. |
| Flaky Tests | Identificar testes instáveis. |
| Critical Vulnerabilities | Acompanhar riscos conhecidos. |

## 18. Test Pass Rate

```text
Test Pass Rate =
    Passed Tests / Executed Tests * 100
```

Example:

```text
Executed: 150
Passed: 150

Test Pass Rate: 100%
```

Testes ignorados devem ser acompanhados
separadamente.

## 19. Defect Escape Rate

Representa a proporção de defeitos
identificados após uma entrega.

```text
Defect Escape Rate =
    Post-release Defects / Total Identified Defects * 100
```

O período e o conjunto de releases
devem ser definidos consistentemente.

## 20. Reopened Issue Rate

```text
Reopened Issue Rate =
    Unique Reopened Issues / Completed Issues * 100
```

Utilizar uma coorte de itens concluídos
e um período de observação definido.

Reaberturas podem indicar problemas
de entendimento, implementação ou validação.

## 21. DevOps Metrics

A Dev Studio utiliza as métricas DORA
como referência para avaliar a entrega de software.

| Metric | Purpose |
|--------|---------|
| Deployment Frequency | Frequência de deployments em produção. |
| Change Lead Time | Tempo entre alterações de código e produção. |
| Change Failure Rate | Proporção de deployments que causam falhas. |
| Failed Deployment Recovery Time | Tempo para recuperação de deployments com falha. |
| Deployment Rework Rate | Proporção de deployments não planejados para corrigir problemas de produção. |

## 22. Deployment Frequency

```text
Deployment Frequency =
    Successful Production Deployments / Period
```

Registrar a frequência
conforme a estratégia de entrega.

Projetos sem ambiente de produção
devem registrar a métrica como não aplicável.

## 23. Change Lead Time

Representa o tempo entre o commit
e sua disponibilização em produção.

```text
Change Lead Time =
    Production Deployment Time - Commit Time
```

Não confundir com o Lead Time
de gerenciamento de demandas.

## 24. Change Failure Rate

```text
Change Failure Rate =
    Failed Production Deployments /
    Total Production Deployments * 100
```

Considerar deployments que exigiram
intervenção imediata, rollback ou correção.

## 25. Failed Deployment Recovery Time

Representa o tempo necessário
para recuperar o serviço após uma falha
causada por deployment.

```text
Recovery Time =
    Service Restoration Time - Failure Start Time
```

Definir critérios consistentes
para início da falha e recuperação.

## 26. Deployment Rework Rate

```text
Deployment Rework Rate =
    Unplanned Corrective Deployments /
    Total Production Deployments * 100
```

A métrica deve identificar retrabalho
decorrente de problemas em produção.

## 27. CI/CD Metrics

| Metric | Description |
|--------|-------------|
| Pipeline Success Rate | Proporção de pipelines aprovados. |
| Pipeline Duration | Tempo de execução do pipeline. |
| Build Duration | Tempo necessário para construção. |
| Test Duration | Tempo de execução dos testes. |
| Deployment Duration | Tempo necessário para publicação. |

## 28. Product Metrics

Métricas devem considerar
os objetivos de cada produto.

### FareRadar

- Successful flight searches.
- Price history availability.
- Search response time.
- Price alert delivery rate.

### Tasker

- Resolved requests.
- Average resolution time.
- Open requests.
- SLA compliance, when defined.

### Maply

- Successful financial registrations.
- Budget tracking usage.
- Financial calculation accuracy.
- User goal tracking.

Os indicadores devem respeitar
privacidade e minimização de dados.

## 29. Metric Sources

| Source | Metrics |
|--------|---------|
| GitHub Projects | Status, estimates, Sprints and backlog. |
| GitHub Issues | Demand history and relationships. |
| GitHub Actions | Pipeline and test results. |
| Coverage Reports | Code coverage. |
| Deployment History | Deployment metrics. |
| Application Monitoring | Operational metrics. |

Indicadores históricos podem exigir
coleta por API, eventos ou registros adicionais.

## 30. Metric Definition

Cada métrica deve possuir:

- Name.
- Purpose.
- Calculation method.
- Data source.
- Measurement period.
- Responsible person.
- Target, when applicable.
- Known limitations.

Quando não houver dados suficientes,
registrar N/A em vez de inventar resultados.

## 31. Initial Quality Targets

| Metric | Target |
|--------|--------|
| Required Tests Passed | 100% |
| Global Line Coverage | >= 80% |
| Domain Line Coverage | >= 90% |
| Global Branch Coverage | >= 75% |
| Domain Branch Coverage | >= 85% |
| Critical Unresolved Vulnerabilities | 0 |
| Required Health Checks Passed | 100% |

Metas de Velocity, Lead Time e frequência
de deployments devem ser definidas
após a coleta de dados reais.

## 32. Review Frequency

| Metric Category | Review Frequency |
|-----------------|------------------|
| Sprint Metrics | Every Sprint |
| Flow Metrics | Every Sprint |
| Quality Metrics | Every Pull Request or pipeline |
| DevOps Metrics | Every release or monthly |
| Product Metrics | According to product objectives |

## 33. Sprint Report

Recommended template:

```markdown
# Sprint Report

## Sprint Information

- Sprint:
- Period:
- Sprint Goal:

## Delivery

- Planned Story Points:
- Completed Planned Story Points:
- Additional Scope:
- Completed Issues:
- Pending Issues:

## Flow Metrics

- Average Lead Time:
- Average Cycle Time:
- Blocked Items:

## Quality Metrics

- Tests Passed:
- Code Coverage:
- Identified Defects:

## Review

- Delivered functionality:
- Goal achieved:
- Feedback:

## Retrospective

- What worked:
- What should improve:
- Next actions:
```

## 34. Metric Interpretation

Métricas devem ser analisadas em conjunto.

Examples:

- Velocity elevada não garante qualidade.
- Cobertura elevada não garante bons testes.
- Cycle Time reduzido não garante valor entregue.
- Frequência de deployments elevada não garante estabilidade.

A análise deve considerar
resultados, contexto e tendências.

## 35. Anti-patterns

Evitar:

- Utilizar métricas fictícias.
- Manipular estimativas.
- Comparar pessoas por quantidade de commits.
- Utilizar linhas de código como produtividade.
- Ignorar alterações de escopo.
- Comparar equipes apenas pela Velocity.
- Criar metas sem dados históricos.
- Coletar dados sem finalidade.
- Confundir correlação com causalidade.

## 36. Related Documents

- [Scrum](./scrum.md)
- [GitHub Projects](./github-projects.md)
- [Estimation](./estimation.md)
- [Definition of Done](./definition-of-done.md)
- [Code Coverage](../quality/code-coverage.md)
- [CI/CD](../devops/ci-cd.md)

## 37. References

- [DORA](https://dora.dev/)
- [Scrum Guide](https://scrumguides.org/)
- [Agile Alliance](https://agilealliance.org/)
- [GitHub Projects](https://docs.github.com/en/issues/planning-and-tracking-with-projects)

---

Dev Studio | Engineering Handbook