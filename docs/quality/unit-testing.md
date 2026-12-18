
# Unit Testing

## 1. Overview

Este documento estabelece os padrões de testes unitários
adotados pelos projetos da Dev Studio.

Testes unitários verificam o comportamento de pequenas
unidades de software de maneira isolada, garantindo que
as regras de negócio funcionem conforme o esperado.

A estratégia está alinhada aos princípios de Clean Architecture,
Clean Code, SOLID e Object Calisthenics.

## 2. Objectives

- Garantir a confiabilidade das regras de negócio.
- Identificar defeitos antecipadamente.
- Facilitar refatorações.
- Reduzir regressões.
- Melhorar a manutenibilidade.
- Documentar comportamentos esperados.
- Incentivar o baixo acoplamento.
- Automatizar a validação do software.

## 3. Testing Principles

Os testes unitários devem ser:

- Independentes.
- Determinísticos.
- Rápidos.
- Reproduzíveis.
- Legíveis.
- Automatizados.
- Focados em comportamentos observáveis.

Testes unitários não devem depender diretamente de:

- Bancos de dados reais.
- Serviços externos.
- Conexões de rede.
- Containers.
- Sistemas de arquivos reais.
- Outros testes.

Dependências externas devem ser substituídas quando necessário.

## 4. FIRST Principles

| Principle | Description |
|-----------|-------------|
| Fast | Os testes devem executar rapidamente. |
| Independent | Um teste não deve depender de outro. |
| Repeatable | O resultado deve ser reproduzível. |
| Self-validating | O resultado deve ser determinado automaticamente. |
| Timely | Os testes devem ser escritos próximos ao desenvolvimento. |

## 5. AAA Pattern

A organização adota o padrão Arrange, Act, Assert.

| Stage | Description |
|-------|-------------|
| Arrange | Preparar dados e dependências. |
| Act | Executar o comportamento testado. |
| Assert | Verificar o resultado esperado. |

```mermaid
flowchart LR
    A[Arrange] --> B[Act]
    B --> C[Assert]
    C --> D{Expected Result?}
    D -->|Yes| E[Test Passed]
    D -->|No| F[Test Failed]
```

### Example

```typescript
import { describe, it, expect } from 'vitest';

describe('PriceCalculator', () => {
    it('should calculate the average price', () => {
        // Arrange
        const prices = [100, 200, 300];

        // Act
        const average = prices.reduce(
            (total, price) => total + price, 0
        ) / prices.length;

        // Assert
        expect(average).toBe(200);
    });
});
```

O exemplo demonstra o padrão AAA.
Em uma aplicação real, o cálculo deve ser executado
pela unidade de produção importada pelo teste,
e não implementado dentro do próprio teste.

## 6. Test Naming Convention

Os nomes devem descrever o comportamento esperado.

Padrão recomendado:

```text
should <expected behavior> when <condition>
```

Examples:

```text
should classify price as cheap when below threshold
should reject negative prices
should return user when identifier exists
should throw error when route is invalid
```

Evitar nomes genéricos:

```text
test1
testFunction
works
checkData
```

## 7. Test Organization

Estrutura de referência para aplicações TypeScript:

```text
backend/
├── src/
│   ├── domain/
│   ├── application/
│   ├── infrastructure/
│   └── presentation/
└── tests/
    └── unit/
        ├── domain/
        └── application/
```

Convenção de arquivos:

```text
price-classifier.test.ts
price-calculator.test.ts
flight.entity.test.ts
analyze-price.use-case.test.ts
```

Projetos frontend podem manter testes próximos aos componentes
quando essa organização facilitar a manutenção.

## 8. Test Doubles

Test Doubles substituem dependências utilizadas
pela unidade testada.

| Type | Description |
|------|-------------|
| Dummy | Objeto fornecido sem utilização relevante. |
| Stub | Retorna respostas previamente definidas. |
| Mock | Permite verificar interações esperadas. |
| Spy | Registra chamadas e interações. |
| Fake | Implementação funcional simplificada. |

A escolha deve considerar o comportamento que precisa
ser validado, evitando substituições desnecessárias.

## 9. Dependency Injection

A injeção de dependência facilita o isolamento
das regras de negócio.

Dependências devem ser recebidas por interfaces
ou contratos explícitos.

```mermaid
flowchart TD
    A[Unit Test] --> B[Use Case]
    B --> C[Repository Interface]
    D[Fake Repository] -. implements .-> C
    E[Database Repository] -. implements .-> C
    E --> F[(Database)]
```

Durante testes unitários, o caso de uso recebe
uma implementação de teste.

Durante a execução real, recebe a implementação
de infraestrutura.

### Example

```typescript
interface PriceRepository {
    findPrices(): Promise<number[]>;
}

class CalculateAveragePrice {
    constructor(
        private readonly repository: PriceRepository
    ) {}

    async execute(): Promise<number> {
        const prices = await this.repository.findPrices();

        if (prices.length === 0) {
            throw new Error('No prices available');
        }

        return prices.reduce(
            (total, price) => total + price, 0
        ) / prices.length;
    }
}
```

### Unit Test

