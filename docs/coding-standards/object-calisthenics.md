
# Object Calisthenics

### `{Coding Standards — Dev Studio}`

## 1. Introdução

Object Calisthenics é um exercício de design orientado
a objetos apresentado por Jeff Bay.

Suas nove regras incentivam encapsulamento, coesão,
simplicidade, composição e separação de responsabilidades.

## 2. Objetivos

- Reduzir a complexidade do código.
- Melhorar o encapsulamento.
- Promover objetos com comportamento.
- Facilitar testes unitários.
- Reduzir acoplamento.
- Facilitar a manutenção das aplicações.

## 3. As nove regras

### Regra 01 — Apenas um nível de indentação por método

Evite estruturas condicionais e laços aninhados.

Antes:

```typescript
function findValidPrices(prices: number[]): number[] {
    const result: number[] = [];

    for (const price of prices) {
        if (price > 0) {
            result.push(price);
        }
    }

    return result;
}
```

Depois:

```typescript
function findValidPrices(prices: number[]): number[] {
    return prices.filter(isValidPrice);
}

function isValidPrice(price: number): boolean {
    return Number.isFinite(price) && price > 0;
}
```

Benefício: menor complexidade e maior legibilidade.

### Regra 02 — Não utilizar else

Utilize retornos antecipados, guard clauses
ou polimorfismo quando apropriado.

Antes:

```typescript
function classifyPrice(price: number): string {
    if (price <= 1000) {
        return "GOOD";
    } else {
        return "EXPENSIVE";
    }
}
```

Depois:

```typescript
function classifyPrice(price: number): string {
    if (price <= 1000) {
        return "GOOD";
    }

    return "EXPENSIVE";
}
```

O limite utilizado é apenas ilustrativo.

### Regra 03 — Encapsular tipos primitivos e strings

Valores que representam conceitos de negócio
devem possuir tipos próprios quando necessário.

Antes:

```typescript
function registerPrice(price: number): void {
    if (price <= 0) {
        throw new Error("Invalid price.");
    }
}
```

Depois:

```typescript
class Money {
    private constructor(
        private readonly cents: number
    ) {}

    static fromCents(cents: number): Money {
        if (!Number.isSafeInteger(cents) || cents <= 0) {
            throw new Error("Invalid monetary value.");
        }

        return new Money(cents);
    }

    isLowerThan(other: Money): boolean {
        return this.cents < other.cents;
    }

    equals(other: Money): boolean {
        return this.cents === other.cents;
    }
}
```

Exemplos de Value Objects:

- Money
- Email
- AirportCode
- DateRange
- Percentage
- TransactionAmount

O exemplo Money representa valores positivos
em uma única moeda, expressos em centavos.

### Regra 04 — Coleções de primeira classe

Uma coleção que possui regras de negócio
deve ser encapsulada em um objeto próprio.

```typescript
class PriceHistory {
    private readonly prices: readonly Money[];

    constructor(prices: readonly Money[]) {
        this.prices = [...prices];
    }

    contains(price: Money): boolean {
        return this.prices.some(
            item => item.equals(price)
        );
    }

    isEmpty(): boolean {
        return this.prices.length === 0;
    }
}
```

A coleção controla seu comportamento
e protege sua estrutura interna.

### Regra 05 — Apenas um ponto por linha

Evite navegar por estruturas internas de outros objetos.

Antes:

```typescript
const country = flight.route.origin.country;
```

Depois:

```typescript
const country = flight.describeOriginCountry();
```

O objeto Flight deve delegar o comportamento
aos objetos internos apropriados.

Esta regra está relacionada à Lei de Demeter.

Não deve ser interpretada mecanicamente em imports,
APIs fluentes, bibliotecas ou operações funcionais.

### Regra 06 — Não abreviar nomes

Utilize nomes completos e significativos.

Antes:

```typescript
const avgPrc = 1500;
const usrRepo = repository;
```

Depois:

```typescript
const averagePrice = 1500;
const userRepository = repository;
```

Siglas reconhecidas no domínio, como API, HTTP,
URL e SQL, podem ser utilizadas.

### Regra 07 — Manter entidades pequenas

