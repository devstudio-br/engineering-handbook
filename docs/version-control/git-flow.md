
# Git Flow

## 1. Overview

Este documento estabelece os padrões de gerenciamento de branches,
versionamento e integração de código dos projetos da Dev Studio.

A estratégia adotada é baseada em uma adaptação do Git Flow,
buscando organização, rastreabilidade, estabilidade e qualidade
durante todo o ciclo de desenvolvimento de software.

## 2. Objectives

- Padronizar o fluxo de desenvolvimento.
- Garantir a estabilidade das versões publicadas.
- Facilitar o desenvolvimento colaborativo.
- Manter a rastreabilidade das alterações.
- Integrar o desenvolvimento ao GitHub Projects.
- Reduzir conflitos e riscos durante a integração.
- Facilitar a automação de testes e releases.

## 3. Branch Strategy

### 3.1 Permanent Branches

| Branch | Description |
|--------|-------------|
| `main` | Código estável e aprovado para produção. |
| `develop` | Integração das funcionalidades em desenvolvimento. |

### 3.2 Temporary Branches

| Prefix | Description | Example |
|--------|-------------|---------|
| `feature/` | Novas funcionalidades | `feature/12-price-analysis` |
| `fix/` | Correção de bugs | `fix/24-invalid-price` |
| `hotfix/` | Correções emergenciais | `hotfix/31-api-error` |
| `release/` | Preparação de versões | `release/1.0.0` |
| `refactor/` | Refatoração de código | `refactor/15-price-service` |
| `docs/` | Alterações na documentação | `docs/08-api-documentation` |
| `test/` | Implementação de testes | `test/19-price-analysis` |
| `chore/` | Configurações e manutenção | `chore/05-docker-setup` |
| `ci/` | Automação de pipelines | `ci/07-github-actions` |

## 4. Branch Naming Convention

As branches devem seguir o padrão:

```text
<type>/<issue-id>-<short-description>
```

Exemplos:

```text
feature/12-user-authentication
fix/24-invalid-price
refactor/15-price-service
docs/08-database-design
test/19-price-analysis
chore/05-docker-setup
```

### Rules

- Utilizar nomes em inglês.
- Utilizar letras minúsculas.
- Separar palavras com hífen.
- Utilizar descrições curtas e objetivas.
- Associar a branch a uma Issue sempre que possível.
- Evitar espaços, acentos e caracteres especiais.

Branches de release utilizam o número da versão:

```text
release/1.0.0
```

## 5. Development Workflow

```mermaid
flowchart TD
    A[Create Issue] --> B[GitHub Projects]
    B --> C[Create Branch]
    C --> D[Development]
    D --> E[Local Tests]
    E --> F[Commit and Push]
    F --> G[Pull Request]
    G --> H[CI Pipeline]
    H --> I{Checks Passed?}
    I -->|No| D
    I -->|Yes| J[Review]
    J --> K[Merge into Develop]
    K --> L[Release Preparation]
    L --> M[Merge into Main]
    M --> N[Tag and Release]
```

## 6. Creating a Feature Branch

Atualizar a branch de desenvolvimento:

```bash
git switch develop
git pull origin develop
```

Criar uma branch associada à Issue:

```bash
git switch -c feature/12-price-analysis
```

Realizar as alterações e executar os testes.

```bash
git add .
git commit -m "feat(pricing): implement price analysis"
git push -u origin feature/12-price-analysis
```

Após o envio, criar um Pull Request para a branch `develop`.

## 7. Pull Request Guidelines

Todo Pull Request deve apresentar:

- Título claro e objetivo.
- Descrição das alterações realizadas.
- Issue relacionada.
- Evidências de funcionamento, quando aplicável.
- Testes implementados ou atualizados.
- Impactos técnicos e funcionais.
- Checklist de qualidade.

Exemplo:

```text
feat(pricing): implement price analysis
```

Descrição:

```text
## Description

Implement historical price analysis.

## Changes

- Add price classification service.
- Implement historical average calculation.
- Add unit tests.

## Related Issue

Closes #12

## Checklist

- [x] Code follows coding standards.
- [x] Tests were executed.
- [x] Documentation was updated.
```

Quando a branch de destino não for a branch padrão do
repositório, verificar o fechamento da Issue após a integração.

## 8. Merge Strategy

| Source | Target | Strategy |
|--------|--------|----------|
| feature/* | develop | Squash and merge |
| fix/* | develop | Squash and merge |
| refactor/* | develop | Squash and merge |
| release/* | main | Merge commit |
| develop | main | Merge commit |
| hotfix/* | main | Merge commit |

Branches temporárias devem ser removidas após a integração.

Alterações realizadas diretamente em `main` por meio de hotfixes
ou branches de release devem ser sincronizadas com `develop`.

## 9. Branch Protection

Para projetos de software, configurar sempre que possível:

- Pull Request obrigatório para branches protegidas.
- Verificações automatizadas obrigatórias.
- Resolução de conversas antes do merge.
- Bloqueio de force push.
- Bloqueio da exclusão de branches permanentes.
- Revisão de código quando houver outros colaboradores.

Projetos individuais não devem exigir aprovação de outro
colaborador quando não houver revisores disponíveis.

## 10. Conflict Resolution

Atualizar a branch de trabalho antes da integração:

```bash
git fetch origin
git switch feature/12-price-analysis
git merge origin/develop
```

Após resolver os conflitos:

```bash
git add .
git commit -m "chore: resolve merge conflicts"
git push
```

Não utilizar force push em branches compartilhadas.

## 11. Documentation Repositories

Repositórios exclusivamente documentais podem utilizar
um fluxo simplificado:

```mermaid
flowchart LR
    A[Issue] --> B[Documentation Branch]
    B --> C[Commit]
    C --> D[Pull Request]
    D --> E[Main]
```

A utilização de uma branch `develop` não é obrigatória.

Durante a estruturação inicial de um repositório documental,
commits diretos em `main` podem ser permitidos.

## 12. Best Practices

- Manter branches pequenas e de curta duração.
- Realizar commits atômicos.
- Atualizar a branch antes de iniciar novas atividades.
- Executar testes antes de abrir Pull Requests.
- Não versionar credenciais ou informações sensíveis.
- Não misturar funcionalidades independentes.
- Manter a documentação atualizada.
- Associar alterações às Issues do projeto.

## 13. Related Documents

- [Conventional Commits](./conventional-commits.md)
- [Semantic Versioning](./semantic-versioning.md)
- [Clean Code](../coding-standards/clean-code.md)
- [GitHub Projects](../project-management/github-projects.md)

## 14. References

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Flow](https://docs.github.com/en/get-started/using-github/github-flow)
- [A Successful Git Branching Model](https://nvie.com/posts/a-successful-git-branching-model/)

---

Dev Studio | Engineering Handbook
