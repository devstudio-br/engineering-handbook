
# Naming Conventions

### `{Coding Standards — Dev Studio}`

## 1. Introdução

Este documento estabelece as convenções de
nomenclatura utilizadas nos projetos da Dev Studio.

## 2. Idioma

- Código-fonte: inglês.
- Variáveis, funções e classes: inglês.
- Branches e commits: inglês.
- Documentação técnica: português.
- Interface do usuário: conforme o produto.

## 3. Convenções TypeScript e JavaScript

| Elemento | Convenção | Exemplo |
| --- | --- | --- |
| Variáveis | camelCase | currentPrice |
| Funções | camelCase | calculateAverage |
| Métodos | camelCase | findById |
| Classes | PascalCase | PriceHistory |
| Interfaces | PascalCase | PriceRepository |
| Types | PascalCase | PriceClassification |
| Enums | PascalCase | FlightStatus |
| Constantes globais | UPPER_SNAKE_CASE | MAX_PRICE |
| Booleanos | camelCase | isAvailable |

## 4. Nomenclatura de funções

Funções e métodos devem utilizar verbos
que representem suas responsabilidades.

Exemplos:

- createUser
- calculateAveragePrice
- findFlightById
- updateTransaction
- deleteTask
- validateEmail
- classifyPrice

## 5. Booleanos

Utilize nomes que expressem condições.

```typescript
const isAuthenticated = true;
const hasPermission = false;
const canEditTask = true;
const shouldRefreshPrices = false;
```

## 6. Arquivos e diretórios

Diretórios devem utilizar kebab-case.

Arquivos TypeScript de backend devem utilizar
kebab-case e sufixos que indiquem responsabilidade.

```text
price.entity.ts
money.value-object.ts
price.repository.ts
price.service.ts
analyze-price.use-case.ts
price.controller.ts
price.routes.ts
price.dto.ts
price.service.test.ts
```

## 7. Frontend React

Componentes React devem utilizar PascalCase.

Hooks devem utilizar camelCase e prefixo use.

```text
components/
├── PriceCard/
│   ├── PriceCard.tsx
│   ├── styles.ts
│   └── PriceCard.test.tsx
└── SearchForm/
    ├── SearchForm.tsx
    └── styles.ts

hooks/
├── useFlightSearch.ts
└── usePriceHistory.ts
```

## 8. Banco de dados relacional

Utilize snake_case para tabelas e colunas.

Tabelas devem possuir nomes no plural.

Exemplos:

- users
- flights
- flight_prices
- transactions
- created_at
- updated_at
- user_id
- flight_id

Chaves primárias devem utilizar id quando apropriado.

## 9. APIs REST

Utilize substantivos no plural para recursos.

```text
GET    /api/v1/flights
GET    /api/v1/flights/:id
POST   /api/v1/flights
PATCH  /api/v1/flights/:id
DELETE /api/v1/flights/:id
```

Propriedades JSON devem utilizar camelCase.

Parâmetros compostos de URL podem utilizar kebab-case.

## 10. Variáveis de ambiente

Utilize UPPER_SNAKE_CASE.

```text
DATABASE_URL
API_PORT
JWT_SECRET
NODE_ENV
FRONTEND_URL
```

Valores sensíveis não devem ser versionados.

## 11. Testes

Os nomes dos testes devem descrever
o comportamento esperado.

```typescript
describe("PriceClassifier", () => {
    it("should classify a low price as good", () => {
        // Arrange
        // Act
        // Assert
    });
});
```

## 12. Branches

```text
feature/12-price-analysis
fix/25-invalid-date
docs/30-api-documentation
refactor/42-price-service
test/51-price-classifier
```

## 13. Checklist

- [ ] Os nomes estão em inglês.
- [ ] As convenções de capitalização foram respeitadas.
- [ ] Os nomes representam suas responsabilidades.
- [ ] Não existem abreviações desnecessárias.
- [ ] Arquivos seguem o padrão da arquitetura.
- [ ] Recursos da API possuem nomes consistentes.

## 14. Referências

- https://www.typescriptlang.org/docs/
- https://react.dev/
- https://eslint.org/

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026
