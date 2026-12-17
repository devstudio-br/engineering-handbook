
# API Design

### `{Software Architecture — Dev Studio}`

## 1. Introdução

Este documento estabelece os padrões para o
desenvolvimento de APIs na Dev Studio.

As APIs devem possuir contratos claros,
comportamentos previsíveis, segurança,
documentação e facilidade de integração.

## 2. Estilo arquitetural

REST será a abordagem de referência.

Diretrizes:

- Utilizar recursos identificáveis por URIs.
- Respeitar a semântica dos métodos HTTP.
- Manter requisições stateless.
- Utilizar códigos HTTP adequados.
- Documentar contratos.
- Utilizar JSON como formato padrão quando aplicável.

GraphQL, WebSockets e outros protocolos poderão
ser adotados conforme os requisitos.

## 3. Versionamento

As APIs devem utilizar versionamento explícito
quando houver necessidade de evolução de contratos.

```text
/api/v1/flights
/api/v1/routes
/api/v1/transactions
/api/v1/tasks
```

Mudanças incompatíveis devem ser planejadas
e comunicadas aos consumidores.

## 4. Nomenclatura de recursos

Utilizar substantivos no plural.

Adequado:

```text
GET /api/v1/flights
GET /api/v1/flights/{id}
GET /api/v1/routes/{id}/prices
```

Inadequado:

```text
GET /api/v1/getFlights
POST /api/v1/createFlight
GET /api/v1/getAllPrices
```

Operações de negócio que não correspondem diretamente
a CRUD podem utilizar sub-recursos ou endpoints
de ação explicitamente documentados.

## 5. Métodos HTTP

| Método | Finalidade |
| --- | --- |
| GET | Consultar recursos |
| POST | Criar recursos ou executar operações |
| PUT | Substituir uma representação |
| PATCH | Atualizar parcialmente |
| DELETE | Remover recursos |
| HEAD | Consultar metadados |
| OPTIONS | Consultar opções de comunicação |

GET não deve produzir alterações de negócio.

PUT e DELETE devem respeitar sua semântica idempotente.

POST e PATCH podem exigir mecanismos adicionais
de idempotência conforme a operação.

## 6. Status Codes

| Código | Significado |
| --- | --- |
| 200 | OK |
| 201 | Created |
| 202 | Accepted |
| 204 | No Content |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 415 | Unsupported Media Type |
| 422 | Unprocessable Content |
| 429 | Too Many Requests |
| 500 | Internal Server Error |
| 503 | Service Unavailable |

Os códigos devem representar o resultado real
da operação.

Respostas 204 não devem possuir corpo.

## 7. Respostas de sucesso

A Dev Studio adotará um envelope data
para respostas JSON de recursos.

```json
{
    "data": {
        "id": "example-id",
        "origin": "GRU",
        "destination": "REC",
        "currentPriceInCents": 85000,
        "currency": "BRL",
        "classification": "GOOD"
    }
}
```

Respostas de criação devem utilizar 201
e incluir Location quando aplicável.

## 8. Respostas de erro

Utilizar Problem Details for HTTP APIs,
conforme RFC 9457.

Content-Type:

```text
application/problem+json
```

Exemplo:

```json
{
    "type": "https://example.com/problems/invalid-price",
    "title": "Invalid price",
    "status": 422,
    "detail": "Price must be greater than zero.",
    "instance": "/api/v1/price-analyses",
    "code": "INVALID_PRICE"
}
```

O campo code é uma extensão do padrão.

As URIs de tipos de problemas deverão ser definidas
conforme o domínio real do produto.

Não expor stack traces, credenciais ou informações
internas nas respostas.

## 9. Validação

Dados externos devem ser validados
antes da execução dos casos de uso.

Exemplo:

```typescript
import { z } from "zod";

export const analyzePriceSchema = z.object({
    routeId: z.string().uuid(),
    currentPriceInCents: z.number()
        .int()
        .positive()
        .max(Number.MAX_SAFE_INTEGER),
    currency: z.literal("BRL")
}).strict();
```

O exemplo considera uma operação restrita a BRL.

A validação deve considerar:

- Request Body.
- Query Parameters.
- Route Parameters.
- Headers relevantes.
- Tipos e formatos.
- Limites de tamanho.

A validação HTTP não substitui as invariantes
das entidades de domínio.

## 10. Paginação

Endpoints de coleção devem oferecer paginação
quando o volume de dados justificar.

```text
GET /api/v1/routes?page=1&limit=20
```

Exemplo de resposta:

```json
{
    "data": [
        {
            "id": "example-id",
            "origin": "GRU",
            "destination": "REC"
        }
    ],
    "meta": {
        "page": 1,
        "limit": 20,
        "total": 85,
        "totalPages": 5
    }
}
```

Diretrizes:

- Página inicial: 1.
- Limite padrão: 20.
- Limite máximo inicial: 100.
- Ordenação determinística.
- Validação dos parâmetros.

Cursor pagination pode ser adotada para coleções
extensas ou com alterações frequentes.

## 11. Filtros e ordenação

Exemplos:

```text
GET /api/v1/routes?origin=GRU&destination=REC

GET /api/v1/routes?sort=createdAt&order=desc

GET /api/v1/prices?currency=BRL&limit=20
```

