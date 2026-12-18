
# Docker Compose

## 1. Overview

Este documento estabelece os padrões de gerenciamento
de aplicações com múltiplos containers na Dev Studio.

Docker Compose permite definir, configurar e executar
serviços, redes e volumes de maneira centralizada.

## 2. Objectives

- Padronizar ambientes locais.
- Simplificar a inicialização das aplicações.
- Facilitar a comunicação entre serviços.
- Garantir configurações reproduzíveis.
- Automatizar ambientes de testes.
- Gerenciar dependências e persistência.
- Reduzir configurações manuais.

## 3. Compose Concepts

| Concept | Description |
|---------|-------------|
| Services | Serviços que compõem a aplicação. |
| Networks | Redes de comunicação entre containers. |
| Volumes | Armazenamento persistente. |
| Profiles | Ativação seletiva de serviços. |
| Healthcheck | Verificação de saúde dos serviços. |
| Dependencies | Relacionamentos entre serviços. |
| Secrets | Disponibilização controlada de informações sensíveis. |

## 4. File Naming Convention

Utilizar preferencialmente:

```text
compose.yaml
compose.override.yaml
compose.test.yaml
compose.staging.yaml
compose.production.yaml
```

O arquivo compose.yaml representa
a configuração principal.

Arquivos adicionais devem complementar
ou substituir configurações específicas.

A utilização de arquivos Compose em produção
depende da estratégia de infraestrutura adotada.

## 5. Project Organization

```text
project/
├── frontend/
│   ├── Dockerfile
│   └── nginx.conf
├── backend/
│   └── Dockerfile
├── infrastructure/
│   ├── database/
│   └── scripts/
├── compose.yaml
├── compose.override.yaml
├── compose.test.yaml
├── .env.example
└── README.md
```

## 6. Service Naming

Serviços devem possuir nomes objetivos
e relacionados às suas responsabilidades.

Examples:

```text
frontend
backend
database
cache
worker
migration
```

Evitar nomes genéricos como:

```text
service1
container2
app3
```

## 7. Application Architecture

```mermaid
flowchart TD
    A[Browser] --> B[Frontend]
    B --> C[Backend]
    C --> D[(PostgreSQL)]
    D --> E[Persistent Volume]
    C --> F[(Redis)]
```

Redis representa uma dependência opcional,
utilizada quando houver necessidade de cache.

## 8. Compose Configuration

Exemplo de referência para uma aplicação
React, Node.js e PostgreSQL.

```yaml
name: fare-radar

services:
  frontend:
    build:
      context: ./frontend

    ports:
      - "127.0.0.1:8080:80"

    depends_on:
      backend:
        condition: service_healthy

    networks:
      - application

  backend:
    build:
      context: ./backend

    environment:
      NODE_ENV: production
      PORT: 3000
      DATABASE_URL: ${DATABASE_URL:?required}

    ports:
      - "127.0.0.1:3000:3000"

    depends_on:
      database:
        condition: service_healthy

    healthcheck:
      test:
        - CMD
        - node
        - -e
        - "fetch('http://localhost:3000/health/ready').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
      interval: 30s
      timeout: 5s
      retries: 3
      start_period: 15s

    networks:
      - application
      - persistence

  database:
    image: postgres:16-alpine

    environment:
      POSTGRES_DB: ${POSTGRES_DB:?required}
      POSTGRES_USER: ${POSTGRES_USER:?required}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?required}

    volumes:
      - database-data:/var/lib/postgresql/data

    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U "$$POSTGRES_USER" -d "$$POSTGRES_DB"
      interval: 10s
      timeout: 5s
      retries: 5

    networks:
      - persistence

networks:
  application:
  persistence:
    internal: true

volumes:
  database-data:
```

O exemplo pressupõe Dockerfiles funcionais,
endpoints de saúde implementados e um banco
com schema compatível com a aplicação.

Migrations devem ser executadas antes
da verificação de readiness quando necessárias.

