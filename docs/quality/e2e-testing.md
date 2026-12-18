
# End-to-End Testing

## 1. Overview

Este documento estabelece os padrões de testes End-to-End
(E2E) adotados pelos projetos da Dev Studio.

Testes E2E validam fluxos completos de utilização,
simulando o comportamento de usuários reais.

## 2. Objectives

- Validar jornadas completas do usuário.
- Garantir a integração entre frontend e backend.
- Identificar regressões funcionais.
- Validar funcionalidades críticas.
- Verificar comportamentos da interface.
- Aumentar a confiança nas releases.

## 3. Testing Scope

Testes E2E devem priorizar:

- Authentication.
- Registration.
- Navigation.
- Search.
- Forms.
- Data visualization.
- Critical business workflows.
- Authorization.
- Error handling.
- Data persistence.

Nem todos os cenários unitários precisam
ser reproduzidos em testes E2E.

## 4. End-to-End Architecture

```mermaid
flowchart LR
    A[Playwright] --> B[Browser]
    B --> C[Frontend]
    C --> D[REST API]
    D --> E[(Database)]
    E --> D
    D --> C
    C --> F[User Interface]
    F --> G[Assertions]
```

## 5. Recommended Tools

| Platform | Tool |
|----------|------|
| Web | Playwright |
| Web alternative | Cypress |
| Mobile | Appium |
| Flutter | integration_test |

Playwright é a ferramenta preferencial
para aplicações web da Dev Studio.

## 6. Test Organization

```text
frontend/
├── src/
├── tests/
│   ├── unit/
│   └── e2e/
│       ├── specs/
│       ├── pages/
│       ├── fixtures/
│       └── helpers/
└── playwright.config.ts
```

Convenção de arquivos:

```text
authentication.spec.ts
flight-search.spec.ts
price-analysis.spec.ts
dashboard.spec.ts
```

## 7. Playwright Installation

```bash
npm install --save-dev @playwright/test
npx playwright install
```

## 8. Playwright Configuration

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
    testDir: './tests/e2e/specs',

    fullyParallel: true,

    forbidOnly: Boolean(process.env.CI),

    retries: 0,

    reporter: [
        ['list'],
        ['html', { open: 'never' }],
    ],

    use: {
        baseURL: process.env.BASE_URL
            ?? 'http://localhost:5173',

        trace: 'retain-on-failure',
        screenshot: 'only-on-failure',
        video: 'retain-on-failure',
    },

    projects: [
        {
            name: 'chromium',
            use: { ...devices['Desktop Chrome'] },
        },
    ],
});
```

A aplicação e suas dependências devem estar
disponíveis antes da execução dos testes.

A execução paralela exige dados independentes
e isolamento entre os cenários.

## 9. Test Structure

Os testes devem seguir o padrão AAA
ou Given, When, Then.

### Given

Estado inicial e condições necessárias.

### When

Ação executada pelo usuário.

### Then

Resultado esperado.

## 10. FareRadar Example

```typescript
import { test, expect } from '@playwright/test';

test('should analyze the price of a flight', async ({ page }) => {
    await page.goto('/');

    await page.getByLabel('Origem').fill('GRU');
    await page.getByLabel('Destino').fill('GIG');

    await page.getByRole('button', {
        name: 'Pesquisar',
    }).click();

    await expect(
        page.getByRole('heading', {
            name: 'Análise de preços',
        })
    ).toBeVisible();

    await expect(
        page.getByTestId('price-classification')
    ).toBeVisible();
});
```

Este exemplo pressupõe uma interface implementada
com os respectivos labels e identificadores.

Os dados históricos devem ser preparados
antes da execução do cenário.

## 11. Locator Strategy

Priorizar seletores baseados em acessibilidade.

| Priority | Locator |
|----------|---------|
| 1 | getByRole |
| 2 | getByLabel |
| 3 | getByText |
| 4 | getByTestId |
| 5 | CSS selectors |

Exemplos:

```typescript
page.getByRole('button', { name: 'Pesquisar' });

page.getByLabel('Origem');

page.getByTestId('price-classification');
```

Evitar seletores dependentes da estrutura visual:

```typescript
page.locator('div:nth-child(3) > button');
```

## 12. Page Object Model

Page Object Model (POM) pode ser utilizado
para encapsular interações reutilizáveis com páginas.

```mermaid
flowchart TD
    A[E2E Test] --> B[Flight Search Page]
    B --> C[Locators]
    B --> D[User Actions]
    C --> E[Browser]
    D --> E
```

### Example

```typescript
import type { Page } from '@playwright/test';

export class FlightSearchPage {
    constructor(private readonly page: Page) {}

