
# Semantic Versioning

## 1. Overview

Este documento estabelece os padrões de versionamento
e publicação de releases dos projetos da Dev Studio.

A organização adota a especificação Semantic Versioning
(SemVer 2.0.0) para representar a evolução dos produtos
de maneira previsível, organizada e rastreável.

## 2. Objectives

- Padronizar as versões dos produtos.
- Facilitar o acompanhamento da evolução do software.
- Comunicar alterações incompatíveis.
- Organizar releases e entregas.
- Facilitar o gerenciamento de dependências.
- Integrar versionamento aos pipelines de CI/CD.

## 3. Version Structure

```text
MAJOR.MINOR.PATCH
```

Exemplo:

```text
1.2.3
```

| Component | Description |
|-----------|-------------|
| MAJOR | Alterações incompatíveis com a API pública. |
| MINOR | Novas funcionalidades retrocompatíveis. |
| PATCH | Correções retrocompatíveis. |

A API pública representa os contratos disponibilizados
aos consumidores do software.

## 4. MAJOR Version

A versão MAJOR deve ser incrementada quando uma alteração
introduzir incompatibilidade com contratos públicos existentes.

Exemplos:

- Remoção de endpoints públicos.
- Alterações incompatíveis em contratos de API.
- Remoção de funcionalidades públicas.
- Mudanças incompatíveis em formatos de dados.

```text
1.4.2 -> 2.0.0
```

Alterações internas de arquitetura não exigem uma nova
versão MAJOR quando preservam a compatibilidade.

## 5. MINOR Version

A versão MINOR deve ser incrementada quando novas
funcionalidades compatíveis forem adicionadas.

Exemplos:

- Novo dashboard.
- Novo endpoint compatível.
- Novos filtros de pesquisa.
- Novos recursos de análise.
- Depreciação de funcionalidades públicas.

```text
1.4.2 -> 1.5.0
```

## 6. PATCH Version

A versão PATCH deve ser incrementada quando correções
retrocompatíveis forem realizadas.

Exemplos:

- Correção de cálculos.
- Correção de validações.
- Correção de comportamento incorreto.
- Correção de vulnerabilidades sem quebra de compatibilidade.

```text
1.4.2 -> 1.4.3
```

## 7. Initial Development

Versões anteriores a `1.0.0` representam o estágio
inicial de desenvolvimento.

```text
0.1.0
0.2.0
0.3.0
0.4.0
```

Durante esse estágio, os contratos públicos ainda
podem sofrer alterações incompatíveis.

A Dev Studio utiliza, por convenção:

- MINOR para novas funcionalidades ou mudanças relevantes.
- PATCH para correções e pequenos ajustes.

A versão `1.0.0` representa o primeiro contrato público
estável do produto.

## 8. Pre-release Versions

Versões preliminares podem ser utilizadas para testes
e validação antes de uma release estável.

| Identifier | Description |
|------------|-------------|
| alpha | Desenvolvimento inicial e testes internos. |
| beta | Validação de funcionalidades. |
| rc | Release Candidate. |

Exemplos:

```text
1.0.0-alpha.1
1.0.0-alpha.2
1.0.0-beta.1
1.0.0-rc.1
1.0.0
```

Ordem de precedência:

```text
1.0.0-alpha.1
    < 1.0.0-beta.1
    < 1.0.0-rc.1
    < 1.0.0
```

## 9. Build Metadata

Metadados de build podem identificar informações
adicionais sobre uma compilação.

```text
1.0.0+build.25
1.0.0+sha.abc123
```

Metadados não alteram a precedência da versão.

## 10. Git Tags

As versões publicadas devem possuir tags no Git.

Padrão adotado:

```text
v<MAJOR>.<MINOR>.<PATCH>
```

Exemplos:

```text
v0.1.0
v0.2.0
v1.0.0
v1.0.1
v2.0.0
```

O prefixo `v` pertence à tag Git, não ao número
da versão semântica.

### Creating a Tag

```bash
git switch main
git pull origin main

git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

### Listing Tags

```bash
git tag
```

### Inspecting a Tag

```bash
git show v1.0.0
```

Tags publicadas não devem ser reutilizadas para
representar conteúdos diferentes.

## 11. GitHub Releases

Cada release deve apresentar:

- Número da versão.
- Resumo da entrega.
- Funcionalidades adicionadas.
- Correções realizadas.
- Alterações incompatíveis, quando aplicável.
- Instruções de atualização, quando necessárias.
- Artefatos e evidências relevantes.

Exemplo:

```text
Release v1.0.0

