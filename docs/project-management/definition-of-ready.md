
# Definition of Ready

## 1. Overview

Este documento estabelece os critérios utilizados
pela Dev Studio para identificar itens suficientemente
preparados para desenvolvimento.

Definition of Ready (DoR) é uma prática complementar
de gerenciamento ágil.

Não representa um artefato ou compromisso
formal obrigatório do Scrum.

## 2. Objectives

- Reduzir ambiguidades.
- Identificar dependências.
- Melhorar o planejamento.
- Reduzir retrabalho.
- Facilitar estimativas.
- Garantir entendimento dos requisitos.
- Identificar riscos antecipadamente.

## 3. Readiness Principles

Um item deve possuir informações suficientes
para permitir seu desenvolvimento responsável.

Não é necessário eliminar todas as incertezas
antes de iniciar uma atividade.

A DoR deve apoiar o fluxo,
não criar barreiras burocráticas.

## 4. Readiness Workflow

```mermaid
flowchart TD
    A[Backlog Item] --> B[Refinement]
    B --> C[Review Requirements]
    C --> D[Review Dependencies]
    D --> E[Estimate Work]
    E --> F{Ready?}
    F -->|Yes| G[Ready]
    F -->|No| B
    G --> H[Sprint Planning]
```

## 5. General Readiness Criteria

- [ ] Título claro.
- [ ] Descrição compreensível.
- [ ] Objetivo identificado.
- [ ] Escopo definido.
- [ ] Prioridade estabelecida.
- [ ] Critérios de aceitação definidos.
- [ ] Dependências identificadas.
- [ ] Riscos relevantes avaliados.
- [ ] Estimativa realizada, quando aplicável.
- [ ] Item possui tamanho adequado.
- [ ] Não existem impedimentos críticos conhecidos.

## 6. User Story Readiness

- [ ] Usuário ou stakeholder identificado.
- [ ] Necessidade descrita.
- [ ] Benefício esperado identificado.
- [ ] Critérios de aceitação verificáveis.
- [ ] Regras de negócio identificadas.
- [ ] Cenários relevantes compreendidos.
- [ ] História suficientemente pequena.

## 7. Bug Readiness

- [ ] Comportamento atual descrito.
- [ ] Comportamento esperado descrito.
- [ ] Ambiente identificado.
- [ ] Evidências disponíveis, quando possível.
- [ ] Passos de reprodução registrados, quando conhecidos.
- [ ] Impacto avaliado.
- [ ] Prioridade estabelecida.

Bugs críticos podem exigir investigação
mesmo quando ainda não forem reproduzíveis.

## 8. Technical Task Readiness

- [ ] Objetivo técnico identificado.
- [ ] Justificativa documentada.
- [ ] Escopo compreensível.
- [ ] Dependências identificadas.
- [ ] Resultado esperado definido.
- [ ] Estratégia de validação identificada.

## 9. Refactoring Readiness

- [ ] Problema estrutural identificado.
- [ ] Benefício esperado documentado.
- [ ] Comportamento que deve ser preservado identificado.
- [ ] Impacto técnico avaliado.
- [ ] Estratégia de testes definida.

## 10. Documentation Readiness

- [ ] Documento ou seção identificada.
- [ ] Público-alvo identificado.
- [ ] Objetivo definido.
- [ ] Informações necessárias disponíveis.
- [ ] Critérios de conclusão definidos.

## 11. DevOps Task Readiness

- [ ] Serviço ou ambiente identificado.
- [ ] Configuração esperada definida.
- [ ] Dependências identificadas.
- [ ] Requisitos de segurança avaliados.
- [ ] Estratégia de validação definida.
- [ ] Impacto operacional avaliado.

## 12. Spike Readiness

Atividades de investigação devem possuir:

- [ ] Pergunta ou problema definido.
- [ ] Objetivo da investigação.
- [ ] Limite de tempo.
- [ ] Resultado esperado.
- [ ] Forma de documentação da decisão.

## 13. FareRadar Example

Issue:

```text
Implement historical flight price visualization
```

| Criterion | Status |
|-----------|--------|
| User Story | Ready |
| Acceptance Criteria | Ready |
| Business Rules | Ready |
| API Contract | Ready |
| UI Reference | Ready |
| Database Dependency | Pending |
| Estimation | Ready |

Resultado:

O item permanece no Backlog enquanto
a dependência necessária impedir
o desenvolvimento responsável.

## 14. Exceptions

Exceções podem ocorrer em:

- Critical incidents.
- Security vulnerabilities.
- Emergency hotfixes.
- Time-boxed investigations.

A ausência de informações deve ser registrada.

Os critérios devem ser complementados
assim que possível.

## 15. GitHub Projects Integration

Itens que atendem aos critérios aplicáveis
podem ser movidos para Ready.

Itens que ainda precisam de refinamento
devem permanecer no Backlog.

Caso novas informações invalidem a preparação,
o item pode retornar ao refinamento.

## 16. Definition of Ready vs Definition of Done

| Definition of Ready | Definition of Done |
|---------------------|--------------------|
| Avalia preparação. | Avalia conclusão. |
| Aplicada antes do desenvolvimento. | Aplicada ao incremento entregue. |
| Verifica entendimento e dependências. | Verifica qualidade e resultados. |
| Prática complementar. | Compromisso formal do Increment no Scrum. |

## 17. Anti-patterns

Evitar:

- Exigir documentação excessiva.
- Bloquear investigações por falta de respostas.
- Aprovar histórias incompreensíveis.
- Ignorar dependências críticas.
- Utilizar estimativas como compromissos absolutos.
- Transformar a DoR em processo burocrático.

## 18. Related Documents

- [Scrum](./scrum.md)
- [GitHub Projects](./github-projects.md)
- [User Stories](./user-stories.md)
- [Definition of Done](./definition-of-done.md)
- [Estimation](./estimation.md)

## 19. References

- [Scrum Guide](https://scrumguides.org/)
- [Agile Alliance](https://agilealliance.org/)

---

Dev Studio | Engineering Handbook