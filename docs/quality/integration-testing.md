
# Integration Testing

## 1. Overview

Este documento estabelece os padrões de testes de integração
adotados pelos projetos da Dev Studio.

Testes de integração verificam a comunicação e o comportamento
entre diferentes componentes, módulos, serviços e dependências
de uma aplicação.

## 2. Objectives

- Validar a comunicação entre componentes.
- Garantir a integridade dos dados.
- Identificar problemas de integração.
- Validar contratos de API.
- Verificar operações de persistência.
- Reduzir falhas entre camadas.
- Garantir a compatibilidade entre serviços.

## 3. Integration Testing Scope

Os testes de integração podem validar:

- REST APIs.
- Controllers.
- Repositories.
- Database connections.
- Database migrations.
- Authentication.
- Authorization.
- External service adapters.
- Transactions.
- Serialization and deserialization.

## 4. Unit Testing vs Integration Testing

| Characteristic | Unit | Integration |
|----------------|------|-------------|
| Scope | Unidade isolada | Múltiplos componentes |
| Database | Substituído | Pode utilizar banco real |
| Dependencies | Isoladas | Parcialmente reais |
| Execution | Geralmente rápida | Geralmente mais lenta |
| Objective | Validar comportamento isolado | Validar comunicação |

## 5. Integration Architecture

```mermaid
flowchart TD
    A[Integration Test] --> B[HTTP Request]
    B --> C[Controller]
    C --> D[Use Case]
    D --> E[Repository]
    E --> F[(Test Database)]
    F --> E
    E --> D
    D --> C
    C --> G[HTTP Response]
    G --> H[Assertions]
```

Os testes devem validar a integração real
entre os componentes selecionados.

## 6. Test Organization

```text
backend/
├── src/
│   ├── domain/
│   ├── application/
│   ├── infrastructure/
│   └── presentation/
└── tests/
    ├── unit/
    ├── integration/
    │   ├── api/
    │   ├── repositories/
    │   ├── database/
    │   └── services/
    ├── fixtures/
    └── helpers/
```

Convenção de arquivos:

```text
flights.integration.test.ts
price.repository.integration.test.ts
database.integration.test.ts
auth.integration.test.ts
```

## 7. Database Integration

Testes de persistência devem verificar:

- Criação de registros.
- Consulta de registros.
- Atualização de registros.
- Exclusão de registros.
- Relacionamentos.
- Restrições de integridade.
- Transações.
- Unicidade.
- Comportamento de migrations.

Sempre que possível, utilizar o mesmo mecanismo
de banco de dados adotado em produção.

Um banco SQLite em memória, por exemplo, não substitui
completamente testes específicos de PostgreSQL.

## 8. Test Database

O ambiente de testes deve utilizar um banco
independente dos ambientes de desenvolvimento e produção.

Exemplo de configuração:

```env
NODE_ENV=test
DATABASE_URL=postgresql://test:test@localhost:5433/devstudio_test
```

As credenciais acima são fictícias e destinadas
exclusivamente a um ambiente local de testes.

Regras:

- Nunca executar testes destrutivos em produção.
- Utilizar dados fictícios.
- Aplicar migrations antes dos testes.
- Preparar os dados necessários.
- Limpar os registros após a execução.
- Garantir isolamento entre testes.

## 9. Test Lifecycle

```mermaid
flowchart TD
    A[Start Test Environment] --> B[Apply Migrations]
    B --> C[Prepare Fixtures]
    C --> D[Execute Integration Tests]
    D --> E[Validate Results]
    E --> F[Clean Test Data]
    F --> G[Stop Test Environment]
```

Hooks recomendados:

| Hook | Responsibility |
|------|----------------|
| beforeAll | Inicializar recursos compartilhados. |
| beforeEach | Preparar dados de cada teste. |
| afterEach | Limpar dados e restaurar estado. |
| afterAll | Encerrar conexões e recursos. |

## 10. API Integration Testing

APIs REST devem ser testadas considerando:

- HTTP methods.
- Status codes.
- Request validation.
- Response structure.
- Authentication.
- Authorization.
- Error handling.
- Persistence.
- Business rules.

### Example with Supertest

```typescript
import request from 'supertest';
import { describe, it, expect } from 'vitest';
import { app } from '../../src/app';

describe('GET /api/v1/flights', () => {
    it('should return available flights', async () => {
        const response = await request(app)
            .get('/api/v1/flights');

        expect(response.status).toBe(200);
        expect(Array.isArray(response.body.data)).toBe(true);
    });
});
```

O exemplo pressupõe uma aplicação Express exportada,
um endpoint implementado e um banco de testes configurado.

## 11. Request Validation