```typescript
import { describe, it, expect, vi } from 'vitest';

describe('CalculateAveragePrice', () => {
    it('should calculate the historical average', async () => {
        const repository = {
            findPrices: vi.fn().mockResolvedValue(
                [100, 200, 300]
            ),
        };

        const useCase = new CalculateAveragePrice(repository);

        const result = await useCase.execute();

        expect(result).toBe(200);
    });

    it('should reject an empty price history', async () => {
        const repository = {
            findPrices: vi.fn().mockResolvedValue([]),
        };

        const useCase = new CalculateAveragePrice(repository);

        await expect(useCase.execute())
            .rejects.toThrow('No prices available');
    });
});
```

Em arquivos separados, o caso de uso deve ser exportado
pelo código de produção e importado pelo teste.

## 10. Testing Business Rules

Regras de negócio devem contemplar:

- Cenários de sucesso.
- Cenários de erro.
- Valores inválidos.
- Valores mínimos e máximos.
- Limites de classificação.
- Coleções vazias.
- Exceções de domínio.
- Comportamentos alternativos.

### FareRadar Example

| Scenario | Expected Result |
|----------|-----------------|
| Price below lower threshold | Cheap |
| Price within normal range | Fair |
| Price above upper threshold | Expensive |
| Negative price | Validation error |
| Empty historical data | Insufficient data |
| Price equal to threshold | Defined boundary behavior |

Os limites de classificação devem ser definidos
nos requisitos do produto.

## 11. Parameterized Tests

Cenários semelhantes podem utilizar testes parametrizados.

```typescript
import { describe, it, expect } from 'vitest';

const isValidPrice = (price: number): boolean =>
    Number.isFinite(price) && price > 0;

describe('Price validation', () => {
    it.each([
        [100, true],
        [500, true],
        [0, false],
        [-100, false],
        [NaN, false],
        [Infinity, false],
    ])('should validate price %s as %s', (price, expected) => {
        expect(isValidPrice(price)).toBe(expected);
    });
});
```

O comportamento de produção deve ser importado
nos testes reais do projeto.

## 12. Clean Architecture

A prioridade dos testes unitários deve estar nas camadas:

- Domain.
- Application.

Elementos prioritários:

- Entities.
- Value Objects.
- Domain Services.
- Use Cases.
- Business Rules.
- Validators.

Controllers e componentes de infraestrutura podem
possuir testes unitários quando houver comportamento
relevante a ser validado isoladamente.

## 13. SOLID and Object Calisthenics

Os testes devem incentivar:

- Responsabilidade única.
- Inversão de dependência.
- Classes pequenas.
- Métodos objetivos.
- Encapsulamento.
- Baixo acoplamento.
- Composição de objetos.
- Value Objects para conceitos de domínio.

Testar comportamentos públicos, evitando dependência
excessiva de métodos privados e detalhes de implementação.

As regras de Object Calisthenics devem ser aplicadas
principalmente ao código de domínio.

A legibilidade dos testes deve ser preservada.

## 14. Test-Driven Development

TDD pode ser adotado para implementar
regras de negócio e funcionalidades críticas.

```mermaid
flowchart LR
    A[Red] --> B[Green]
    B --> C[Refactor]
    C --> A
```

### Red

Escrever um teste que falha pelo motivo esperado.

### Green

Implementar o comportamento necessário
para que o teste seja aprovado.

### Refactor

Melhorar a estrutura do código,
preservando o comportamento validado.

## 15. Recommended Tools

| Technology | Tool |
|------------|------|
| JavaScript | Vitest or Jest |
| TypeScript | Vitest or Jest |
| React | React Testing Library |
| Python | Pytest |
| Java | JUnit |
| C# | xUnit |
| Flutter | flutter_test |

A ferramenta deve ser escolhida conforme
a tecnologia utilizada pelo projeto.

## 16. Running Tests

### Node.js

```bash
npm test
```

### Vitest

```bash
npx vitest run
```

### Python

```bash
python -m pytest
```

Os comandos devem ser documentados
no README de cada projeto.

## 17. Quality Requirements

- Todos os testes obrigatórios devem ser aprovados.
- Regras críticas devem possuir cenários de sucesso e erro.
- Bugs corrigidos devem receber testes de regressão,
  sempre que tecnicamente aplicável.
- Testes não devem depender da ordem de execução.
- Testes instáveis devem ser investigados.
- Testes devem ser executados no pipeline de CI.

## 18. Anti-patterns

Evitar:

- Testar detalhes privados de implementação.
- Utilizar dados externos imprevisíveis.
- Criar mocks para todas as classes.
- Compartilhar estado mutável entre testes.
- Utilizar esperas arbitrárias.
- Ignorar testes que falham.
- Criar testes apenas para aumentar cobertura.
- Duplicar a lógica de produção dentro do teste.

## 19. Related Documents

- [Integration Testing](./integration-testing.md)
- [End-to-End Testing](./e2e-testing.md)
- [Code Coverage](./code-coverage.md)
- [Clean Architecture](../architecture/clean-architecture.md)
- [SOLID](../coding-standards/solid.md)
- [Object Calisthenics](../coding-standards/object-calisthenics.md)
- [Clean Code](../coding-standards/clean-code.md)

## 20. References

- [Vitest](https://vitest.dev/)
- [Jest](https://jestjs.io/)
- [Pytest](https://docs.pytest.org/)
- [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)

---

Dev Studio | Engineering Handbook