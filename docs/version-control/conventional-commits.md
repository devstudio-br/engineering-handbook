
# Conventional Commits

## 1. Overview

Este documento estabelece o padrão de mensagens de commit
adotado pelos projetos da Dev Studio.

A organização utiliza a especificação Conventional Commits
para garantir clareza, consistência, rastreabilidade e
compatibilidade com ferramentas de automação.

## 2. Objectives

- Padronizar o histórico de alterações.
- Facilitar a identificação das mudanças.
- Melhorar a rastreabilidade do desenvolvimento.
- Facilitar a revisão de código.
- Automatizar changelogs e releases.
- Integrar commits ao versionamento semântico.

## 3. Commit Structure

```text
<type>(<scope>): <description>

[optional body]

[optional footer]
```

### Components

| Component | Description |
|-----------|-------------|
| Type | Categoria da alteração. |
| Scope | Módulo ou área afetada. |
| Description | Resumo objetivo da alteração. |
| Body | Contexto adicional, quando necessário. |
| Footer | Referências, Issues ou breaking changes. |

O tipo e a descrição são obrigatórios.
O escopo é recomendado pela Dev Studio.

## 4. Commit Types

| Type | Description |
|------|-------------|
| `feat` | Nova funcionalidade. |
| `fix` | Correção de bug. |
| `docs` | Alteração na documentação. |
| `style` | Formatação sem alteração de comportamento. |
| `refactor` | Refatoração sem alteração funcional. |
| `perf` | Melhoria de desempenho. |
| `test` | Criação ou alteração de testes. |
| `build` | Alterações no build ou dependências. |
| `ci` | Configuração de integração contínua. |
| `chore` | Manutenção e configurações gerais. |
| `revert` | Reversão de uma alteração anterior. |

## 5. Scope Convention

O escopo deve identificar a área afetada pela alteração.

### Application Scopes

```text
auth
users
pricing
flights
database
api
frontend
backend
dashboard
validation
```

### Engineering Scopes

```text
architecture
coding-standards
version-control
quality
devops
docker
pipeline
documentation
project-management
```

Os escopos podem variar conforme o domínio do projeto.

## 6. Commit Message Examples

### Features

```text
feat(auth): implement user authentication
feat(pricing): add historical price analysis
feat(dashboard): implement price history chart
```

### Bug Fixes

```text
fix(api): handle invalid request parameters
fix(pricing): correct average price calculation
```

### Documentation

```text
docs(readme): update installation instructions
docs(architecture): define database design
docs(version-control): establish git flow guidelines
```

### Refactoring

```text
refactor(pricing): extract price classification service
refactor(domain): apply object calisthenics rules
```

### Testing

```text
test(pricing): add unit tests for price classification
test(api): implement integration tests
test(e2e): validate flight search workflow
```

### DevOps

```text
build(docker): configure backend container
ci(pipeline): automate test execution
chore(deps): update project dependencies
```

## 7. Writing Guidelines

As mensagens devem:

- Ser escritas em inglês.
- Utilizar tipos e escopos em letras minúsculas.
- Utilizar verbos no imperativo.
- Descrever a intenção da alteração.
- Ser curtas e objetivas.
- Evitar descrições genéricas.
- Evitar ponto final no título.
- Preferencialmente limitar o título a 72 caracteres.

### Recommended

```text
feat(pricing): implement price classification
fix(auth): validate expired tokens
docs(api): document flight endpoints
```

### Not Recommended

```text
update
changes
fix stuff
new files
final version
alterações
```

## 8. Atomic Commits

Cada commit deve representar uma alteração lógica,
independente e compreensível.

Alterações não relacionadas devem ser separadas.

### Not Recommended

```text
feat: add authentication, fix database and update docs
```

### Recommended

```text
feat(auth): implement authentication
fix(database): correct connection configuration
docs(readme): update authentication instructions
```

## 9. Commit Body

O corpo da mensagem deve ser utilizado quando houver
necessidade de explicar decisões ou impactos técnicos.

Exemplo:

```text
refactor(pricing): extract price classification service

Separate classification rules from the HTTP controller
to improve testability and maintainability.

Refs: #12
```

## 10. Issue References

Sempre que possível, associar alterações às Issues
correspondentes no GitHub.

```text
feat(pricing): implement historical price analysis

Refs: #12
```

Para alterações que resolvem completamente uma Issue:

```text
fix(pricing): correct historical average calculation

Closes #24
```

O fechamento automático depende da integração à branch
padrão e das regras do GitHub.

## 11. Breaking Changes

Alterações incompatíveis devem utilizar `!` após o tipo
ou escopo e/ou o rodapé `BREAKING CHANGE`.

```text
feat(api)!: change price analysis response structure

BREAKING CHANGE: the price field was replaced by
the currentPrice and averagePrice fields.
```

Breaking changes devem ser documentadas no changelog
e nas notas de release.

## 12. Semantic Versioning Integration

| Commit | Version Impact |
|--------|----------------|
| `fix` | PATCH |
| `feat` | MINOR |
| `BREAKING CHANGE` | MAJOR |

A tabela representa a política padrão para versões estáveis.

Outros tipos não exigem necessariamente uma nova versão.
O impacto real da alteração deve ser considerado.

## 13. Commit Validation

Projetos que utilizam Node.js podem adotar:

- Commitlint.
- Husky.
- GitHub Actions.

Exemplo de configuração:

```javascript
// commitlint.config.cjs

module.exports = {
    extends: ['@commitlint/config-conventional'],
    rules: {
        'header-max-length': [2, 'always', 72],
    },
};
```

Dependências:

```bash
npm install --save-dev @commitlint/cli @commitlint/config-conventional husky
```

Hooks locais auxiliam na validação, mas não substituem
as verificações executadas pelo pipeline de CI.

A configuração deve ser adaptada à tecnologia de cada projeto.

## 14. Best Practices

- Revisar as alterações antes de realizar o commit.
- Evitar commits com arquivos desnecessários.
- Não incluir credenciais ou dados sensíveis.
- Manter o histórico compreensível.
- Utilizar commits pequenos e frequentes.
- Garantir que as alterações sejam rastreáveis.
- Evitar reescrever históricos compartilhados.

## 15. Related Documents

- [Git Flow](./git-flow.md)
- [Semantic Versioning](./semantic-versioning.md)
- [Naming Conventions](../coding-standards/naming-conventions.md)
- [GitHub Projects](../project-management/github-projects.md)

## 16. References

- [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)
- [Commitlint](https://commitlint.js.org/)
- [Husky](https://typicode.github.io/husky/)

---

Dev Studio | Engineering Handbook
