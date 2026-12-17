
# Design Patterns

### `{Coding Standards — Dev Studio}`

## 1. Introdução

Design Patterns são soluções reutilizáveis para
problemas recorrentes de design de software.

Sua aplicação deve considerar o contexto,
a complexidade e as necessidades do projeto.

## 2. Categorias

### Criacionais

- Factory Method
- Abstract Factory
- Builder
- Prototype
- Singleton

### Estruturais

- Adapter
- Bridge
- Composite
- Decorator
- Facade
- Flyweight
- Proxy

### Comportamentais

- Strategy
- Observer
- Command
- State
- Template Method
- Chain of Responsibility
- Iterator
- Mediator
- Memento
- Visitor
- Interpreter

## 3. Strategy

Permite substituir algoritmos por meio
de um contrato comum.

```typescript
type PriceClassification =
    "GOOD" | "FAIR" | "EXPENSIVE";

interface PriceStrategy {
    classify(
        current: number,
        average: number
    ): PriceClassification;
}

class HistoricalPriceStrategy implements PriceStrategy {
    classify(
        current: number,
        average: number
    ): PriceClassification {
        if (!Number.isFinite(current)
            || !Number.isFinite(average)
            || current <= 0
            || average <= 0) {
            throw new Error("Invalid price data.");
        }

        if (current <= average * 0.90) {
            return "GOOD";
        }

        if (current >= average * 1.10) {
            return "EXPENSIVE";
        }

        return "FAIR";
    }
}
```

Aplicação: classificação de preços no FareRadar.

Os percentuais são exemplos e deverão ser definidos
pelas regras de negócio do produto.

## 4. Factory Method

Delega a criação de objetos a métodos
implementados por classes especializadas.

```typescript
interface Notification {
    send(message: string): void;
}

class ConsoleNotification implements Notification {
    send(message: string): void {
        console.log(message);
    }
}

abstract class NotificationCreator {
    protected abstract create(): Notification;

    notify(message: string): void {
        const notification = this.create();
        notification.send(message);
    }
}

class ConsoleNotificationCreator
    extends NotificationCreator {

    protected create(): Notification {
        return new ConsoleNotification();
    }
}
```

Aplicação: criação de diferentes tipos de notificações.

## 5. Adapter

Adapta uma interface externa ao contrato
esperado pela aplicação.

```typescript
interface FlightPriceProvider {
    findPrice(): Promise<number>;
}

interface ExternalFlightApi {
    fetchFare(): Promise<{ amount: number }>;
}

class FlightApiAdapter implements FlightPriceProvider {
    constructor(
        private readonly api: ExternalFlightApi
    ) {}

    async findPrice(): Promise<number> {
        const response = await this.api.fetchFare();

        return response.amount;
    }
}
```

Aplicação: integração com APIs externas de passagens.

A implementação real deverá validar a resposta,
a moeda e a unidade monetária recebida.

## 6. Repository

Repository é um padrão de acesso a objetos
de domínio e persistência, não um padrão GoF.

```typescript
interface PriceRepository {
    findAll(): Promise<number[]>;
    save(price: number): Promise<void>;
}

class InMemoryPriceRepository
    implements PriceRepository {

    private readonly prices: number[] = [];

    async findAll(): Promise<number[]> {
        return [...this.prices];
    }

    async save(price: number): Promise<void> {
        this.prices.push(price);
    }
}
```

Aplicação:

- Isolar detalhes de persistência.
- Facilitar testes unitários.
- Permitir implementações alternativas.

## 7. Dependency Injection

Técnica que permite fornecer dependências
externamente a um objeto.

```typescript
class ListPricesUseCase {
    constructor(
        private readonly repository: PriceRepository
    ) {}

    async execute(): Promise<number[]> {
        return this.repository.findAll();
    }
}

const repository = new InMemoryPriceRepository();
const useCase = new ListPricesUseCase(repository);
```

A injeção de dependências não exige
necessariamente um framework ou container.

## 8. Value Object

Padrão de domínio que representa um valor
definido por suas propriedades, sem identidade própria.

Características:

- Imutabilidade.
- Validação de invariantes.
- Igualdade baseada em valor.
- Comportamentos associados ao conceito.

Exemplos:

- Money
- Email
- AirportCode
- Percentage
- DateRange

## 9. Aplicação nos produtos

| Padrão | FareRadar | Maply | Tasker |
| --- | --- | --- | --- |
| Strategy | Análise de preços | Cálculos financeiros | Priorização |
| Factory Method | Notificações | Exportações | Notificações |
| Adapter | APIs de viagens | Integrações financeiras | Serviços externos |
| Repository | Histórico de preços | Transações | Chamados |
| Observer | Alertas de preço | Alertas financeiros | Eventos de tarefas |
| State | Estados de monitoramento | Metas financeiras | Fluxo de chamados |
| Value Object | AirportCode | Money | Priority |

## 10. Boas práticas

- Não utilizar padrões sem necessidade.
- Priorizar soluções simples.
- Evitar abstrações prematuras.
- Avaliar os custos de manutenção.
- Documentar decisões arquiteturais relevantes.
- Garantir que os padrões facilitem os testes.

## 11. Checklist

- [ ] Existe um problema concreto a ser resolvido.
- [ ] O padrão escolhido é adequado ao contexto.
- [ ] A solução não introduz complexidade desnecessária.
- [ ] O código permanece legível.
- [ ] A implementação pode ser testada.
- [ ] As responsabilidades estão bem definidas.

## 12. Referências

- Erich Gamma et al. — Design Patterns.
- Martin Fowler — Patterns of Enterprise
  Application Architecture.
- Eric Evans — Domain-Driven Design.
- https://refactoring.guru/design-patterns

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026