Campos de ordenação devem utilizar uma lista
explícita de valores permitidos.

## 12. Autenticação

APIs que exigem autenticação devem utilizar
mecanismos adequados ao contexto do produto.

Exemplo de Bearer Token:

```http
Authorization: Bearer <access_token>
```

Diretrizes:

- Utilizar HTTPS.
- Validar assinatura e validade dos tokens.
- Definir expiração adequada.
- Proteger credenciais e chaves.
- Não registrar tokens nos logs.
- Planejar renovação e revogação de sessões.

## 13. Autorização

A autorização deve ser validada no backend.

Exemplos:

- Role-Based Access Control.
- Resource Ownership.
- Permission-Based Access Control.

O sistema deve verificar se o usuário possui
permissão para acessar ou modificar cada recurso.

A autenticação não implica autorização automática.

## 14. Segurança

- Validar entradas externas.
- Aplicar rate limiting.
- Configurar CORS conforme origens permitidas.
- Limitar o tamanho das requisições.
- Utilizar HTTPS.
- Evitar exposição excessiva de dados.
- Proteger operações contra acessos indevidos.
- Utilizar consultas parametrizadas.
- Avaliar riscos conforme OWASP API Security Top 10.

CORS não substitui autenticação ou autorização.

## 15. Idempotência

Operações críticas devem considerar a possibilidade
de requisições duplicadas.

Exemplo:

```http
POST /api/v1/transactions
Idempotency-Key: unique-request-key
```

O servidor deve controlar a associação entre chave,
consumidor, operação e conteúdo da requisição.

A mesma chave com conteúdo incompatível
deve produzir um conflito documentado.

## 16. Contratos OpenAPI

As APIs devem possuir documentação versionada
utilizando OpenAPI.

Exemplo:

```yaml
openapi: 3.1.0

info:
  title: FareRadar API
  version: 0.1.0

paths:
  /api/v1/price-analyses:
    post:
      summary: Analyze a flight price
      operationId: analyzePrice

      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              additionalProperties: false
              required:
                - routeId
                - currentPriceInCents
                - currency
              properties:
                routeId:
                  type: string
                  format: uuid
                currentPriceInCents:
                  type: integer
                  minimum: 1
                  maximum: 9007199254740991
                currency:
                  type: string
                  const: BRL

      responses:
        "200":
          description: Price successfully analyzed
          content:
            application/json:
              schema:
                type: object
                required:
                  - data
                properties:
                  data:
                    type: object
                    required:
                      - classification
                    properties:
                      classification:
                        type: string
                        enum:
                          - GOOD
                          - FAIR
                          - EXPENSIVE
                          - INSUFFICIENT_DATA

        "422":
          description: Invalid input

        "500":
          description: Internal server error
```

O exemplo é parcial.

Contratos definitivos devem incluir os esquemas
de erro, segurança e demais respostas aplicáveis.

## 17. Endpoints operacionais

| Endpoint | Finalidade |
| --- | --- |
| GET /health/live | Liveness check |
| GET /health/ready | Readiness check |
| GET /docs | Documentação interativa |
| GET /openapi.json | Contrato OpenAPI |

Endpoints de documentação e operação devem
possuir controles de acesso quando necessário.

## 18. Fluxo de requisição

```mermaid
sequenceDiagram
    participant Client
    participant API
    participant Validator
    participant UseCase
    participant Repository

    Client->>API: HTTP Request
    API->>Validator: Validate input

    alt Invalid input
        Validator-->>API: Validation error
        API-->>Client: 422 Problem Details
    else Valid input
        Validator-->>API: Validated data
        API->>UseCase: Execute
        UseCase->>Repository: Access data
        Repository-->>UseCase: Result
        UseCase-->>API: Output
        API-->>Client: 200 JSON
    end
```

## 19. Observabilidade

Cada requisição deve possuir contexto rastreável.

Informações recomendadas:

- Request ID.
- Método HTTP.
- Rota.
- Status Code.
- Tempo de resposta.
- Código de erro.

Dados sensíveis não devem ser registrados
sem necessidade e proteção adequada.

## 20. Testes de API

Os testes devem considerar:

- Respostas de sucesso.
- Entradas inválidas.
- Recursos inexistentes.
- Autenticação.
- Autorização.
- Paginação.
- Filtros.
- Conflitos.
- Idempotência, quando aplicável.
- Falhas de dependências.
- Compatibilidade com o contrato OpenAPI.

## 21. Checklist

- [ ] Os recursos possuem nomes consistentes.
- [ ] Os métodos HTTP são utilizados corretamente.
- [ ] Os códigos de resposta estão adequados.
- [ ] As entradas externas são validadas.
- [ ] Os erros seguem um contrato padronizado.
- [ ] A autenticação está protegida.
- [ ] A autorização é validada no backend.
- [ ] A paginação foi considerada.
- [ ] Os contratos estão documentados.
- [ ] Os endpoints possuem testes automatizados.
- [ ] Não existem informações sensíveis nas respostas.

## 22. Referências

- https://www.rfc-editor.org/rfc/rfc9110
- https://www.rfc-editor.org/rfc/rfc9457
- https://spec.openapis.org/oas/v3.1.0
- https://owasp.org/API-Security/
- https://swagger.io/

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026
