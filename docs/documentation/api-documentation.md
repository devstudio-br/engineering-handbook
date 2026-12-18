
# API Documentation

### `{Software Documentation — Dev Studio}`

## 1. Overview

Este documento estabelece os padrões
de documentação das APIs desenvolvidas
nos projetos da Dev Studio.

APIs devem possuir contratos claros,
versionados, verificáveis e acessíveis
aos consumidores autorizados.

## 2. Objectives

- Padronizar contratos de integração.
- Facilitar o consumo das APIs.
- Documentar entradas e respostas.
- Reduzir ambiguidades.
- Facilitar testes de integração.
- Garantir rastreabilidade.
- Documentar autenticação e segurança.
- Facilitar manutenção e evolução.

## 3. Documentation Standards

| Standard | Purpose |
|----------|---------|
| OpenAPI 3.1 | Especificação de APIs HTTP. |
| Swagger UI | Visualização interativa da especificação. |
| JSON Schema | Definição de estruturas de dados. |
| RFC 9110 | Semântica HTTP. |
| RFC 9457 | Problem Details para erros HTTP. |
| Semantic Versioning | Gerenciamento de versões. |

## 4. Documentation Principles

A documentação deve ser:

- Accurate.
- Complete.
- Consistent.
- Versioned.
- Testable.
- Secure.
- Accessible.

O contrato deve permanecer sincronizado
com a implementação.

## 5. API Documentation Structure

```text
docs/
└── api/
    ├── README.md
    ├── openapi.yaml
    ├── authentication.md
    ├── error-codes.md
    ├── examples/
    └── changelog.md
```

Projetos maiores podem dividir
a especificação em múltiplos arquivos.

## 6. API Metadata

A especificação deve identificar:

- API title.
- Description.
- API version.
- OpenAPI specification version.
- Available servers.
- Contact information, when appropriate.
- License, when applicable.

## 7. OpenAPI Specification

Example:

```yaml
openapi: 3.1.0

info:
  title: FareRadar API
  description: Flight price monitoring API.
  version: 0.1.0

servers:
  - url: http://localhost:3000
    description: Development

tags:
  - name: Routes
    description: Flight route operations

paths:
  /api/v1/routes/{id}/prices:
    get:
      tags:
        - Routes
      summary: Retrieve historical prices
      operationId: getRoutePriceHistory

      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
            format: uuid

      responses:
        '200':
          description: Price history retrieved
          content:
            application/json:
              schema:
                type: object
                required:
                  - data
                properties:
                  data:
                    type: array
                    items:
                      $ref: '#/components/schemas/PriceRecord'

        '404':
          description: Route not found
          content:
            application/problem+json:
              schema:
                $ref: '#/components/schemas/Problem'

components:
  schemas:
    PriceRecord:
      type: object
      required:
        - amountInCents
        - currency
        - recordedAt
      properties:
        amountInCents:
          type: integer
          minimum: 1
        currency:
          type: string
          pattern: '^[A-Z]{3}$'
        recordedAt:
          type: string
          format: date-time

    Problem:
      type: object
      required:
        - type
        - title
        - status
      properties:
        type:
          type: string
          format: uri-reference
        title:
          type: string
        status:
          type: integer
        detail:
          type: string
        instance:
          type: string
          format: uri-reference
```

O exemplo representa uma especificação
inicial e parcial de uma operação.

## 8. Endpoint Documentation

Cada endpoint deve documentar:

- HTTP method.
- Resource path.
- Operation identifier.
- Description.
- Authentication requirements.
- Authorization requirements.
- Path parameters.
- Query parameters.
- Request headers.
- Request body.
- Response schemas.
- HTTP status codes.
- Error responses.
- Examples.

## 9. Endpoint Naming

Utilizar recursos no plural
e nomenclatura consistente.

Examples:

```text
GET    /api/v1/routes
GET    /api/v1/routes/{id}
GET    /api/v1/routes/{id}/prices
POST   /api/v1/alerts
PATCH  /api/v1/alerts/{id}
DELETE /api/v1/alerts/{id}
```

