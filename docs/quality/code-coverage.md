
# Code Coverage

## 1. Overview

Este documento estabelece os padrões de cobertura
de código adotados pelos projetos da Dev Studio.

Code Coverage é uma métrica utilizada para identificar
quais partes do código foram executadas durante os testes.

A cobertura auxilia na avaliação da estratégia de testes,
mas não garante isoladamente a qualidade do software.

## 2. Objectives

- Identificar código não testado.
- Monitorar a qualidade dos testes.
- Priorizar regras críticas.
- Reduzir riscos de regressão.
- Estabelecer indicadores de qualidade.
- Integrar métricas aos pipelines de CI.
- Acompanhar a evolução dos produtos.

## 3. Coverage Types

| Metric | Description |
|--------|-------------|
| Line Coverage | Linhas executadas pelos testes. |
| Statement Coverage | Instruções executadas. |
| Branch Coverage | Caminhos de decisão executados. |
| Function Coverage | Funções executadas. |

As métricas devem ser analisadas em conjunto.

## 4. Line Coverage

Representa a proporção de linhas executáveis
percorridas durante os testes.

```text
Line Coverage =
    Covered Lines / Executable Lines * 100
```

Example:

```text
Executable Lines: 200
Covered Lines: 170

Coverage: 85%
```

## 5. Branch Coverage

Representa a proporção de caminhos de decisão
executados durante os testes.

### Example

```typescript
function classifyPrice(
    price: number,
    average: number
): string {
    if (price < average) {
        return 'CHEAP';
    }

    return 'NOT_CHEAP';
}
```

Cenários necessários:

- Price below average.
- Price equal to average.
- Price above average.

Os três cenários validam comportamentos relevantes,
incluindo o limite da classificação.

```mermaid
flowchart TD
    A[Classify Price] --> B{Price below average?}
    B -->|Yes| C[CHEAP]
    B -->|No| D[NOT_CHEAP]
```

## 6. Coverage vs Test Quality

Uma cobertura elevada não garante
que os resultados foram corretamente verificados.

Testes podem executar linhas de código
sem possuir assertions relevantes.

A avaliação deve considerar:

- Qualidade das assertions.
- Cenários de erro.
- Valores de fronteira.
- Regras de negócio.
- Comportamentos alternativos.
- Testes de regressão.
- Riscos do produto.

## 7. Coverage Targets

Metas iniciais da Dev Studio:

| Metric | Target |
|--------|--------|
| Global Lines | >= 80% |
| Global Statements | >= 80% |
| Global Functions | >= 80% |
| Global Branches | >= 75% |
| Domain Lines | >= 90% |
| Domain Branches | >= 85% |
| Required Tests Passed | 100% |

As metas representam uma política inicial
da organização e podem ser adaptadas
mediante justificativa técnica documentada.

Regras críticas devem receber atenção prioritária,
independentemente do percentual global.

## 8. Coverage by Architecture Layer

| Layer | Testing Priority |
|-------|------------------|
| Domain | Very High |
| Application | High |
| Infrastructure | High for critical integrations |
| Presentation | According to behavior and risk |

A camada de domínio deve possuir
testes abrangentes de suas regras de negócio.

Código de infraestrutura pode ser validado
principalmente por testes de integração.

## 9. Recommended Tools

| Technology | Tool |
|------------|------|
| JavaScript | Istanbul or V8 |
| TypeScript | Vitest Coverage |
| Python | Coverage.py and pytest-cov |
| Java | JaCoCo |
| C# | Coverlet |
| Flutter | flutter test --coverage |

## 10. Vitest Coverage

### Installation

```bash
npm install --save-dev vitest @vitest/coverage-v8
```

As versões do Vitest e do provider
de cobertura devem ser compatíveis.

### Configuration

```typescript
import { defineConfig } from 'vitest/config';

export default defineConfig({
    test: {
        include: [
            'tests/unit/**/*.test.ts',
            'tests/integration/**/*.test.ts',
        ],

        coverage: {
            provider: 'v8',

            reporter: [
                'text',
                'html',
                'lcov',
                'json-summary',
            ],

            include: [
                'src/**/*.ts',
                'src/**/*.tsx',
            ],

            exclude: [
                'src/**/*.d.ts',
                'src/generated/**',
            ],

            thresholds: {
                lines: 80,
                statements: 80,
                functions: 80,
                branches: 75,

                'src/domain/**': {
                    lines: 90,
                    branches: 85,
                },
            },
        },
    },
});
```

A configuração deve ser adaptada
à estrutura e às versões utilizadas no projeto.

## 11. Package Scripts

```json
{
    "scripts": {
        "test": "vitest run",
        "test:unit": "vitest run tests/unit",
        "test:integration": "vitest run tests/integration",
        "test:coverage": "vitest run --coverage"
    }
}
```

Execution:

```bash
npm run test:coverage
```

## 12. Coverage Reports

Estrutura esperada:

```text
coverage/
├── index.html
├── lcov.info
└── coverage-summary.json
```

| Report | Purpose |
|--------|---------|
| Text | Resultado no terminal. |
| HTML | Inspeção visual da cobertura. |
| LCOV | Integração com ferramentas externas. |
| JSON | Processamento automatizado de métricas. |

