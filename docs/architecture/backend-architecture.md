
# Backend Architecture

### `{Software Architecture — Dev Studio}`

## 1. Introdução

A arquitetura backend da Dev Studio busca construir
serviços seguros, modulares, testáveis e independentes
de detalhes de infraestrutura.

A abordagem de referência utiliza Clean Architecture,
SOLID, Clean Code e Object Calisthenics.

## 2. Tecnologias de referência

| Tecnologia | Finalidade |
| --- | --- |
| Node.js | Ambiente de execução |
| TypeScript | Tipagem estática |
| Express | Framework HTTP |
| Prisma | ORM |
| PostgreSQL | Persistência |
| Zod | Validação de contratos |
| Pino | Logging estruturado |
| Vitest | Testes unitários |
| Supertest | Testes HTTP |
| OpenAPI | Contratos da API |
| Docker | Containerização |

## 3. Estilo arquitetural

A abordagem inicial será o monólito modular.

Características:

- Uma unidade principal de implantação do backend.
- Separação lógica de responsabilidades.
- Módulos de negócio independentes.
- Comunicação interna por contratos.
- Infraestrutura compartilhada quando apropriado.

A adoção de microsserviços deverá ser justificada
por requisitos técnicos ou de negócio.

## 4. Estrutura de diretórios

```text
backend/
├── prisma/
│   ├── migrations/
│   ├── schema.prisma
│   └── seed.ts
├── src/
│   ├── domain/
│   │   ├── entities/
│   │   ├── value-objects/
│   │   ├── services/
│   │   └── exceptions/
│   ├── application/
│   │   ├── use-cases/
│   │   ├── ports/
│   │   ├── dtos/
│   │   └── exceptions/
│   ├── infrastructure/
│   │   ├── database/
│   │   ├── repositories/
│   │   ├── adapters/
│   │   └── providers/
│   ├── presentation/
│   │   └── http/
│   │       ├── controllers/
│   │       ├── routes/
│   │       ├── middlewares/
│   │       ├── presenters/
│   │       └── validators/
│   └── main/
│       ├── config/
│       ├── factories/
│       ├── app.ts
│       └── server.ts
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── e2e/
│   ├── environment/
│   ├── fixtures/
│   └── doubles/
├── .env.example
├── Dockerfile
├── package.json
└── tsconfig.json
```

A estrutura pode evoluir para módulos por funcionalidade,
preservando os limites entre as camadas.

## 5. Entities

Entidades representam conceitos de negócio
que possuem identidade própria.

Devem controlar seus comportamentos e invariantes.

Exemplos:

- Flight.
- User.
- Transaction.
- Task.
- Project.

Entidades não devem depender diretamente do ORM.

## 6. Value Objects

Value Objects representam conceitos definidos
por seus valores, sem identidade própria.

Exemplo:

```typescript
export class AirportCode {
    private constructor(
        private readonly value: string
    ) {}

    static create(value: string): AirportCode {
        const normalized = value.trim().toUpperCase();

        if (!/^[A-Z]{3}$/.test(normalized)) {
            throw new Error("Invalid airport code.");
        }

        return new AirportCode(normalized);
    }

    equals(other: AirportCode): boolean {
        return this.value === other.value;
    }

    toString(): string {
        return this.value;
    }
}
```

A validação acima verifica apenas o formato.
A existência do aeroporto exige validação adicional.

## 7. Repository Contracts

Contratos de persistência devem ser definidos
nas camadas internas.

```typescript
export interface PriceHistoryRepository {
    findByRoute(
        routeId: string
    ): Promise<readonly number[]>;
}
```

A implementação concreta deve permanecer
na infraestrutura.

O contrato acima é simplificado para fins didáticos.

## 8. Use Cases

Casos de uso representam operações da aplicação.

Exemplos:

- AnalyzePriceUseCase.
- RegisterTransactionUseCase.
- CompleteTaskUseCase.
- CreateProjectUseCase.

Exemplo:

```typescript
interface PriceAnalysisInput {
    routeId: string;
    currentPriceInCents: number;
}

type PriceClassification =
    "GOOD" | "FAIR" | "EXPENSIVE" | "INSUFFICIENT_DATA";

interface PriceClassifier {
    classify(
        currentPriceInCents: number,
        history: readonly number[]
    ): PriceClassification;
}

export class AnalyzePriceUseCase {
    constructor(
        private readonly repository: PriceHistoryRepository,
        private readonly classifier: PriceClassifier
    ) {}

    async execute(
        input: PriceAnalysisInput
    ): Promise<PriceClassification> {
        const history = await this.repository.findByRoute(
            input.routeId
        );

        return this.classifier.classify(
            input.currentPriceInCents,
            history
        );
    }
}
```

O caso de uso orquestra as dependências.
A regra de classificação permanece isolada.

## 9. DTOs

Data Transfer Objects representam contratos
de entrada e saída entre camadas.

```typescript
export interface AnalyzePriceInputDTO {
    routeId: string;
    currentPriceInCents: number;
}

export interface AnalyzePriceOutputDTO {
    classification: PriceClassification;
}
```

DTOs não substituem entidades de domínio.

Interfaces TypeScript não realizam validação
em tempo de execução.

## 10. Controllers

Controllers devem tratar a comunicação HTTP
e delegar operações aos casos de uso.

