
# Definition of Done

## 1. Overview

Este documento estabelece os critérios mínimos
de conclusão dos incrementos de software
desenvolvidos pela Dev Studio.

Definition of Done (DoD) representa uma descrição
formal do estado de um incremento quando ele atende
às medidas de qualidade exigidas pelo produto.

## 2. Objectives

- Garantir qualidade das entregas.
- Padronizar critérios de conclusão.
- Reduzir defeitos.
- Garantir rastreabilidade.
- Evitar entregas incompletas.
- Promover consistência técnica.
- Aumentar a confiabilidade das releases.

## 3. Completion Principles

Uma atividade não deve ser considerada concluída
apenas porque sua implementação foi finalizada.

O resultado deve ser:

- Functional.
- Tested.
- Integrated.
- Documented.
- Secure.
- Maintainable.
- Traceable.

## 4. Completion Workflow

```mermaid
flowchart TD
    A[Implementation Completed] --> B[Code Review]
    B --> C[Acceptance Criteria]
    C --> D[Automated Tests]
    D --> E[Quality Gates]
    E --> F[Documentation Review]
    F --> G{Definition of Done Satisfied?}
    G -->|No| H[Required Improvements]
    H --> B
    G -->|Yes| I[Done]
```

## 5. Functional Requirements

- [ ] Funcionalidade implementada.
- [ ] Critérios de aceitação atendidos.
- [ ] Regras de negócio respeitadas.
- [ ] Cenários de erro tratados.
- [ ] Comportamento esperado validado.
- [ ] Requisitos não funcionais aplicáveis atendidos.

## 6. Code Quality

- [ ] Clean Code aplicado.
- [ ] Princípios SOLID respeitados quando aplicáveis.
- [ ] Object Calisthenics avaliado conforme o padrão.
- [ ] Convenções de nomenclatura respeitadas.
- [ ] Responsabilidades bem definidas.
- [ ] Código desnecessário removido.
- [ ] Ausência de erros de lint.
- [ ] Verificação de tipos aprovada.

Exceções aos padrões devem possuir
justificativa técnica documentada.

## 7. Architecture

- [ ] Arquitetura do projeto respeitada.
- [ ] Dependências entre camadas adequadas.
- [ ] Regras de negócio corretamente isoladas.
- [ ] Contratos de API respeitados.
- [ ] Alterações arquiteturais relevantes documentadas.
- [ ] Ausência de dependências desnecessárias.

## 8. Testing

- [ ] Testes unitários relevantes implementados.
- [ ] Testes de integração implementados quando necessários.
- [ ] Testes E2E implementados para fluxos críticos.
- [ ] Cenários positivos e negativos validados.
- [ ] Testes de regressão aprovados.
- [ ] Todos os testes obrigatórios aprovados.

## 9. Code Coverage

| Metric | Default Target |
|--------|----------------|
| Global Lines | >= 80% |
| Global Statements | >= 80% |
| Global Functions | >= 80% |
| Global Branches | >= 75% |
| Domain Lines | >= 90% |
| Domain Branches | >= 85% |
| Required Tests Passed | 100% |

As metas seguem o documento de Code Coverage.

Exceções devem ser documentadas
e aprovadas conforme o risco.

## 10. Frontend Requirements

Quando aplicável:

- [ ] Interface implementada conforme requisitos.
- [ ] Layout responsivo validado.
- [ ] Estados de carregamento tratados.
- [ ] Estados vazios tratados.
- [ ] Mensagens de erro implementadas.
- [ ] Navegação validada.
- [ ] Critérios de acessibilidade aplicáveis atendidos.
- [ ] Integração com a API validada.

## 11. Backend Requirements

Quando aplicável:

- [ ] Regras de negócio implementadas.
- [ ] Entradas validadas.
- [ ] Tratamento de erros implementado.
- [ ] Contratos de API atualizados.
- [ ] Autenticação validada.
- [ ] Autorização validada.
- [ ] Operações de persistência testadas.
- [ ] Logs relevantes implementados.

## 12. Database Requirements

Quando aplicável:

- [ ] Modelagem revisada.
- [ ] Migrations versionadas.
- [ ] Restrições de integridade verificadas.
- [ ] Relacionamentos validados.
- [ ] Índices avaliados.
- [ ] Impacto sobre dados existentes analisado.
- [ ] Estratégia de recuperação definida.

## 13. Security Requirements

- [ ] Ausência de secrets no código.
- [ ] Entradas externas validadas.
- [ ] Permissões adequadas.
- [ ] Dados sensíveis protegidos.
- [ ] Dependências avaliadas.
- [ ] Vulnerabilidades críticas tratadas.
- [ ] Logs sem informações sensíveis desnecessárias.

