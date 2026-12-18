
# Estimation

## 1. Overview

Este documento estabelece os padrões de estimativa
de atividades nos projetos da Dev Studio.

A organização utiliza Story Points como referência
para estimativas relativas de trabalho.

## 2. Objectives

- Apoiar o planejamento.
- Avaliar complexidade.
- Identificar incertezas.
- Melhorar previsibilidade.
- Facilitar a seleção de itens.
- Identificar atividades excessivamente grandes.

## 3. Estimation Principles

Estimativas devem considerar:

- Implementation effort.
- Technical complexity.
- Uncertainty.
- Dependencies.
- Risks.
- Testing requirements.
- Documentation requirements.

Estimativas representam previsões,
não garantias de prazo.

## 4. Story Points

Story Points representam uma medida relativa
do tamanho de um item de trabalho.

Não representam diretamente horas,
dias ou quantidade de linhas de código.

## 5. Estimation Scale

Utilizar uma sequência de Fibonacci modificada.

| Points | Classification | Description |
|--------|----------------|-------------|
| 1 | Minimal | Alteração pequena e conhecida. |
| 2 | Simple | Atividade simples e previsível. |
| 3 | Low | Implementação de baixa complexidade. |
| 5 | Moderate | Atividade com múltiplas etapas. |
| 8 | High | Complexidade ou incerteza relevante. |
| 13 | Very High | Atividade extensa que deve ser avaliada. |
| 21 | Excessive | Candidato à divisão ou investigação. |
| ? | Unknown | Informações insuficientes para estimativa. |

Os valores devem ser calibrados
com base no contexto do produto.

## 6. Reference Stories

Utilizar atividades conhecidas
como referência para estimativas futuras.

Example:

| Activity | Reference Estimate |
|----------|--------------------|
| Update README section | 1 SP |
| Implement simple validation | 2 SP |
| Implement basic CRUD endpoint | 3 SP |
| Implement flight search workflow | 5 SP |
| Implement historical price analysis | 8 SP |

Os valores são exemplos iniciais,
não classificações universais.

## 7. Estimation Workflow

```mermaid
flowchart TD
    A[Backlog Item] --> B[Review Requirements]
    B --> C[Identify Dependencies]
    C --> D[Evaluate Complexity]
    D --> E[Evaluate Uncertainty]
    E --> F[Compare Reference Stories]
    F --> G[Assign Estimate]
    G --> H{Size Acceptable?}
    H -->|Yes| I[Ready for Planning]
    H -->|No| J[Split or Investigate]
    J --> B
```

## 8. Planning Poker

Planning Poker pode ser utilizado
quando houver múltiplos participantes.

Process:

1. Apresentar o item.
2. Esclarecer dúvidas.
3. Selecionar estimativas individualmente.
4. Revelar estimativas simultaneamente.
5. Discutir divergências.
6. Reavaliar a estimativa.
7. Registrar o resultado.

## 9. Individual Estimation

Em projetos individuais:

- Revisar critérios de aceitação.
- Comparar atividades semelhantes.
- Avaliar complexidade técnica.
- Considerar testes e documentação.
- Registrar incertezas.
- Revisar a estimativa antes do início, se necessário.

Não simular consenso ou participação
de uma equipe inexistente.

## 10. Estimation Factors

| Factor | Considerations |
|--------|----------------|
| Complexity | Regras, algoritmos e arquitetura. |
| Effort | Volume de trabalho necessário. |
| Uncertainty | Informações ou tecnologias desconhecidas. |
| Dependencies | Serviços e atividades relacionadas. |
| Quality | Testes, revisão e documentação. |
| Risk | Possibilidade e impacto de problemas. |

A avaliação deve ser relativa,
sem fórmulas artificiais obrigatórias.

## 11. Large Items

Itens com estimativas elevadas
devem ser avaliados para divisão.

Example:

```text
Implement complete price monitoring platform - 21 SP
```

Possible decomposition:

```text
Search flight routes - 5 SP
Display current prices - 3 SP
Display historical prices - 5 SP
Classify current prices - 5 SP
Configure price alerts - 8 SP
```