A comunicação entre navegador e backend
deve utilizar uma URL acessível pelo navegador
ou um reverse proxy configurado no frontend.

## 9. Environment Variables

Exemplo de .env.example:

```env
POSTGRES_DB=fare_radar
POSTGRES_USER=app
POSTGRES_PASSWORD=change_me

DATABASE_URL=postgresql://app:change_me@database:5432/fare_radar
```

As credenciais são fictícias
e destinadas exclusivamente a exemplos locais.

Valores utilizados na conexão devem corresponder
às credenciais configuradas no banco.

Caracteres especiais em connection strings
devem receber o encoding apropriado.

O arquivo .env real não deve ser versionado.

## 10. Networks

Redes devem separar responsabilidades
e limitar a comunicação desnecessária.

| Network | Responsibility |
|---------|----------------|
| application | Comunicação entre frontend e backend. |
| persistence | Comunicação entre backend e banco. |
| monitoring | Serviços de observabilidade, quando aplicável. |

```mermaid
flowchart LR
    A[Frontend] --> B[Application Network]
    B --> C[Backend]
    C --> D[Persistence Network]
    D --> E[(Database)]
```

Containers podem utilizar o nome
do serviço como hostname.

Example:

```text
database:5432
backend:3000
```

O hostname de um serviço Compose
não é automaticamente acessível
pelo navegador do usuário.

## 11. Port Management

Exemplo:

```yaml
ports:
  - "127.0.0.1:8080:80"
```

Formato:

```text
HOST_IP:HOST_PORT:CONTAINER_PORT
```

Portas devem ser publicadas
somente quando necessárias.

Bancos de dados não devem possuir
portas públicas sem justificativa.

## 12. Persistent Volumes

Utilizar volumes nomeados
para dados persistentes.

```yaml
services:
  database:
    image: postgres:16-alpine

    volumes:
      - database-data:/var/lib/postgresql/data

volumes:
  database-data:
```

Volumes devem possuir estratégia
de backup e recuperação.

A exclusão de containers não deve
implicar perda de dados persistentes.

## 13. Bind Mounts

Bind mounts podem ser utilizados
durante o desenvolvimento.

Example:

```yaml
services:
  backend:
    volumes:
      - ./backend/src:/app/src
```

Evitar dependência de arquivos locais
em imagens destinadas à produção.

## 14. Service Dependencies

```yaml
depends_on:
  database:
    condition: service_healthy
```

A inicialização deve respeitar
as dependências necessárias.

A aplicação também deve tratar
falhas de conexão durante sua execução.

depends_on não garante disponibilidade
permanente dos serviços.

## 15. Health Checks

Serviços críticos devem possuir
verificações de saúde.

Health checks devem considerar:

- Startup time.
- Request timeout.
- Retry strategy.
- Service availability.
- Required dependencies.

O estado running não significa
necessariamente que o serviço está saudável.

## 16. Database Migrations

Migrations devem ser executadas
por processos controlados.

Estratégias possíveis:

- Migration service.
- Dedicated pipeline job.
- Controlled deployment command.

```mermaid
flowchart TD
    A[Start Database] --> B[Database Health Check]
    B --> C[Execute Migrations]
    C --> D[Start Backend]
    D --> E[Backend Readiness]
    E --> F[Start Frontend]
```

Evitar a execução concorrente
de migrations por múltiplas réplicas.

## 17. Compose Profiles

Profiles permitem ativar serviços opcionais.

Example:

```yaml
services:
  adminer:
    image: adminer:4

    profiles:
      - tools

    ports:
      - "127.0.0.1:8081:8080"

    networks:
      - persistence
```

Execution:

```bash
docker compose --profile tools up -d
```

Ferramentas administrativas devem ser restritas
a ambientes autorizados.

## 18. Testing Environment

Testes devem utilizar configurações
e recursos independentes.

Example:

```yaml
services:
  database:
    environment:
      POSTGRES_DB: fare_radar_test
      POSTGRES_USER: test
      POSTGRES_PASSWORD: test

    volumes:
      - test-database-data:/var/lib/postgresql/data

  backend:
    environment:
      NODE_ENV: test
      DATABASE_URL: postgresql://test:test@database:5432/fare_radar_test

volumes:
  test-database-data:
```

O exemplo representa um arquivo
compose.test.yaml complementar.

Utilizar um nome de projeto Compose
exclusivo para os testes.

Não compartilhar volumes de produção.

## 19. Resource Management

Quando necessário, definir limites
de CPU e memória.

Example:

```yaml
services:
  backend:
    cpus: 1.0
    mem_limit: 512m
```

Os limites devem ser determinados
com base em medições e requisitos.

## 20. Restart Policies

| Policy | Description |
|--------|-------------|
| no | Não reinicia automaticamente. |
| on-failure | Reinicia após falha de execução. |
| always | Reinicia conforme a política do Docker. |
| unless-stopped | Reinicia, exceto quando interrompido explicitamente. |

A política deve ser adequada
ao ambiente e ao tipo de serviço.

Serviços temporários, como migrations,
não devem reiniciar indefinidamente.

## 21. Logging

Logs devem ser acessíveis
por ferramentas padronizadas.

```bash
docker compose logs
docker compose logs -f backend
docker compose logs --tail=100
```

Em ambientes persistentes,
configurar retenção e rotação de logs.

## 22. Compose Commands

### Validate Configuration

```bash
docker compose config --quiet
```

### Build Services

```bash
docker compose build
```

### Start Services

```bash
docker compose up -d --build --wait
```

### List Services

```bash
docker compose ps
```

### Execute Command

```bash
docker compose exec backend sh
```

### Restart Service

```bash
docker compose restart backend
```

### Stop Services

```bash
docker compose stop
```

### Remove Containers

```bash
docker compose down
```

### Remove Test Volumes

```bash
docker compose -p fare-radar-test -f compose.yaml -f compose.test.yaml down -v
```

A remoção de volumes é destrutiva.

Executar somente após confirmar
que o ambiente é descartável.

## 23. Multiple Compose Files

Example:

```bash
docker compose -f compose.yaml -f compose.test.yaml -p fare-radar-test up -d --build
```

Arquivos adicionais devem ser revisados
para evitar compartilhamento acidental
de portas, volumes e credenciais.

## 24. CI Integration

```mermaid
flowchart TD
    A[Checkout] --> B[Validate Compose]
    B --> C[Build Images]
    C --> D[Start Database]
    D --> E[Run Migrations]
    E --> F[Start Application]
    F --> G[Execute Tests]
    G --> H[Collect Logs]
    H --> I[Cleanup]
```

O encerramento do ambiente deve ocorrer
mesmo quando os testes falharem.

## 25. Quality Requirements

- Configuração Compose válida.
- Serviços iniciados corretamente.
- Health checks aprovados.
- Redes corretamente configuradas.
- Dados persistentes quando necessário.
- Ambientes de testes isolados.
- Credenciais protegidas.
- Procedimentos documentados.

## 26. Anti-patterns

Evitar:

- Expor bancos de dados publicamente.
- Compartilhar volumes entre testes e produção.
- Utilizar credenciais reais em exemplos.
- Depender exclusivamente da ordem de inicialização.
- Utilizar container_name sem necessidade.
- Remover volumes sem verificar seu conteúdo.
- Concentrar serviços independentes em um container.
- Ignorar falhas de health checks.

## 27. Related Documents

- [Docker](./docker.md)
- [CI/CD](./ci-cd.md)
- [Environments](./environments.md)
- [Environment Testing](../quality/environment-testing.md)
- [Integration Testing](../quality/integration-testing.md)
- [Database Design](../architecture/database-design.md)

## 28. References

- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Compose Specification](https://compose-spec.io/)
- [Docker Networking](https://docs.docker.com/engine/network/)
- [Docker Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Compose Startup Order](https://docs.docker.com/compose/how-tos/startup-order/)

---

Dev Studio | Engineering Handbook