```typescript
import type { Request, Response } from "express";
import { z } from "zod";

const analysisSchema = z.object({
    routeId: z.string().uuid(),
    currentPriceInCents: z.number()
        .int()
        .positive()
        .max(Number.MAX_SAFE_INTEGER)
});

export class PriceController {
    constructor(
        private readonly useCase: AnalyzePriceUseCase
    ) {}

    async analyze(
        request: Request,
        response: Response
    ): Promise<void> {
        const input = analysisSchema.parse(request.body);
        const classification = await this.useCase.execute(input);

        response.status(200).json({
            data: { classification }
        });
    }
}
```

Erros devem ser encaminhados ao middleware
centralizado de tratamento de exceções.

## 11. Middlewares

Middlewares são responsáveis por comportamentos
relacionados ao ciclo de requisições HTTP.

Exemplos:

- Authentication.
- Authorization.
- Request Logging.
- Request Validation.
- Rate Limiting.
- Error Handling.
- Request ID.

Regras de negócio não devem ser concentradas
em middlewares HTTP.

## 12. Composition Root

O Composition Root conecta as implementações
concretas aos contratos da aplicação.

```typescript
export function makePriceController() {
    const repository = new PrismaPriceHistoryRepository();
    const classifier = new HistoricalPriceClassifier();

    const useCase = new AnalyzePriceUseCase(
        repository,
        classifier
    );

    return new PriceController(useCase);
}
```

As classes concretas são ilustrativas e deverão
ser implementadas nos respectivos módulos.

## 13. Inicialização da aplicação

Separar a construção da aplicação HTTP
da inicialização do servidor.

Arquivo app.ts:

```typescript
import express from "express";

export function createApp() {
    const app = express();

    app.use(express.json({ limit: "1mb" }));

    app.get("/health/live", (_, response) => {
        response.status(200).json({ status: "ok" });
    });

    return app;
}
```

Arquivo server.ts:

```typescript
import { createApp } from "./app";

const app = createApp();
const port = Number(process.env.PORT ?? 3000);

app.listen(port);
```

A implementação de produção deverá validar
a configuração e realizar encerramento gracioso.

A separação permite testar a aplicação HTTP
sem iniciar um servidor manualmente.

## 14. Fluxo de execução

```mermaid
flowchart TD
    Request[HTTP Request]
    Middleware[Middleware]
    Controller[Controller]
    UseCase[Use Case]
    Domain[Domain Service]
    Port[Repository Port]
    Repository[Repository Implementation]
    Database[(PostgreSQL)]

    Request --> Middleware
    Middleware --> Controller
    Controller --> UseCase
    UseCase --> Domain
    UseCase --> Port
    Port --> Repository
    Repository --> Database
```

O diagrama representa o fluxo de execução,
não as dependências de importação.

## 15. Tratamento de erros

Erros devem ser classificados conforme sua origem.

| Categoria | Exemplo |
| --- | --- |
| Validation Error | Entrada inválida |
| Domain Error | Violação de regra de negócio |
| Not Found Error | Recurso inexistente |
| Conflict Error | Conflito de estado |
| Authentication Error | Identidade não autenticada |
| Authorization Error | Permissão insuficiente |
| Infrastructure Error | Falha de dependência externa |

Erros internos não devem expor stack traces,
credenciais ou detalhes de infraestrutura ao cliente.

## 16. Segurança

- Validar todas as entradas externas.
- Aplicar autenticação quando necessária.
- Verificar autorização por recurso.
- Utilizar consultas parametrizadas.
- Configurar CORS adequadamente.
- Aplicar rate limiting.
- Utilizar HTTPS em produção.
- Armazenar segredos fora do código-fonte.
- Não registrar senhas, tokens ou dados sensíveis.
- Atualizar dependências regularmente.

## 17. Logging e observabilidade

Os logs devem ser estruturados e possuir contexto.

Informações recomendadas:

- Timestamp.
- Log Level.
- Request ID.
- HTTP Method.
- Route.
- Status Code.
- Response Time.
- Error Code.

Métricas de disponibilidade, latência e erros
devem ser acompanhadas conforme o ambiente.

## 18. Health Checks

| Endpoint | Finalidade |
| --- | --- |
| GET /health/live | Verificar se o processo está ativo |
| GET /health/ready | Verificar se pode receber tráfego |

O readiness check deve considerar as dependências
essenciais para o funcionamento da aplicação.

## 19. Estratégia de testes

- Testar entidades e Value Objects isoladamente.
- Testar casos de uso com repositórios substituídos.
- Testar repositórios com banco de dados de teste.
- Testar endpoints com Supertest.
- Testar fluxos completos com Playwright.
- Validar inicialização e dependências dos containers.

## 20. Checklist

- [ ] O domínio não depende de frameworks.
- [ ] Os controllers não concentram regras de negócio.
- [ ] Os casos de uso possuem responsabilidades claras.
- [ ] As dependências são injetadas.
- [ ] Os contratos externos são validados.
- [ ] Os erros são tratados centralmente.
- [ ] Os logs não expõem informações sensíveis.
- [ ] Os endpoints possuem testes relevantes.
- [ ] Os health checks estão disponíveis.
- [ ] A aplicação pode ser executada em containers.

## 21. Referências

- https://nodejs.org/
- https://expressjs.com/
- https://www.prisma.io/docs/
- https://zod.dev/
- https://vitest.dev/
- https://owasp.org/

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026