Classes, métodos, arquivos e módulos devem possuir
responsabilidades claras e tamanho controlado.

Referências para revisão:

- Classes próximas de 50 linhas.
- Métodos próximos de 15 linhas.
- Módulos com quantidade reduzida de responsabilidades.

Esses limites são referências de revisão,
não justificativas para fragmentar código sem necessidade.

### Regra 08 — No máximo duas variáveis de instância

Objetos com muitas propriedades podem indicar
responsabilidades ou conceitos não encapsulados.

Antes:

```typescript
class Flight {
    constructor(
        private origin: string,
        private destination: string,
        private departure: Date,
        private arrival: Date
    ) {}
}
```

Depois:

```typescript
class FlightRoute {
    constructor(
        private readonly origin: string,
        private readonly destination: string
    ) {}
}

class FlightSchedule {
    constructor(
        private readonly departure: Date,
        private readonly arrival: Date
    ) {}
}

class Flight {
    constructor(
        private readonly route: FlightRoute,
        private readonly schedule: FlightSchedule
    ) {}
}
```

O exemplo demonstra a composição de conceitos.

Em produção, datas e aeroportos também devem
possuir validações e proteção de suas invariantes.

### Regra 09 — Não utilizar getters e setters

Objetos devem oferecer comportamentos
em vez de expor indiscriminadamente seu estado.

Antes:

```typescript
class BankAccount {
    private balance = 0;

    getBalance(): number {
        return this.balance;
    }

    setBalance(balance: number): void {
        this.balance = balance;
    }
}
```

Depois:

```typescript
class BankAccount {
    private balanceInCents = 0;

    deposit(amountInCents: number): void {
        if (!Number.isSafeInteger(amountInCents)
            || amountInCents <= 0) {
            throw new Error("Invalid deposit.");
        }

        const newBalance =
            this.balanceInCents + amountInCents;

        if (!Number.isSafeInteger(newBalance)) {
            throw new Error("Invalid balance.");
        }

        this.balanceInCents = newBalance;
    }

    canWithdraw(amountInCents: number): boolean {
        return Number.isSafeInteger(amountInCents)
            && amountInCents > 0
            && amountInCents <= this.balanceInCents;
    }

    withdraw(amountInCents: number): void {
        if (!this.canWithdraw(amountInCents)) {
            throw new Error("Invalid withdrawal.");
        }

        this.balanceInCents -= amountInCents;
    }
}
```

O objeto controla suas próprias regras de negócio.

O exemplo é didático e não representa
uma implementação bancária completa.

## 4. Escopo de aplicação

| Camada | Aplicação |
| --- | --- |
| Domain Entities | Prioritária |
| Value Objects | Prioritária |
| Domain Services | Prioritária |
| Application Use Cases | Recomendada |
| Repositories | Conforme contexto |
| Controllers | Conforme contexto |
| DTOs | Flexível |
| React Components | Adaptada |
| ORM Models | Conforme framework |
| Configuration | Flexível |

## 5. Política de exceções

As regras devem orientar a qualidade do design,
não aumentar artificialmente a complexidade.

Exceções justificadas incluem:

- DTOs e contratos de transporte.
- Modelos exigidos por frameworks.
- Serialização e desserialização.
- APIs fluentes.
- Componentes funcionais.
- Configurações e integrações externas.

Decisões relevantes devem ser registradas
no Pull Request ou em um ADR.

## 6. Checklist de revisão

- [ ] Métodos evitam aninhamento excessivo.
- [ ] Condicionais utilizam retornos antecipados.
- [ ] Conceitos de negócio possuem tipos adequados.
- [ ] Coleções de domínio estão encapsuladas.
- [ ] Objetos não expõem estruturas internas.
- [ ] Nomes são completos e significativos.
- [ ] Classes e métodos possuem tamanho adequado.
- [ ] A composição de objetos foi considerada.
- [ ] Objetos oferecem comportamentos.
- [ ] Exceções às regras foram justificadas.
- [ ] Testes preservam as regras de negócio.

## 7. Referências

- Jeff Bay — Object Calisthenics.
- The ThoughtWorks Anthology (2008).
- Martin Fowler — Refactoring.
- Robert C. Martin — Clean Code.

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026