Relatórios gerados não devem ser versionados
desnecessariamente no repositório.

## 13. Coverage Exclusions

Podem ser excluídos, mediante justificativa:

- Generated code.
- Type declarations.
- Third-party libraries.
- Generated build artifacts.
- Test files.

Não excluir código apenas
para aumentar artificialmente a cobertura.

Migrations, configurações e bootstrap podem exigir
estratégias de validação diferentes dos testes unitários.

## 14. Python Coverage

Installation:

```bash
pip install pytest pytest-cov
```

Execution:

```bash
python -m pytest \
    --cov=src \
    --cov-branch \
    --cov-report=term-missing \
    --cov-report=html \
    --cov-fail-under=80
```

O limite do pytest-cov representa
a cobertura total calculada pela configuração.

Metas separadas por módulo ou métrica
podem exigir verificações adicionais.

## 15. Quality Gates

Quality Gates representam critérios mínimos
para aprovação de alterações e releases.

| Criterion | Requirement |
|-----------|-------------|
| Required Tests | All passed |
| Line Coverage | Meets threshold |
| Branch Coverage | Meets threshold |
| Lint Errors | Zero |
| Build Errors | Zero |
| Critical Vulnerabilities | Zero unresolved known findings |
| Health Checks | All required checks passed |
| CI Pipeline | Successful |

Exceções devem ser documentadas,
avaliadas e aprovadas conforme o risco.

## 16. CI Integration

```mermaid
flowchart TD
    A[Pull Request] --> B[Install Dependencies]
    B --> C[Execute Tests]
    C --> D[Generate Coverage]
    D --> E{Quality Gates Passed?}
    E -->|Yes| F[Approve CI Checks]
    E -->|No| G[Block Integration]
    G --> H[Improve Code or Tests]
    H --> C
```

A proteção das branches deve exigir
os checks relevantes do pipeline.

## 17. GitHub Actions Example

```yaml
name: Quality Assurance

on:
  pull_request:
    branches:
      - main
      - develop

permissions:
  contents: read

jobs:
  coverage:
    runs-on: ubuntu-latest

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

      - name: Run coverage
        run: npm run test:coverage

      - name: Upload coverage report
        if: always()
        uses: actions/upload-artifact@v4
        with:
          name: coverage-report
          path: coverage/
          if-no-files-found: warn
```

O exemplo pressupõe um projeto Node.js na raiz
com package-lock.json e scripts configurados.

Testes que dependem de banco de dados ou containers
exigem a preparação adicional desses serviços.

As versões das actions devem ser revisadas
antes da implementação definitiva.

## 18. Coverage Badges

Os projetos podem exibir badges
com indicadores de qualidade no README.

Exemplo de badge do pipeline:

```markdown
![Quality Assurance](https://github.com/devstudio-br/REPOSITORY/actions/workflows/quality.yml/badge.svg)
```

Badges de cobertura podem ser gerados
por ferramentas como Codecov ou SonarQube.

Os indicadores devem refletir resultados reais.

Não utilizar badges estáticos para representar
coberturas que não foram efetivamente medidas.

## 19. Coverage Monitoring

Indicadores recomendados:

- Global coverage.
- Domain coverage.
- Branch coverage.
- Number of tests.
- Failed tests.
- Test execution duration.
- Coverage variation.
- Flaky tests.

Os indicadores devem acompanhar
a evolução real do projeto.

## 20. Mutation Testing

Mutation Testing pode complementar
a análise de cobertura.

A técnica introduz pequenas alterações no código
para verificar se os testes identificam
comportamentos incorretos.

Ferramentas recomendadas:

- Stryker.
- mutmut.
- PIT.

A adoção deve considerar
a complexidade e o custo de execução.

## 21. Best Practices

- Priorizar comportamentos críticos.
- Monitorar a evolução da cobertura.
- Testar cenários de erro.
- Validar condições de fronteira.
- Utilizar assertions significativas.
- Revisar relatórios de cobertura.
- Automatizar Quality Gates.
- Investigar quedas de cobertura.
- Manter testes independentes e reproduzíveis.

## 22. Anti-patterns

Evitar:

- Buscar 100% de cobertura sem justificativa.
- Criar testes sem assertions relevantes.
- Excluir código crítico dos relatórios.
- Alterar thresholds para esconder regressões.
- Ignorar branch coverage.
- Utilizar indicadores fictícios.
- Considerar cobertura como garantia absoluta de qualidade.

## 23. Related Documents

- [Unit Testing](./unit-testing.md)
- [Integration Testing](./integration-testing.md)
- [End-to-End Testing](./e2e-testing.md)
- [Environment Testing](./environment-testing.md)
- [CI/CD](../devops/ci-cd.md)
- [Definition of Done](../project-management/definition-of-done.md)
- [Metrics](../project-management/metrics.md)

## 24. References

- [Vitest Coverage](https://vitest.dev/guide/coverage)
- [Istanbul](https://istanbul.js.org/)
- [Coverage.py](https://coverage.readthedocs.io/)
- [Codecov](https://docs.codecov.com/)
- [SonarQube](https://docs.sonarsource.com/)
- [Stryker](https://stryker-mutator.io/)

---

Dev Studio | Engineering Handbook