```typescript
describe('POST /api/v1/flights', () => {
    it('should reject an invalid price', async () => {
        const response = await request(app)
            .post('/api/v1/flights')
            .send({
                origin: 'GRU',
                destination: 'GIG',
                price: -100,
            });

        expect(response.status).toBe(400);
    });
});
```

Os dados e códigos HTTP devem respeitar
o contrato estabelecido pela API.

## 12. Testcontainers

Testcontainers permite criar dependências reais
e temporárias durante a execução dos testes.

Dependências comuns:

- PostgreSQL.
- MySQL.
- MongoDB.
- Redis.
- Message brokers.

### Example

```typescript
import { PostgreSqlContainer }
    from '@testcontainers/postgresql';

const container = await new PostgreSqlContainer(
    'postgres:16-alpine'
).start();

const databaseUrl = container.getConnectionUri();

// Configure the application with databaseUrl.
// Apply migrations.
// Execute integration tests.

await container.stop();
```

A inicialização e o encerramento devem ser organizados
nos hooks de testes, garantindo a liberação dos recursos
mesmo quando ocorrerem falhas.

O ambiente deve possuir um runtime de containers compatível.

## 13. Fixtures and Test Data

Fixtures representam dados conhecidos e controlados
utilizados durante os testes.

```typescript
export const flightFixture = {
    origin: 'GRU',
    destination: 'GIG',
    price: 450,
    currency: 'BRL',
};
```

Fixtures devem ser:

- Reproduzíveis.
- Pequenas.
- Representativas.
- Independentes.
- Livres de informações pessoais reais.

## 14. External Services

Integrações com serviços externos devem utilizar,
conforme a necessidade:

- Sandbox environments.
- Controlled HTTP servers.
- Contract tests.
- Stubs.
- Service virtualization.

Evitar chamadas a serviços pagos ou imprevisíveis
durante a execução rotineira dos testes.

Testes contra serviços reais podem ser executados
em pipelines específicos e ambientes autorizados.

## 15. Contract Testing

Testes de contrato verificam se consumidores
e fornecedores respeitam uma interface acordada.

Devem considerar:

- Request schemas.
- Response schemas.
- Required fields.
- Data types.
- Error formats.
- API compatibility.

Ferramentas como Pact e validadores OpenAPI
podem ser utilizadas quando aplicável.

## 16. FareRadar Integration Scenarios

| Scenario | Expected Result |
|----------|-----------------|
| Search available routes | Matching routes returned |
| Search unknown route | Defined empty response |
| Retrieve historical prices | Correct historical records |
| Submit invalid price | Validation error |
| Analyze current price | Correct classification |
| Persist price observation | Record saved successfully |
| Database unavailable | Controlled service error |

Os resultados devem ser definidos conforme
os requisitos e contratos do produto.

## 17. Recommended Tools

| Technology | Tool |
|------------|------|
| Node.js | Supertest |
| TypeScript | Vitest or Jest |
| Python | Pytest and HTTPX |
| Containers | Testcontainers |
| API Contracts | Pact |
| API Validation | OpenAPI validators |

## 18. Running Tests

Exemplo de script no package.json:

```json
{
    "scripts": {
        "test:integration": "vitest run tests/integration"
    }
}
```

Execution:

```bash
npm run test:integration
```

## 19. Quality Requirements

- Todos os testes obrigatórios devem ser aprovados.
- Utilizar ambientes isolados.
- Validar os contratos críticos da API.
- Testar operações relevantes de persistência.
- Garantir a limpeza dos recursos.
- Executar migrations no ambiente de testes.
- Integrar os testes ao pipeline de CI.

## 20. Anti-patterns

Evitar:

- Utilizar o banco de produção.
- Depender da ordem de execução.
- Compartilhar dados mutáveis entre testes.
- Substituir todas as integrações por mocks.
- Ignorar falhas de conexão.
- Utilizar esperas fixas desnecessárias.
- Deixar containers e conexões ativos.
- Utilizar dados pessoais reais.

## 21. Related Documents

- [Unit Testing](./unit-testing.md)
- [End-to-End Testing](./e2e-testing.md)
- [Environment Testing](./environment-testing.md)
- [Database Design](../architecture/database-design.md)
- [API Design](../architecture/api-design.md)
- [Docker](../devops/docker.md)
- [CI/CD](../devops/ci-cd.md)

## 22. References

- [Testcontainers](https://testcontainers.com/)
- [Testcontainers for Node.js](https://node.testcontainers.org/)
- [Supertest](https://github.com/ladjs/supertest)
- [Pact](https://docs.pact.io/)
- [HTTPX](https://www.python-httpx.org/)

---

Dev Studio | Engineering Handbook
