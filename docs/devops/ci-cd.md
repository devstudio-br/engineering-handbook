
# CI/CD

## 1. Overview

Este documento estabelece os padrões de integração
e entrega contínua dos projetos da Dev Studio.

A organização utiliza preferencialmente GitHub Actions
para automatizar verificações de qualidade, builds,
testes, publicação de artefatos e deployments.

## 2. Objectives

- Automatizar a integração de código.
- Identificar defeitos antecipadamente.
- Garantir a execução dos testes.
- Padronizar builds.
- Automatizar a publicação de artefatos.
- Melhorar a rastreabilidade das releases.
- Reduzir erros manuais.
- Facilitar deployments e rollbacks.

## 3. CI/CD Concepts

| Concept | Description |
|---------|-------------|
| Continuous Integration | Integração frequente com verificações automatizadas. |
| Continuous Delivery | Software validado e preparado para publicação. |
| Continuous Deployment | Publicação automática após aprovação das verificações. |
| Pipeline | Sequência automatizada de atividades. |
| Workflow | Processo automatizado definido no GitHub Actions. |
| Job | Conjunto de etapas executadas em um runner. |
| Step | Atividade individual de um job. |
| Artifact | Resultado produzido durante a execução. |
| Quality Gate | Critério obrigatório de qualidade. |

## 4. CI/CD Strategy

A Dev Studio adota Continuous Integration
e Continuous Delivery como estratégia inicial.

Continuous Deployment pode ser adotado
quando o produto possuir infraestrutura,
monitoramento e mecanismos de recuperação adequados.

## 5. Pipeline Architecture

```mermaid
flowchart TD
    A[Push or Pull Request] --> B[Install Dependencies]
    B --> C[Static Analysis]
    C --> D[Unit Tests]
    D --> E[Integration Tests]
    E --> F[Build]
    F --> G[Environment Tests]
    G --> H[E2E Tests]
    H --> I[Security Scan]
    I --> J{Quality Gates Passed?}
    J -->|No| K[Block Integration]
    J -->|Yes| L[Approved Checks]
    L --> M[Merge]
    M --> N[Release]
    N --> O[Publish Artifacts]
    O --> P[Deploy Staging]
    P --> Q[Smoke Tests]
    Q --> R[Production Approval]
    R --> S[Deploy Production]
```

Etapas independentes podem executar em paralelo.

## 6. Workflow Organization

```text
.github/
└── workflows/
    ├── ci.yml
    ├── quality.yml
    ├── environment.yml
    ├── security.yml
    ├── release.yml
    └── deploy.yml
```

Projetos menores podem combinar workflows
quando isso reduzir complexidade.

## 7. Workflow Responsibilities

| Workflow | Responsibility |
|----------|----------------|
| ci.yml | Lint, type checking, testes e build. |
| quality.yml | Cobertura e verificações adicionais. |
| environment.yml | Containers, migrations e smoke tests. |
| security.yml | Análise de vulnerabilidades. |
| release.yml | Versionamento e publicação de artefatos. |
| deploy.yml | Publicação nos ambientes configurados. |

Evitar executar verificações duplicadas
sem justificativa técnica.

## 8. Workflow Triggers

| Event | Purpose |
|-------|---------|
| push | Validar alterações enviadas. |
| pull_request | Validar propostas de integração. |
| workflow_dispatch | Permitir execução manual. |
| schedule | Executar verificações periódicas. |
| release | Processar releases publicadas. |
| workflow_call | Reutilizar workflows. |

Examples:

```yaml
on:
  pull_request:
    branches:
      - main
      - develop

  push:
    branches:
      - main
      - develop

  workflow_dispatch:
```

## 9. Continuous Integration

A integração contínua deve verificar:

- Dependency installation.
- Lint.
- Formatting.
- Type checking.
- Unit testing.
- Integration testing.
- Code coverage.
- Application build.

Os comandos devem ser definidos
e documentados em cada projeto.

## 10. CI Workflow Example

Exemplo para um projeto Node.js e TypeScript
com package.json na raiz.