    async open(): Promise<void> {
        await this.page.goto('/');
    }

    async search(
        origin: string,
        destination: string
    ): Promise<void> {
        await this.page.getByLabel('Origem').fill(origin);
        await this.page.getByLabel('Destino').fill(destination);

        await this.page.getByRole('button', {
            name: 'Pesquisar',
        }).click();
    }
}
```

Page Objects devem permanecer pequenos
e possuir responsabilidades bem definidas.

Evitar abstrações que apenas aumentem
a complexidade dos testes.

## 13. Test Data Management

Testes E2E devem utilizar:

- Dados fictícios.
- Usuários exclusivos de teste.
- Fixtures controladas.
- Bancos de dados isolados.
- Dados reproduzíveis.

A preparação dos dados pode utilizar
scripts de seed ou APIs de suporte restritas
ao ambiente de testes.

## 14. Browser Compatibility

Conforme os requisitos do produto,
validar os navegadores:

- Chromium.
- Firefox.
- WebKit.

Também podem ser utilizados perfis
de dispositivos móveis.

A execução em múltiplos navegadores
deve considerar o custo do pipeline.

## 15. Responsive Testing

```typescript
test.use({
    viewport: {
        width: 390,
        height: 844,
    },
});

test('should display mobile navigation', async ({ page }) => {
    await page.goto('/');

    await expect(
        page.getByRole('button', { name: 'Menu' })
    ).toBeVisible();
});
```

Os testes devem validar comportamentos relevantes
em diferentes tamanhos de tela.

## 16. Accessibility Testing

Testes automatizados podem verificar:

- Accessible names.
- Form labels.
- Keyboard navigation.
- Semantic HTML.
- Visible focus.
- Basic accessibility violations.

Ferramentas como axe-core podem complementar
os testes de acessibilidade.

A automação não substitui avaliações manuais
e testes com tecnologias assistivas.

## 17. Evidence and Reports

Em caso de falha, preservar quando possível:

- Screenshots.
- Videos.
- Execution traces.
- HTML reports.
- Error logs.

Artefatos não devem expor credenciais,
tokens ou informações pessoais.

## 18. Running Tests

### Execute All Tests

```bash
npx playwright test
```

### Interactive Mode

```bash
npx playwright test --ui
```

### Headed Mode

```bash
npx playwright test --headed
```

### View Report

```bash
npx playwright show-report
```

## 19. FareRadar Critical Scenarios

| ID | Scenario |
|----|----------|
| E2E-001 | Search for a valid flight route |
| E2E-002 | Validate required search fields |
| E2E-003 | Display historical price chart |
| E2E-004 | Display price classification |
| E2E-005 | Handle route without historical data |
| E2E-006 | Handle API failure |
| E2E-007 | Validate responsive interface |
| E2E-008 | Verify keyboard navigation |

Os cenários devem ser associados
aos requisitos e critérios de aceitação.

## 20. Flaky Tests

Testes instáveis apresentam resultados inconsistentes
sem alterações relevantes no software.

Causas comuns:

- Dependência de tempo.
- Dados compartilhados.
- Seletores frágeis.
- Dependências externas.
- Condições de corrida.
- Ambientes indisponíveis.

Retries não devem ser utilizados
para esconder problemas de estabilidade.

## 21. Quality Requirements

- Fluxos críticos devem possuir testes E2E.
- Todos os testes obrigatórios devem ser aprovados.
- Falhas devem possuir evidências.
- Os testes devem ser reproduzíveis.
- Os cenários devem ser rastreáveis.
- Testes devem integrar o pipeline de CI.

## 22. Anti-patterns

Evitar:

- Utilizar esperas fixas com waitForTimeout.
- Criar testes excessivamente longos.
- Depender de serviços externos imprevisíveis.
- Utilizar seletores frágeis.
- Compartilhar usuários sem isolamento.
- Executar testes destrutivos em produção.
- Reproduzir toda a suíte unitária em E2E.

## 23. Related Documents

- [Unit Testing](./unit-testing.md)
- [Integration Testing](./integration-testing.md)
- [Environment Testing](./environment-testing.md)
- [Frontend Architecture](../architecture/frontend-architecture.md)
- [User Stories](../project-management/user-stories.md)
- [CI/CD](../devops/ci-cd.md)

## 24. References

- [Playwright](https://playwright.dev/)
- [Cypress](https://docs.cypress.io/)
- [Appium](https://appium.io/)
- [axe-core](https://github.com/dequelabs/axe-core)
- [WCAG](https://www.w3.org/WAI/standards-guidelines/wcag/)

---

Dev Studio | Engineering Handbook