A soma das estimativas após a divisão
não precisa ser igual à estimativa inicial.

## 12. Technical Spikes

Spikes são investigações com tempo limitado.

Examples:

- Evaluate flight data providers.
- Compare database strategies.
- Validate external API limitations.
- Investigate deployment options.

O resultado deve reduzir incertezas
e apoiar decisões futuras.

Spikes podem utilizar timeboxes
em horas ou dias.

## 13. Sprint Capacity

O planejamento deve considerar:

- Disponibilidade real.
- Compromissos externos.
- Feriados.
- Atividades de manutenção.
- Impedimentos.
- Histórico de entregas.

Evitar planejar com base
em uma capacidade idealizada.

## 14. Velocity

Velocity representa a soma dos Story Points
dos itens concluídos em uma Sprint.

Example:

| Sprint | Completed Points |
|--------|------------------|
| Sprint 01 | 13 |
| Sprint 02 | 18 |
| Sprint 03 | 16 |
| Sprint 04 | 17 |

Average Velocity:

```text
(13 + 18 + 16 + 17) / 4 = 16 SP
```

A média pode apoiar o planejamento
de Sprints futuras.

## 15. Forecasting

Example:

```text
Remaining backlog: 64 SP
Historical average velocity: 16 SP

Initial forecast: approximately 4 Sprints
```

A previsão deve considerar
mudanças de escopo, disponibilidade e incertezas.

Não deve ser apresentada como prazo garantido.

## 16. Priority vs Estimation

| Priority | Estimate | Interpretation |
|----------|----------|----------------|
| High | 2 SP | Alto valor e baixo esforço. |
| High | 13 SP | Alto valor e esforço relevante. |
| Low | 1 SP | Baixo valor e esforço reduzido. |
| Low | 8 SP | Baixo valor e esforço relevante. |

Prioridade e estimativa
representam dimensões diferentes.

## 17. Estimation and GitHub Projects

Utilizar o campo numérico:

```text
Estimate
```

Valores recomendados:

```text
1, 2, 3, 5, 8, 13, 21
```

Itens ainda não estimados
devem permanecer com o campo vazio.

## 18. Re-estimation

Estimativas podem ser revisadas
quando novas informações alterarem
o entendimento do trabalho.

Evitar alterar estimativas retroativamente
para melhorar indicadores históricos.

Mudanças relevantes devem ser registradas.

## 19. Incomplete Work

Itens incompletos não devem contribuir
para a Velocity da Sprint.

O trabalho restante deve ser reavaliado
durante o planejamento seguinte.

Não contabilizar os mesmos pontos
mais de uma vez.

## 20. Alternative Estimation Methods

| Method | Application |
|--------|-------------|
| T-shirt Sizes | Estimativas iniciais de alto nível. |
| Story Points | Estimativa relativa de itens. |
| Timeboxing | Investigações e atividades com limite de tempo. |
| Throughput | Previsões baseadas em quantidade de itens concluídos. |

A estratégia pode variar
conforme a maturidade do produto.

## 21. Quality Requirements

- Estimativas devem considerar qualidade.
- Incertezas devem ser registradas.
- Atividades grandes devem ser avaliadas.
- Capacidade real deve ser considerada.
- Previsões devem explicitar limitações.
- Métricas históricas não devem ser manipuladas.

## 22. Anti-patterns

Evitar:

- Converter Story Points diretamente em horas.
- Comparar Velocity entre equipes.
- Utilizar estimativas como metas de produtividade.
- Aumentar pontos artificialmente.
- Ignorar testes e documentação.
- Estimar itens incompreensíveis.
- Tratar previsões como garantias.

## 23. Related Documents

- [Scrum](./scrum.md)
- [GitHub Projects](./github-projects.md)
- [User Stories](./user-stories.md)
- [Definition of Ready](./definition-of-ready.md)
- [Metrics](./metrics.md)

## 24. References

- [Agile Alliance](https://agilealliance.org/)
- [Scrum.org](https://www.scrum.org/)
- [Scrum Guide](https://scrumguides.org/)

---

Dev Studio | Engineering Handbook