
# SOLID

### `{Coding Standards — Dev Studio}`

## 1. Introdução

SOLID representa cinco princípios de design orientado
a objetos que contribuem para a construção de sistemas
flexíveis, testáveis e de fácil manutenção.

## 2. Single Responsibility Principle — SRP

Uma classe deve possuir um motivo principal para mudar.

Separe responsabilidades que possuem razões
diferentes para sofrer alterações.

```typescript
class PriceCalculator {
    calculateAverage(prices: number[]): number {
        if (prices.length === 0) {
            throw new Error("Prices are required.");
        }

        const total = prices.reduce(
            (sum, price) => sum + price,
            0
        );

        return total / prices.length;
    }
}

class PriceReportFormatter {
    format(average: number): string {
        return `Average price: ${average.toFixed(2)}`;
    }
}
```

O cálculo e a apresentação do relatório
possuem responsabilidades distintas.

## 3. Open/Closed Principle — OCP

Entidades de software devem permitir extensões
sem exigir modificações desnecessárias.

```typescript
interface DiscountStrategy {
    apply(price: number): number;
}

class StandardDiscount implements DiscountStrategy {
    apply(price: number): number {
        return price * 0.90;
    }
}

class PremiumDiscount implements DiscountStrategy {
    apply(price: number): number {
        return price * 0.80;
    }
}

class DiscountService {
    constructor(
        private readonly strategy: DiscountStrategy
    ) {}

    calculate(price: number): number {
        return this.strategy.apply(price);
    }
}
```

Novas estratégias podem ser adicionadas sem
alterar o DiscountService.

## 4. Liskov Substitution Principle — LSP

Implementações de uma abstração devem poder
substituir umas às outras sem violar seu contrato.

```typescript
interface PriceRepository {
    findAll(): Promise<number[]>;
}

class InMemoryPriceRepository
    implements PriceRepository {

    async findAll(): Promise<number[]> {
        return [1200, 1500, 1800];
    }
}

class EmptyPriceRepository
    implements PriceRepository {

    async findAll(): Promise<number[]> {
        return [];
    }
}
```

Ambas as implementações respeitam o contrato:
retornar uma coleção de preços, inclusive vazia.

A compatibilidade de tipos não é suficiente.
O comportamento também deve respeitar o contrato.

## 5. Interface Segregation Principle — ISP

Consumidores não devem depender de operações
que não utilizam.

```typescript
interface PriceReader {
    findAll(): Promise<number[]>;
}

interface PriceWriter {
    save(price: number): Promise<void>;
}
```

Um serviço de consulta depende apenas de PriceReader.
Um serviço de persistência pode depender de PriceWriter.

## 6. Dependency Inversion Principle — DIP

Módulos de alto nível não devem depender
diretamente de detalhes de infraestrutura.

```typescript
interface PriceRepository {
    findAll(): Promise<number[]>;
}

class AnalyzePricesUseCase {
    constructor(
        private readonly repository: PriceRepository
    ) {}

    async execute(): Promise<number[]> {
        return this.repository.findAll();
    }
}
```

O caso de uso não conhece PostgreSQL, MongoDB,
Prisma ou qualquer tecnologia de persistência.

A implementação concreta é fornecida externamente.

## 7. Aplicação na Dev Studio

| Princípio | Aplicação |
| --- | --- |
| SRP | Controllers, services e componentes |
| OCP | Estratégias de cálculo e classificação |
| LSP | Implementações de repositórios |
| ISP | Contratos de serviços e gateways |
| DIP | Injeção de dependências |

## 8. Boas práticas

- Priorizar composição quando apropriado.
- Evitar interfaces sem finalidade concreta.
- Não criar abstrações prematuramente.
- Manter contratos comportamentais consistentes.
- Isolar dependências externas das regras de negócio.

## 9. Checklist

- [ ] As responsabilidades são coesas.
- [ ] Extensões não exigem alterações desnecessárias.
- [ ] Implementações respeitam seus contratos.
- [ ] Interfaces possuem responsabilidades específicas.
- [ ] O domínio não depende de infraestrutura.
- [ ] Dependências podem ser substituídas em testes.

## 10. Referências

- Robert C. Martin — Agile Software Development.
- Robert C. Martin — Clean Architecture.
- https://refactoring.guru/design-patterns

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026