Added:
- Historical price analysis.
- Flight search dashboard.
- Price classification.

Fixed:
- Invalid price validation.

Infrastructure:
- Docker containerization.
- Automated CI pipeline.
```

## 12. Changelog

Os projetos devem manter um arquivo `CHANGELOG.md`
na raiz do repositório.

O formato recomendado é baseado em Keep a Changelog.

Exemplo:

```markdown
# Changelog

## [Unreleased]

## [1.0.0] - YYYY-MM-DD

### Added

- Historical price analysis.
- Flight search dashboard.
- Price classification.

### Fixed

- Invalid price validation.

## [0.1.0] - YYYY-MM-DD

### Added

- Initial project structure.
- Database configuration.
- REST API foundation.
```

### Changelog Categories

| Category | Description |
|----------|-------------|
| Added | Novas funcionalidades. |
| Changed | Alterações em funcionalidades existentes. |
| Deprecated | Funcionalidades que serão removidas. |
| Removed | Funcionalidades removidas. |
| Fixed | Correções de bugs. |
| Security | Correções de segurança. |

## 13. Conventional Commits Integration

O versionamento pode ser automatizado com base
nos tipos de commit.

| Commit | Default Version Impact |
|--------|------------------------|
| `fix` | PATCH |
| `feat` | MINOR |
| `BREAKING CHANGE` | MAJOR |

Exemplos considerando uma versão estável:

```text
Current: 1.0.0

fix(pricing): correct average calculation
Next: 1.0.1

feat(dashboard): add price history chart
Next: 1.1.0

feat(api)!: change response structure
Next: 2.0.0
```

Quando uma release contém múltiplas alterações,
considerar o maior impacto de versionamento.

## 14. Release Workflow

```mermaid
flowchart TD
    A[Development Completed] --> B[Prepare Release]
    B --> C[Determine Version]
    C --> D[Update Changelog]
    D --> E[Execute Tests]
    E --> F{Tests Passed?}
    F -->|No| B
    F -->|Yes| G[Merge into Main]
    G --> H[Create Git Tag]
    H --> I[Publish GitHub Release]
    I --> J[Deploy]
```

A etapa de deploy é aplicável aos projetos que possuem
ambiente de publicação configurado.

## 15. Release Automation

Os projetos podem utilizar ferramentas como:

- GitHub Actions.
- Release Please.
- Semantic Release.
- Conventional Changelog.

A ferramenta escolhida deve ser documentada no projeto.

A automação pode realizar:

- Análise de commits.
- Determinação da próxima versão.
- Atualização do changelog.
- Criação de tags.
- Publicação de releases.
- Geração de artefatos.

## 16. Container Versioning

Imagens Docker devem utilizar tags rastreáveis.

Exemplos:

```text
ghcr.io/devstudio-br/fare-radar-backend:1.0.0
ghcr.io/devstudio-br/fare-radar-frontend:1.0.0
```

A tag `latest` pode ser disponibilizada como conveniência,
mas não deve ser a única referência de uma versão.

Ambientes que exigem builds reproduzíveis devem utilizar
versões específicas ou digests das imagens.

## 17. Best Practices

- Não alterar o conteúdo de versões já publicadas.
- Manter o changelog atualizado.
- Documentar breaking changes.
- Utilizar tags anotadas.
- Executar testes antes de publicar releases.
- Evitar versões sem rastreabilidade.
- Automatizar releases sempre que possível.
- Manter consistência entre versões, tags e artefatos.
- Não confundir versão do produto com número da sprint.

## 18. Related Documents

- [Git Flow](./git-flow.md)
- [Conventional Commits](./conventional-commits.md)
- [CI/CD](../devops/ci-cd.md)
- [Docker](../devops/docker.md)

## 19. References

- [Semantic Versioning 2.0.0](https://semver.org/)
- [Keep a Changelog](https://keepachangelog.com/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [GitHub Releases](https://docs.github.com/en/repositories/releasing-projects-on-github)

---

Dev Studio | Engineering Handbook