```yaml
name: Continuous Integration

on:
  push:
    branches:
      - main
      - develop

  pull_request:
    branches:
      - main
      - develop

permissions:
  contents: read

concurrency:
  group: ci-${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true

jobs:
  validate:
    name: Validate Application

    runs-on: ubuntu-latest

    timeout-minutes: 15

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: npm

      - name: Install dependencies
        run: npm ci

      - name: Run lint
        run: npm run lint

      - name: Type checking
        run: npm run typecheck

      - name: Run unit tests
        run: npm run test:unit

      - name: Generate coverage
        run: npm run test:coverage

      - name: Build application
        run: npm run build

      - name: Upload coverage report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
          retention-days: 14
          if-no-files-found: warn
```

Os scripts devem existir no package.json.

A execução de testes de integração exige
a preparação de suas dependências.

Versões das actions devem ser revisadas
durante a implementação.

Em produção, preferir actions fixadas
por commit SHA completo e verificado.

## 11. Monorepo Strategy

Projetos com frontend e backend
podem executar jobs independentes.

```mermaid
flowchart TD
    A[Pull Request] --> B[Frontend CI]
    A --> C[Backend CI]
    B --> D[Frontend Build]
    C --> E[Backend Build]
    D --> F[Environment Tests]
    E --> F
    F --> G[E2E Tests]
    G --> H[Quality Gate]
```

Exemplo de matriz:

```yaml
strategy:
  fail-fast: false

  matrix:
    service:
      - frontend
      - backend

defaults:
  run:
    working-directory: ${{ matrix.service }}
```

A configuração de cache deve considerar
o lockfile de cada serviço.

## 12. Dependency Management

Dependências devem possuir
versões controladas.

Examples:

```text
package-lock.json
poetry.lock
uv.lock
requirements.txt
```

Para Node.js, utilizar preferencialmente:

```bash
npm ci
```

O pipeline não deve modificar
dependências ou lockfiles inesperadamente.

## 13. Quality Gates

| Criterion | Requirement |
|-----------|-------------|
| Lint | Zero errors |
| Type Checking | Successful |
| Build | Successful |
| Required Tests | All passed |
| Global Line Coverage | >= 80% |
| Domain Line Coverage | >= 90% |
| Global Branch Coverage | >= 75% |
| Domain Branch Coverage | >= 85% |
| Critical Vulnerabilities | Zero unresolved known findings |
| Required Health Checks | All passed |

As metas seguem os documentos
de Quality Assurance.

Exceções devem ser justificadas
e registradas formalmente.

## 14. Branch Protection

Branches permanentes devem possuir,
quando aplicável:

- Pull Requests obrigatórios.
- Required status checks.
- Bloqueio de force push.
- Bloqueio de exclusão.
- Resolução de conversas.
- Revisão de código.

Projetos individuais podem adaptar
a exigência de aprovação humana
quando não houver revisores disponíveis.

## 15. Environment Testing Workflow

```yaml
name: Environment Testing

on:
  pull_request:
    branches:
      - main
      - develop

  workflow_dispatch:

permissions:
  contents: read

jobs:
  environment:
    runs-on: ubuntu-latest

    timeout-minutes: 20

    env:
      COMPOSE_PROJECT_NAME: devstudio-ci
      POSTGRES_DB: app_test
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test
      DATABASE_URL: postgresql://test:test@database:5432/app_test

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Validate Compose
        run: docker compose config --quiet

      - name: Build images
        run: docker compose build

      - name: Start database
        run: docker compose up -d --wait database

      - name: Run migrations
        run: docker compose run --rm --no-deps backend npm run db:migrate

      - name: Start application
        run: docker compose up -d --wait

      - name: Smoke test
        run: curl --fail --silent --show-error http://localhost:3000/health/ready

      - name: Collect logs
        if: always()
        run: docker compose logs --no-color > compose-logs.txt

      - name: Upload logs
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: environment-logs
          path: compose-logs.txt
          retention-days: 7

      - name: Cleanup
        if: always()
        run: docker compose down -v --remove-orphans
```