Consultar o documento de API Design
para convenções adicionais.

## 10. Operation Identifiers

Operation IDs devem ser únicos
e descrever a operação.

Examples:

```text
listRoutes
getRouteById
getRoutePriceHistory
createPriceAlert
updatePriceAlert
deletePriceAlert
```

## 11. Request Parameters

| Location | Purpose |
|----------|---------|
| Path | Identificação de recursos. |
| Query | Filtros, paginação e ordenação. |
| Header | Metadados da requisição. |
| Cookie | Informações associadas a cookies. |

Documentar tipo, obrigatoriedade,
restrições e valores padrão.

## 12. Request Body

Example:

```json
{
  "routeId": "550e8400-e29b-41d4-a716-446655440000",
  "targetPriceInCents": 75000,
  "currency": "BRL"
}
```

O schema deve identificar:

- Required properties.
- Data types.
- Validation constraints.
- Accepted formats.
- Default values.
- Nullable properties.

## 13. Successful Responses

Utilizar o formato estabelecido
no documento de API Design.

```json
{
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "amountInCents": 85000,
    "currency": "BRL",
    "recordedAt": "2026-12-01T12:00:00Z"
  }
}
```

Respostas HTTP 204 não devem possuir body.

## 14. HTTP Status Codes

| Code | Description |
|------|-------------|
| 200 | Successful request. |
| 201 | Resource created. |
| 204 | Successful request without content. |
| 400 | Invalid request. |
| 401 | Authentication required or invalid. |
| 403 | Insufficient permissions. |
| 404 | Resource not found. |
| 409 | Resource conflict. |
| 422 | Semantically invalid content. |
| 429 | Rate limit exceeded. |
| 500 | Internal server error. |
| 503 | Service unavailable. |

Documentar somente os códigos
aplicáveis à operação.

## 15. Error Documentation

Utilizar Problem Details conforme RFC 9457.

Content-Type:

```text
application/problem+json
```

Example:

```json
{
  "type": "https://example.com/problems/invalid-route",
  "title": "Invalid flight route",
  "status": 400,
  "detail": "Origin and destination must be different.",
  "instance": "/api/v1/routes"
}
```

URIs de exemplo devem ser substituídas
por identificadores reais do produto.

Não expor stack traces,
consultas SQL ou detalhes sensíveis.

## 16. Authentication

Documentar o mecanismo efetivamente adotado.

Bearer token example:

```yaml
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT

security:
  - bearerAuth: []
```

Endpoints públicos devem declarar
a ausência de autenticação quando necessário.

```yaml
security: []
```

## 17. Authorization

Documentar:

- Required permissions.
- Allowed roles.
- Resource ownership rules.
- Access restrictions.
- Authorization errors.

Autenticação não substitui autorização.

## 18. Pagination

Seguir os padrões de API Design.

Example:

```http
GET /api/v1/routes?page=1&limit=20
```

```json
{
  "data": [],
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 0,
    "totalPages": 0
  }
}
```

Documentar:

- Default page.
- Default limit.
- Maximum limit.
- Total records.
- Pagination metadata.

## 19. Filtering and Sorting

Example:

```http
GET /api/v1/routes?origin=GRU&destination=GIG
```

```http
GET /api/v1/routes?sort=createdAt&order=desc
```

Documentar campos permitidos,
formatos e comportamento padrão.

## 20. Rate Limiting

Quando aplicável, documentar:

- Request limits.
- Measurement window.
- Rate limit scope.
- Retry behavior.
- HTTP 429 responses.
- Retry-After header, when provided.

Não inventar limites inexistentes.

## 21. Idempotency

Operações que utilizam mecanismos
de idempotência devem documentar:

- Supported operations.
- Idempotency key format.
- Key expiration.
- Duplicate request behavior.
- Conflict behavior.

Example:

```http
Idempotency-Key: unique-request-identifier
```

## 22. Swagger UI Integration

Node.js and Express example:

```bash
npm install swagger-ui-express yamljs
npm install -D @types/swagger-ui-express @types/yamljs
```

