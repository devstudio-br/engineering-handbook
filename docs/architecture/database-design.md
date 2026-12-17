
# Database Design

### `{Software Architecture — Dev Studio}`

## 1. Introdução

Este documento estabelece os padrões de modelagem,
persistência, integridade e manutenção dos bancos
de dados utilizados nos produtos da Dev Studio.

## 2. Objetivos

- Garantir integridade dos dados.
- Reduzir redundâncias desnecessárias.
- Facilitar consultas e manutenção.
- Garantir rastreabilidade de alterações.
- Promover segurança e consistência.
- Padronizar migrations e ambientes.

## 3. Tecnologias de referência

| Tecnologia | Finalidade |
| --- | --- |
| PostgreSQL | Banco relacional de referência |
| MySQL | Alternativa relacional |
| MongoDB | Persistência documental |
| Prisma | ORM e migrations |
| Supabase | Plataforma baseada em PostgreSQL |

A escolha deve considerar os requisitos de cada produto.

## 4. Etapas da modelagem

```mermaid
flowchart LR
    Requirements[Requisitos]
    Conceptual[Modelo Conceitual]
    Logical[Modelo Lógico]
    Physical[Modelo Físico]
    Migration[Migrations]
    Database[(Database)]

    Requirements --> Conceptual
    Conceptual --> Logical
    Logical --> Physical
    Physical --> Migration
    Migration --> Database
```

### Modelo conceitual

Identifica entidades, relacionamentos e conceitos
relevantes para o negócio.

### Modelo lógico

Define atributos, cardinalidades, chaves
e restrições de integridade.

### Modelo físico

Define tabelas, tipos de dados, índices,
constraints e detalhes do SGBD.

## 5. Convenções de nomenclatura

| Elemento | Convenção | Exemplo |
| --- | --- | --- |
| Tabelas | snake_case plural | flight_prices |
| Colunas | snake_case | collected_at |
| Primary Key | id | id |
| Foreign Key | entidade_id | route_id |
| Índices | idx_tabela_colunas | idx_prices_route |
| Unique Constraints | uq_tabela_colunas | uq_airports_code |
| Check Constraints | ck_tabela_regra | ck_prices_positive |

## 6. Chaves primárias

UUIDs são recomendados para entidades que precisam
de identificadores distribuídos ou públicos.

Identificadores numéricos também podem ser utilizados
quando forem adequados aos requisitos.

```sql
CREATE TABLE airports (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code VARCHAR(3) NOT NULL UNIQUE,
    name VARCHAR(150) NOT NULL,
    city VARCHAR(100) NOT NULL,
    country_code CHAR(2) NOT NULL,
    CONSTRAINT ck_airports_code
        CHECK (code ~ '^[A-Z]{3}$')
);
```

O exemplo utiliza PostgreSQL.

UUIDs não substituem mecanismos de autorização.

## 7. Relacionamentos

### One-to-One

Uma entidade está associada a no máximo
uma entidade correspondente.

### One-to-Many

Uma entidade pode possuir diversos registros associados.

Exemplo: uma rota possui vários registros de preços.

### Many-to-Many

Diversos registros podem estar associados
a diversos registros de outra entidade.

Deve ser utilizada uma tabela associativa
em bancos relacionais.

## 8. Diagrama Entidade-Relacionamento

Exemplo simplificado do FareRadar:

```mermaid
erDiagram
    AIRPORTS ||--o{ ROUTES : origin
    AIRPORTS ||--o{ ROUTES : destination
    ROUTES ||--o{ FLIGHT_PRICES : contains

    AIRPORTS {
        uuid id PK
        string code UK
        string name
        string city
        string country_code
    }

    ROUTES {
        uuid id PK
        uuid origin_id FK
        uuid destination_id FK
        datetime created_at
    }

    FLIGHT_PRICES {
        uuid id PK
        uuid route_id FK
        bigint price_in_cents
        string currency
        date departure_date
        datetime collected_at
    }
```

O modelo deverá ser refinado conforme
os requisitos do produto.

## 9. Normalização

### Primeira Forma Normal — 1FN

Os atributos devem representar valores atômicos
de acordo com o modelo relacional.

### Segunda Forma Normal — 2FN

A tabela deve estar na 1FN e os atributos não-chave
devem depender integralmente das chaves candidatas.

### Terceira Forma Normal — 3FN

A tabela deve estar na 2FN e evitar dependências
transitivas inadequadas entre atributos não-chave.

A 3FN será uma referência inicial para modelos relacionais.

Desnormalizações devem ser justificadas por requisitos
de desempenho ou características do domínio.

## 10. Tipos de dados

| Informação | Tipo PostgreSQL |
| --- | --- |
| Identificador | UUID ou BIGINT |
| Texto curto | VARCHAR ou TEXT |
| Texto longo | TEXT |
| Valor monetário | BIGINT em unidade mínima ou NUMERIC |
| Data | DATE |
| Instante temporal | TIMESTAMPTZ |
| Estado booleano | BOOLEAN |
| Dados semiestruturados | JSONB |

Valores monetários não devem utilizar tipos
de ponto flutuante para cálculos financeiros exatos.

## 11. Valores monetários

Valores financeiros devem possuir unidade
e moeda explicitamente definidas.

Exemplo:

```sql
price_in_cents BIGINT NOT NULL,
currency CHAR(3) NOT NULL
```

O uso de centavos é adequado para moedas
com duas casas decimais, como BRL e USD.

Outras moedas podem exigir unidades diferentes.

Valores BIGINT devem ser convertidos explicitamente
ao atravessar contratos JSON.

## 12. Constraints