O exemplo pressupõe um ambiente descartável,
um Compose compatível e um comando de migration
disponível na imagem do backend.

O comando de migration pode exigir
uma imagem ou serviço dedicado.

Logs devem ser sanitizados antes da publicação
quando puderem conter informações sensíveis.

## 16. Security Analysis

Pipelines devem considerar:

- Dependency scanning.
- Container scanning.
- Secret scanning.
- Static application security testing.
- Dependency updates.

Ferramentas recomendadas:

| Tool | Purpose |
|------|---------|
| Dependabot | Atualização e alertas de dependências. |
| Trivy | Análise de imagens e vulnerabilidades. |
| CodeQL | Análise estática de segurança. |
| Gitleaks | Identificação de secrets no código. |

A disponibilidade de determinados recursos
depende do plano e da configuração do GitHub.

## 17. Container Registry

A organização utiliza preferencialmente:

```text
ghcr.io/devstudio-br/
```

Cada imagem deve possuir:

- Nome padronizado.
- Versão rastreável.
- Commit de origem.
- Identificação do serviço.
- Metadados relevantes.

## 18. Container Publication Workflow

Exemplo para publicação de uma imagem
de backend após criação de uma tag.

```yaml
name: Publish Container

on:
  push:
    tags:
      - 'v*'

permissions:
  contents: read
  packages: write

jobs:
  publish:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Setup Docker Buildx
        uses: docker/setup-buildx-action@v3

      - name: Login to GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v5
        with:
          images: ghcr.io/${{ github.repository }}-backend
          tags: |
            type=semver,pattern={{version}}
            type=sha

      - name: Build and publish
        uses: docker/build-push-action@v6
        with:
          context: ./backend
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          cache-from: type=gha
          cache-to: type=gha,mode=max
```

Este exemplo demonstra a publicação no GHCR.

Antes da publicação definitiva, o pipeline
deve garantir que a revisão correspondente
foi validada e que a imagem passou
pelas verificações de segurança.

Tags de release devem ser protegidas
contra criação ou alteração não autorizada.

## 19. Secrets Management

Secrets devem ser armazenados
em mecanismos apropriados.

Examples:

- GitHub Actions Secrets.
- GitHub Environment Secrets.
- Cloud Secret Managers.

Não incluir secrets diretamente:

- Nos workflows.
- Nos Dockerfiles.
- Nos arquivos versionados.
- Nos logs.
- Nos artefatos publicados.

O GITHUB_TOKEN deve receber
somente as permissões necessárias.

## 20. Release Automation

Releases devem seguir os padrões
de Semantic Versioning e Conventional Commits.

Ferramentas recomendadas:

- Release Please.
- Semantic Release.
- GitHub Releases.

```mermaid
flowchart TD
    A[Validated Main Branch] --> B[Determine Version]
    B --> C[Update Changelog]
    C --> D[Create Release Tag]
    D --> E[Build Artifact]
    E --> F[Security Scan]
    F --> G[Publish Artifact]
    G --> H[GitHub Release]
```

A estratégia de automação deve ser
compatível com o Git Flow adotado.

## 21. Deployment Strategy

```mermaid
flowchart TD
    A[Published Artifact] --> B[Deploy Staging]
    B --> C[Smoke Tests]
    C --> D{Validation Passed?}
    D -->|No| E[Block Deployment]
    D -->|Yes| F[Production Approval]
    F --> G[Deploy Production]
    G --> H[Health Checks]
    H --> I{Healthy?}
    I -->|Yes| J[Monitor Application]
    I -->|No| K[Rollback]
```

O mesmo artefato validado em staging
deve ser promovido para produção,
sempre que tecnicamente possível.

## 22. Deployment Environments

| Environment | Trigger |
|-------------|---------|
| Testing | Pull Request or CI execution |
| Staging | Validated release candidate |
| Production | Approved stable release |

GitHub Environments podem ser utilizados
para separar configurações e permissões.

## 23. Rollback Strategy

Cada deployment deve possuir
uma estratégia de recuperação.

Rollback pode envolver:

- Restaurar a imagem anterior.
- Restaurar configurações compatíveis.
- Reverter alterações de infraestrutura.
- Executar procedimentos de recuperação de dados.

Example:

```text
Current release: 1.2.0
Previous stable release: 1.1.0
Rollback target: 1.1.0
```

Rollback de aplicação não garante
rollback seguro do banco de dados.

Migrations incompatíveis exigem
uma estratégia específica de recuperação.

## 24. Artifacts

Artefatos podem incluir:

- Coverage reports.
- Test reports.
- Screenshots.
- Execution traces.
- Application builds.
- Container images.
- Security reports.
- Software Bill of Materials.

Definir períodos de retenção
adequados para cada categoria.

## 25. Reusable Workflows

Workflows compartilhados podem ser
centralizados em um repositório apropriado.

Example:

```text
devstudio-br/
└── engineering-workflows/
    └── .github/
        └── workflows/
            ├── node-ci.yml
            ├── docker-build.yml
            └── security-scan.yml
```

Workflows reutilizáveis devem utilizar
o evento workflow_call.

A adoção deve ocorrer quando houver
necessidade real de reutilização.

## 26. Workflow Templates

Templates podem ser disponibilizados
no repositório organizacional .github.

```text
.github/
└── workflow-templates/
    ├── node-ci.yml
    ├── node-ci.properties.json
    ├── docker-publish.yml
    └── docker-publish.properties.json
```

Workflow templates são modelos iniciais.

Reusable workflows são executados
por referência e possuem comportamento distinto.

## 27. CI/CD Metrics

Indicadores recomendados:

- Pipeline success rate.
- Pipeline execution time.
- Deployment frequency.
- Change lead time.
- Change failure rate.
- Failed deployment recovery time.
- Test execution time.
- Build duration.

As métricas devem apoiar
a melhoria contínua dos processos.

## 28. Pipeline Security

Requisitos:

- Utilizar permissões mínimas.
- Revisar actions de terceiros.
- Preferir referências imutáveis.
- Proteger secrets.
- Evitar execução privilegiada de código não confiável.
- Revisar workflows em Pull Requests.
- Proteger branches e tags de release.
- Utilizar OIDC quando suportado pelo provedor.

Não executar código não confiável
com secrets ou permissões elevadas.

## 29. Best Practices

- Automatizar verificações repetitivas.
- Manter pipelines reproduzíveis.
- Executar verificações independentes em paralelo.
- Utilizar cache de dependências.
- Definir timeouts.
- Preservar evidências de falhas.
- Manter workflows pequenos e objetivos.
- Publicar artefatos rastreáveis.
- Automatizar a limpeza de ambientes.

## 30. Anti-patterns

Evitar:

- Ignorar falhas de testes.
- Publicar código não validado.
- Armazenar credenciais nos workflows.
- Utilizar permissões administrativas sem necessidade.
- Executar deployments sem estratégia de recuperação.
- Utilizar somente tags mutáveis.
- Duplicar workflows desnecessariamente.
- Reconstruir artefatos diferentes para cada ambiente.
- Exibir badges de qualidade fictícios.

## 31. Related Documents

- [Docker](./docker.md)
- [Docker Compose](./docker-compose.md)
- [Environments](./environments.md)
- [Git Flow](../version-control/git-flow.md)
- [Conventional Commits](../version-control/conventional-commits.md)
- [Semantic Versioning](../version-control/semantic-versioning.md)
- [Code Coverage](../quality/code-coverage.md)
- [Environment Testing](../quality/environment-testing.md)

## 32. References

- [GitHub Actions](https://docs.github.com/en/actions)
- [GitHub Packages](https://docs.github.com/en/packages)
- [Reusable Workflows](https://docs.github.com/en/actions/sharing-automations/reusing-workflows)
- [Release Please](https://github.com/googleapis/release-please)
- [Semantic Release](https://semantic-release.gitbook.io/)
- [Trivy](https://trivy.dev/)
- [DORA](https://dora.dev/)

---

Dev Studio | Engineering Handbook