```typescript
import express from 'express';
import swaggerUi from 'swagger-ui-express';
import YAML from 'yamljs';
import path from 'node:path';

const app = express();

const specification = YAML.load(
  path.resolve(process.cwd(), 'docs/api/openapi.yaml')
);

app.use(
  '/api/docs',
  swaggerUi.serve,
  swaggerUi.setup(specification)
);

export default app;
```

Example URL:

```text
http://localhost:3000/api/docs
```

Adaptar o caminho ao layout real
do repositório e ao ambiente de execução.

Em produção, avaliar a necessidade
de restringir o acesso à documentação.

## 23. Request Examples

Example using cURL:

```bash
curl -X GET \
  "http://localhost:3000/api/v1/routes" \
  -H "Accept: application/json"
```

Authenticated request:

```bash
curl -X GET \
  "http://localhost:3000/api/v1/alerts" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

Utilizar apenas credenciais fictícias
nos exemplos.

## 24. Environment Documentation

| Environment | Purpose |
|-------------|---------|
| Development | Desenvolvimento local. |
| Testing | Testes automatizados. |
| Staging | Validação antes da produção. |
| Production | Utilização real. |

Documentar somente servidores existentes
ou claramente identificados como planejados.

## 25. API Versioning

Major API versions podem ser
representadas no caminho.

```text
/api/v1/routes
/api/v2/routes
```

A versão da especificação OpenAPI,
a versão do software e a versão pública
da API representam conceitos distintos.

## 26. Deprecation Policy

Operações descontinuadas devem
ser identificadas na especificação.

```yaml
deprecated: true
```

Documentar:

- Reason for deprecation.
- Replacement endpoint.
- Migration instructions.
- Expected removal date, when defined.

## 27. Contract Validation

Validar a especificação OpenAPI
durante o processo de integração contínua.

Example:

```bash
npx @redocly/cli lint docs/api/openapi.yaml
```

No pipeline definitivo, utilizar
uma versão fixada da ferramenta.

Validar também a compatibilidade
entre contratos e respostas reais.

## 28. Contract Testing

Testes devem verificar:

- Request validation.
- Response schemas.
- Required properties.
- HTTP status codes.
- Error formats.
- Authentication.
- Authorization.
- Backward compatibility.

A documentação não substitui
os testes de integração.

## 29. Documentation Workflow

```mermaid
flowchart TD
    A[Requirement] --> B[API Contract]
    B --> C[OpenAPI Specification]
    C --> D[Implementation]
    D --> E[Integration Tests]
    E --> F[Contract Validation]
    F --> G{Valid?}
    G -->|No| H[Review Contract or Implementation]
    H --> D
    G -->|Yes| I[Publish Documentation]
```

## 30. API Documentation Quality Checklist

- [ ] OpenAPI specification valid.
- [ ] Endpoints documented.
- [ ] Parameters documented.
- [ ] Request schemas defined.
- [ ] Response schemas defined.
- [ ] HTTP status codes documented.
- [ ] Error responses documented.
- [ ] Authentication documented.
- [ ] Authorization documented.
- [ ] Examples validated.
- [ ] Contract tests passed.
- [ ] Documentation versioned.
- [ ] No sensitive information.

## 31. Anti-patterns

Evitar:

- Endpoints sem documentação.
- Contratos incompatíveis com o código.
- Exemplos inválidos.
- Códigos HTTP incorretos.
- Exposição de credenciais.
- Alterações incompatíveis não documentadas.
- Schemas excessivamente genéricos.
- Documentação gerada sem validação.

## 32. Related Documents

- [API Design](../architecture/api-design.md)
- [Backend Architecture](../architecture/backend-architecture.md)
- [Integration Testing](../quality/integration-testing.md)
- [Semantic Versioning](../version-control/semantic-versioning.md)
- [CI/CD](../devops/ci-cd.md)
- [Requirements](./requirements.md)

## 33. References

- [OpenAPI Specification](https://spec.openapis.org/oas/v3.1.0)
- [Swagger](https://swagger.io/)
- [JSON Schema](https://json-schema.org/)
- [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457)
- [Redocly](https://redocly.com/docs/cli/)

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026