## 14. DevOps Requirements

Quando aplicável:

- [ ] Build executado com sucesso.
- [ ] Imagens Docker construídas.
- [ ] Containers iniciados corretamente.
- [ ] Health checks aprovados.
- [ ] Configurações de ambiente validadas.
- [ ] Pipeline de CI aprovado.
- [ ] Recursos temporários removidos.

## 15. Documentation Requirements

- [ ] README atualizado quando necessário.
- [ ] Documentação técnica atualizada.
- [ ] Contratos de API atualizados.
- [ ] Variáveis de ambiente documentadas.
- [ ] Decisões arquiteturais registradas.
- [ ] Instruções de execução atualizadas.

## 16. Version Control Requirements

- [ ] Commits seguem Conventional Commits.
- [ ] Branch segue a convenção adotada.
- [ ] Pull Request possui descrição adequada.
- [ ] Issues relacionadas foram referenciadas.
- [ ] Alterações foram revisadas.
- [ ] Required status checks aprovados.
- [ ] Código integrado à branch de destino apropriada.

## 17. Code Review

A revisão deve considerar:

- Correctness.
- Readability.
- Maintainability.
- Architecture.
- Security.
- Test quality.
- Performance.
- Documentation.

Em projetos individuais, realizar uma revisão
estruturada das próprias alterações.

A revisão individual não deve ser apresentada
como aprovação independente de outro desenvolvedor.

## 18. AI-assisted Development

Código produzido com auxílio de ferramentas
de inteligência artificial deve atender
aos mesmos critérios de qualidade.

O responsável pela implementação deve:

- Compreender o código gerado.
- Revisar as alterações.
- Verificar dependências sugeridas.
- Validar regras de negócio.
- Executar testes.
- Avaliar riscos de segurança.
- Verificar compatibilidade com a arquitetura.
- Remover código desnecessário.

Não considerar uma implementação correta
apenas porque foi gerada por uma ferramenta de IA.

## 19. Issue Completion Checklist

```markdown
## Definition of Done

- [ ] Acceptance criteria satisfied.
- [ ] Implementation completed.
- [ ] Architecture and coding standards reviewed.
- [ ] Required tests implemented.
- [ ] Required tests passed.
- [ ] Coverage requirements satisfied.
- [ ] Security requirements reviewed.
- [ ] Documentation updated.
- [ ] Pull Request reviewed.
- [ ] Required CI checks passed.
- [ ] Changes integrated.
```

Critérios não aplicáveis devem ser identificados
e justificados quando necessário.

## 20. Release Readiness

A conclusão de uma história não implica
necessariamente publicação em produção.

Uma release deve possuir verificações adicionais:

- [ ] Escopo da release validado.
- [ ] Versão definida.
- [ ] Changelog atualizado.
- [ ] Artefatos publicados.
- [ ] Staging validado, quando disponível.
- [ ] Migrations revisadas.
- [ ] Estratégia de rollback definida.
- [ ] Deployment aprovado.

## 21. Incomplete Items

Itens que não atendem à Definition of Done
não devem ser considerados concluídos.

Devem retornar ao fluxo apropriado
ou permanecer no Product Backlog.

Não contabilizar Story Points parciais
como trabalho concluído.

## 22. Exceptions

Exceções devem possuir:

- Critério não atendido.
- Justificativa.
- Risco identificado.
- Responsável pela decisão.
- Plano de resolução.

Exceções não devem ocultar
falhas críticas de qualidade.

## 23. Continuous Improvement

A Definition of Done deve ser revisada
conforme a evolução dos produtos.

Novos critérios podem ser incorporados
durante retrospectivas e revisões técnicas.

## 24. Anti-patterns

Evitar:

- Marcar atividades como concluídas sem validação.
- Ignorar falhas do pipeline.
- Considerar código gerado por IA automaticamente correto.
- Desabilitar testes para aprovar alterações.
- Reduzir cobertura artificialmente.
- Ignorar documentação.
- Confundir merge com conclusão funcional.
- Confundir conclusão com deployment em produção.

## 25. Related Documents

- [Definition of Ready](./definition-of-ready.md)
- [Clean Code](../coding-standards/clean-code.md)
- [SOLID](../coding-standards/solid.md)
- [Object Calisthenics](../coding-standards/object-calisthenics.md)
- [Code Coverage](../quality/code-coverage.md)
- [CI/CD](../devops/ci-cd.md)
- [Git Flow](../version-control/git-flow.md)
- [Conventional Commits](../version-control/conventional-commits.md)

## 26. References

- [Scrum Guide](https://scrumguides.org/)
- [Agile Manifesto](https://agilemanifesto.org/)
- [OWASP](https://owasp.org/)

---

Dev Studio | Engineering Handbook