Regras de integridade devem ser protegidas
também no banco de dados.

Exemplo:

```sql
CREATE TABLE routes (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    origin_id UUID NOT NULL
        REFERENCES airports(id),

    destination_id UUID NOT NULL
        REFERENCES airports(id),

    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT ck_routes_distinct_airports
        CHECK (origin_id <> destination_id),

    CONSTRAINT uq_routes_airports
        UNIQUE (origin_id, destination_id)
);
```

A regra impede rotas com origem e destino iguais
e evita duplicação de rotas direcionais.

## 13. Histórico de preços

```sql
CREATE TABLE flight_prices (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),

    route_id UUID NOT NULL
        REFERENCES routes(id),

    price_in_cents BIGINT NOT NULL,

    currency CHAR(3) NOT NULL,

    departure_date DATE NOT NULL,

    collected_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),

    CONSTRAINT ck_prices_positive
        CHECK (price_in_cents > 0)
);
```

Registros históricos devem preservar a rastreabilidade
das observações realizadas.

A política de deduplicação dependerá da origem
e frequência da coleta.

## 14. Índices

Índices devem ser definidos conforme os padrões
de consulta e os requisitos de desempenho.

```sql
CREATE INDEX idx_prices_route_departure_collected
ON flight_prices (
    route_id,
    departure_date,
    collected_at DESC
);
```

Diretrizes:

- Avaliar índices em chaves estrangeiras.
- Analisar consultas frequentes.
- Evitar índices redundantes.
- Utilizar EXPLAIN ANALYZE em ambientes apropriados.
- Monitorar o impacto sobre operações de escrita.

## 15. Prisma ORM

O Prisma será o ORM de referência
para aplicações Node.js e TypeScript.

Exemplo de mapeamento:

```prisma
model Airport {
    id          String @id @default(dbgenerated("gen_random_uuid()")) @db.Uuid
    code        String @unique @db.VarChar(3)
    name        String @db.VarChar(150)
    city        String @db.VarChar(100)
    countryCode String @map("country_code") @db.Char(2)

    @@map("airports")
}
```

A nomenclatura do código utiliza camelCase,
enquanto o banco utiliza snake_case.

Constraints não representadas diretamente no schema
devem ser preservadas nas migrations SQL.

## 16. Migrations

Alterações estruturais devem ser versionadas.

```text
prisma/
├── schema.prisma
├── migrations/
└── seed.ts
```

Desenvolvimento:

```bash
npx prisma migrate dev --name create_airports
```

Implantação:

```bash
npx prisma migrate deploy
```

Diretrizes:

- Versionar migrations no Git.
- Revisar o SQL gerado.
- Não alterar migrations já aplicadas em ambientes compartilhados.
- Não executar migrate dev em produção.
- Planejar alterações destrutivas.
- Validar migrations em ambiente de teste.

## 17. Seeds

Seeds são utilizados para popular ambientes
com dados iniciais ou fictícios.

Devem ser:

- Reproduzíveis.
- Preferencialmente idempotentes.
- Livres de dados pessoais reais.
- Compatíveis com as constraints do banco.
- Separados conforme a finalidade do ambiente.

## 18. Transações

Operações que precisam manter consistência
devem ser executadas atomicamente.

Exemplo conceitual:

```sql
BEGIN;

UPDATE accounts
SET balance_in_cents = balance_in_cents - 5000
WHERE id = '00000000-0000-0000-0000-000000000001';

UPDATE accounts
SET balance_in_cents = balance_in_cents + 5000
WHERE id = '00000000-0000-0000-0000-000000000002';

COMMIT;
```

O exemplo demonstra atomicidade.

Uma transferência real exige validação de saldo,
existência das contas, concorrência, autorização,
idempotência e tratamento de falhas.

## 19. Datas e auditoria

Campos recomendados quando aplicáveis:

- created_at.
- updated_at.
- deleted_at.
- created_by.
- updated_by.

Instantes temporais devem ser tratados de forma
consistente, preferencialmente em UTC.

Datas de negócio sem horário devem utilizar DATE.

Soft delete deve ser adotado somente quando
existir necessidade de recuperação ou auditoria.

## 20. Ambientes

| Ambiente | Finalidade |
| --- | --- |
| Development | Desenvolvimento local |
| Test | Testes automatizados |
| Staging | Validação antes da produção |
| Production | Operação real |

Cada ambiente deve possuir configuração,
credenciais e banco de dados independentes.

## 21. Segurança e recuperação

- Utilizar credenciais com privilégios mínimos.
- Não versionar strings de conexão reais.
- Utilizar conexões seguras.
- Realizar backups conforme os requisitos.
- Testar procedimentos de restauração.
- Definir políticas de retenção.
- Proteger dados pessoais.
- Monitorar alterações e acessos relevantes.
- Considerar os requisitos da LGPD.

## 22. Checklist

- [ ] O modelo atende aos requisitos.
- [ ] O DER está documentado.
- [ ] Chaves primárias e estrangeiras estão definidas.
- [ ] Constraints protegem a integridade.
- [ ] Tipos de dados são apropriados.
- [ ] Valores monetários possuem representação exata.
- [ ] Índices foram avaliados.
- [ ] Migrations estão versionadas.
- [ ] Seeds utilizam dados adequados.
- [ ] Os ambientes estão isolados.
- [ ] Backups e recuperação foram considerados.

## 23. Referências

- https://www.postgresql.org/docs/
- https://www.prisma.io/docs/
- https://www.mongodb.com/docs/
- https://supabase.com/docs/
- Elmasri e Navathe — Fundamentals of Database Systems.

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026
