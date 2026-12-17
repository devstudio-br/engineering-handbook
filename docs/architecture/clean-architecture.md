
# Clean Architecture

### `{Software Architecture — Dev Studio}`

## 1. Introdução

Clean Architecture é uma abordagem de arquitetura de
software apresentada por Robert C. Martin, cujo objetivo
é separar as regras de negócio dos detalhes tecnológicos
da aplicação.

Na Dev Studio, essa abordagem será utilizada para construir
sistemas modulares, testáveis, independentes de frameworks
e de fácil manutenção.

## 2. Objetivos

- Separar responsabilidades.
- Reduzir o acoplamento entre módulos.
- Proteger as regras de negócio.
- Facilitar testes automatizados.
- Permitir a substituição de tecnologias.
- Facilitar a manutenção e evolução dos produtos.
- Promover a inversão de dependências.

## 3. Camadas arquiteturais

```mermaid
flowchart TD
    Presentation[Presentation Layer]
    Application[Application Layer]
    Domain[Domain Layer]
    Infrastructure[Infrastructure Layer]

    Presentation --> Application
    Application --> Domain
    Infrastructure --> Application
    Infrastructure --> Domain

    style Domain fill:#FF681F,color:#fff
    style Application fill:#FF503B,color:#fff
    style Presentation fill:#FF4050,color:#fff
    style Infrastructure fill:#FF174F,color:#fff
```

As setas representam dependências de código.

As camadas internas não devem depender das externas.

## 4. Domain Layer

Representa o núcleo da aplicação.

Contém as regras de negócio que independem de frameworks,
bancos de dados, interfaces gráficas e protocolos HTTP.

Responsabilidades:

- Entities.
- Value Objects.
- Domain Services.
- Domain Events.
- Domain Exceptions.
- Regras e invariantes de negócio.

Exemplo:

```typescript
export class Money {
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

O objeto Money não depende de Express, Prisma,
React ou PostgreSQL.

## 5. Application Layer

Responsável pela execução e orquestração dos casos
de uso da aplicação.

Contém:

- Use Cases.
- Application Services.
- Input DTOs.
- Output DTOs.
- Ports.
- Repository Contracts.
- Application Exceptions.

Exemplo:

```typescript
interface PriceRepository {
    findAll(): Promise<readonly Money[]>;
}

export class ListPricesUseCase {
    constructor(
        private readonly repository: PriceRepository
    ) {}

    async execute(): Promise<readonly Money[]> {
        return this.repository.findAll();
    }
}
```

O caso de uso depende de um contrato, não de uma
implementação concreta de banco de dados.

## 6. Infrastructure Layer

Responsável pela implementação dos detalhes técnicos
necessários para a execução da aplicação.

Contém:

- Implementações de repositórios.
- ORM.
- Conexões com bancos de dados.
- Integrações externas.
- Serviços de armazenamento.
- Provedores de autenticação.
- Serviços de notificações.
- Implementações de logging.

Exemplo de organização:

```text
infrastructure/
├── database/
├── repositories/
├── adapters/
├── providers/
└── logging/
```

A infraestrutura implementa os contratos definidos
pelas camadas internas.

## 7. Presentation Layer

Responsável pela comunicação entre a aplicação
e seus consumidores.

Contém:

- Controllers.
- Routes.
- Middlewares.
- Request Validators.
- HTTP Presenters.
- Error Handlers.

Controllers não devem concentrar regras de negócio.

Sua responsabilidade é receber entradas, validar
contratos de transporte, executar casos de uso
e apresentar respostas.

## 8. Dependency Rule

As dependências devem apontar para as camadas internas.

| Camada | Pode depender de |
| --- | --- |
| Domain | Próprio domínio |
| Application | Domain |
| Infrastructure | Application e Domain |
| Presentation | Application e Domain, quando necessário |
| Composition Root | Todas as camadas |

O domínio não deve importar:

- Express.
- Prisma.
- React.
- Bibliotecas de acesso ao banco.
- Controllers.
- Implementações de repositórios.

## 9. Dependency Injection

As dependências concretas devem ser fornecidas
externamente aos objetos que as utilizam.

```typescript
const repository = new InMemoryPriceRepository();

const listPricesUseCase =
    new ListPricesUseCase(repository);
```

O Composition Root é responsável por construir
e conectar as dependências da aplicação.

A injeção de dependências pode ser realizada
manualmente, sem exigir frameworks adicionais.

## 10. Fluxo de execução

```mermaid
sequenceDiagram
    participant Client
    participant Controller
    participant UseCase
    participant Repository
    participant Database

    Client->>Controller: HTTP Request
    Controller->>UseCase: Execute
    UseCase->>Repository: Access data through port
    Repository->>Database: Query
    Database-->>Repository: Data
    Repository-->>UseCase: Domain data
    UseCase-->>Controller: Output
    Controller-->>Client: HTTP Response
```

O fluxo de execução não deve ser confundido
com a direção das dependências de código.

## 11. Estrutura de referência

```text
src/
├── domain/
│   ├── entities/
│   ├── value-objects/
│   ├── services/
│   ├── events/
│   └── exceptions/
├── application/
│   ├── use-cases/
│   ├── ports/
│   ├── dtos/
│   └── exceptions/
├── infrastructure/
│   ├── database/
│   ├── repositories/
│   ├── adapters/
│   └── providers/
├── presentation/
│   └── http/
│       ├── controllers/
│       ├── routes/
│       ├── middlewares/
│       └── validators/
└── main/
    ├── config/
    ├── factories/
    ├── app.ts
    └── server.ts
```

A estrutura pode ser organizada por funcionalidades
quando o crescimento do sistema justificar essa mudança.

## 12. Princípios complementares

- Clean Code.
- SOLID.
- Object Calisthenics.
- Separation of Concerns.
- Dependency Inversion.
- DRY.
- KISS.
- YAGNI.

## 13. Estratégia de testes

| Camada | Testes prioritários |
| --- | --- |
| Domain | Testes unitários |
| Application | Testes unitários com dependências substituídas |
| Infrastructure | Testes de integração |
| Presentation | Testes de integração HTTP |
| Sistema completo | Testes End-to-End |

## 14. Boas práticas

- Priorizar composição.
- Evitar dependências circulares.
- Não expor modelos de persistência como entidades de domínio.
- Não utilizar frameworks dentro das regras de negócio.
- Evitar abstrações sem finalidade concreta.
- Documentar decisões arquiteturais relevantes.
- Aplicar a arquitetura proporcionalmente à complexidade.

## 15. Checklist de revisão

- [ ] O domínio está independente da infraestrutura.
- [ ] As responsabilidades estão bem definidas.
- [ ] Os casos de uso representam operações da aplicação.
- [ ] As dependências apontam para as camadas internas.
- [ ] Os controllers não concentram regras de negócio.
- [ ] Os contratos podem ser substituídos em testes.
- [ ] Não existem dependências circulares.
- [ ] As decisões arquiteturais estão documentadas.

## 16. Referências

- Robert C. Martin — Clean Architecture.
- Eric Evans — Domain-Driven Design.
- Martin Fowler — Patterns of Enterprise Application Architecture.
- https://blog.cleancoder.com/
- https://martinfowler.com/

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026
