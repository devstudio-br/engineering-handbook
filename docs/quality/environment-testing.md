
# Environment Testing

## 1. Overview

Este documento estabelece os padrões de validação
dos ambientes de execução dos projetos da Dev Studio.

Environment Testing verifica se a infraestrutura,
configurações, dependências e serviços necessários
permitem a execução adequada da aplicação.

## 2. Objectives

- Garantir ambientes reproduzíveis.
- Validar configurações.
- Identificar falhas de infraestrutura.
- Verificar a disponibilidade dos serviços.
- Validar containers.
- Reduzir diferenças entre ambientes.
- Aumentar a confiabilidade dos deployments.

## 3. Environment Strategy

| Environment | Purpose |
|-------------|---------|
| Development | Desenvolvimento local. |
| Testing | Execução de testes automatizados. |
| Staging | Homologação e validação de releases. |
| Production | Disponibilização do produto. |

Os ambientes devem possuir configurações isoladas.

Projetos menores podem adaptar essa estratégia
conforme suas necessidades e recursos disponíveis.

## 4. Environment Architecture

```mermaid
flowchart TD
    A[Environment Configuration] --> B[Docker Compose]
    B --> C[Frontend Container]
    B --> D[Backend Container]
    B --> E[Database Container]
    C --> D
    D --> E
    F[Environment Tests] --> C
    F --> D
    F --> E
```

## 5. Environment Variables

Variáveis de ambiente devem ser utilizadas
para configurações dependentes do ambiente.

Exemplo de arquivo .env.example:

```env
NODE_ENV=development
PORT=3000
DATABASE_URL=postgresql://app:change_me@database:5432/app
FRONTEND_URL=http://localhost:5173
```

Arquivos recomendados:

```text
.env.example
.env.development
.env.test
.env.staging
.env.production
```

Somente arquivos sem informações sensíveis
devem ser versionados.

O arquivo .env.example deve documentar
as variáveis necessárias utilizando valores fictícios.

## 6. Environment Validation

A aplicação deve validar configurações obrigatórias
durante sua inicialização.

### Example with Zod

```typescript
import { z } from 'zod';

const environmentSchema = z.object({
    NODE_ENV: z.enum([
        'development',
        'test',
        'staging',
        'production',
    ]),

    PORT: z.coerce.number().int().min(1).max(65535),

    DATABASE_URL: z.string().url(),
});

export const environment = environmentSchema.parse(
    process.env
);
```

Configurações inválidas devem impedir
a inicialização incorreta da aplicação.

A validação deve considerar também
as restrições específicas de cada ambiente.

## 7. Docker Validation

Containers devem ser validados considerando:

- Image build.
- Container startup.
- Environment variables.
- Network connectivity.
- Port configuration.
- Health checks.
- Persistent volumes.
- Resource consumption.
- Graceful shutdown.

## 8. Docker Compose Validation

### Validate Configuration

```bash
docker compose config --quiet
```

### Build Images

```bash
docker compose build
```

### Start Services

```bash
docker compose up -d --wait
```

### Inspect Services

```bash
docker compose ps
```

### Inspect Logs

```bash
docker compose logs --tail=100
```

### Stop Services

```bash
docker compose down
```

Os serviços devem possuir health checks
quando a disponibilidade precisar ser verificada.

## 9. Health Checks

Health checks verificam o estado operacional
dos serviços da aplicação.

Tipos recomendados:

| Type | Purpose |
|------|---------|
| Liveness | Verifica se o processo está funcionando. |
| Readiness | Verifica se o serviço pode receber requisições. |
| Startup | Verifica se a inicialização foi concluída. |

### Recommended Endpoints

```text
GET /health/live
GET /health/ready
```

O endpoint de liveness não deve falhar apenas
porque uma dependência externa está indisponível.

O endpoint de readiness deve considerar
as dependências necessárias para atender requisições.

## 10. Health Check Responses

### Healthy Service

HTTP 200:

```json
{
    "status": "healthy"
}
```

### Unavailable Service

HTTP 503:

```json
{
    "status": "unavailable"
}
```

Respostas públicas não devem expor:

- Credentials.
- Connection strings.
- Stack traces.
- Internal network addresses.
- Sensitive infrastructure details.

## 11. Docker Health Check

Exemplo para uma aplicação Node.js 18 ou superior:

```dockerfile
HEALTHCHECK --interval=30s \
    --timeout=5s \
    --start-period=15s \
    --retries=3 \
    CMD node -e "fetch('http://localhost:3000/health/ready').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
```

O comando deve ser adaptado
ao runtime e à porta da aplicação.

## 12. Database Health Check

Exemplo com PostgreSQL e Docker Compose:

```yaml
services:
  database:
    image: postgres:16-alpine

    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?required}

    healthcheck:
      test:
        - CMD-SHELL
        - pg_isready -U app -d app
      interval: 10s
      timeout: 5s
      retries: 5
```

O comando pg_isready verifica
a disponibilidade do servidor PostgreSQL.

Ele não substitui testes de autenticação,
consultas, migrations e permissões.

## 13. Service Dependencies

```yaml
services:
  backend:
    build: ./backend

    depends_on:
      database:
        condition: service_healthy
```

A aplicação também deve tratar
falhas temporárias de conexão em execução.

A ordem de inicialização não garante
disponibilidade permanente das dependências.

## 14. Smoke Testing

Smoke tests verificam rapidamente
se as funcionalidades essenciais estão disponíveis.

Exemplos:

- Frontend responds.
- Backend responds.
- Database accepts queries.
- API health endpoint returns success.
- Critical endpoint returns valid response.

### Example

```bash
curl --fail --silent --show-error \
    http://localhost:3000/health/ready
```

No Windows PowerShell, pode ser utilizado:

```powershell
Invoke-RestMethod http://localhost:3000/health/ready
```

## 15. Environment Test Automation

```typescript
import { describe, it, expect } from 'vitest';

const baseURL = process.env.TEST_API_URL
    ?? 'http://localhost:3000';

describe('Environment health', () => {
    it('should expose a healthy API', async () => {
        const response = await fetch(
            `${baseURL}/health/ready`,
            { signal: AbortSignal.timeout(5000) }
        );

        expect(response.status).toBe(200);
    });
});
```

Este exemplo pressupõe um runtime Node.js compatível
e um ambiente previamente inicializado.

## 16. Database Migration Testing

Validar:

- Inicialização de um banco vazio.
- Aplicação das migrations.
- Atualização a partir da versão anterior.
- Integridade dos dados existentes.
- Restrições e índices.
- Estratégia de recuperação em caso de falha.

Migrations destrutivas devem possuir
uma estratégia de backup e recuperação.

## 17. Persistence Testing

Volumes devem preservar dados
quando essa persistência fizer parte dos requisitos.

Validar:

- Container restart.
- Container recreation.
- Data recovery.
- Volume configuration.
- Backup and restore.

Testes de remoção de volumes devem ser executados
exclusivamente em ambientes descartáveis.

## 18. Network Validation

Verificar:

- Comunicação entre containers.
- DNS interno.
- Port mappings.
- API connectivity.
- Database connectivity.
- CORS configuration.
- TLS configuration, quando aplicável.

Somente portas necessárias devem ser expostas.

## 19. Security Validation

Validar:

- Ausência de credenciais no repositório.
- Isolamento entre ambientes.
- Permissões dos containers.
- Configuração de secrets.
- Exposição de portas.
- Dependências vulneráveis.
- Configuração segura de produção.

Ferramentas como Trivy e Dependabot
podem complementar essas verificações.

## 20. Environment Test Pipeline

```mermaid
flowchart TD
    A[Checkout Repository] --> B[Validate Configuration]
    B --> C[Build Images]
    C --> D[Start Containers]
    D --> E[Health Checks]
    E --> F[Apply Migrations]
    F --> G[Smoke Tests]
    G --> H[Integration and E2E Tests]
    H --> I[Collect Evidence]
    I --> J[Cleanup Environment]
```

A etapa de migrations deve ocorrer antes
da verificação de readiness quando a aplicação
depender do schema atualizado.

O pipeline deve garantir a limpeza do ambiente
mesmo quando uma etapa falhar.

## 21. FareRadar Environment Scenarios

| ID | Scenario |
|----|----------|
| ENV-001 | Build frontend image |
| ENV-002 | Build backend image |
| ENV-003 | Start Docker Compose services |
| ENV-004 | Validate environment variables |
| ENV-005 | Validate database connectivity |
| ENV-006 | Apply database migrations |
| ENV-007 | Validate API health |
| ENV-008 | Validate frontend availability |
| ENV-009 | Validate container communication |
| ENV-010 | Validate data persistence |
| ENV-011 | Validate graceful shutdown |

## 22. Quality Requirements

- Todos os serviços obrigatórios devem iniciar.
- Health checks obrigatórios devem ser aprovados.
- Configurações inválidas devem ser identificadas.
- Migrations devem executar corretamente.
- Ambientes devem ser reproduzíveis.
- Credenciais não devem ser versionadas.
- Containers devem ser encerrados corretamente.

## 23. Anti-patterns

Evitar:

- Utilizar credenciais de produção em testes.
- Versionar arquivos com secrets.
- Depender de configurações manuais não documentadas.
- Ignorar health checks.
- Utilizar somente a tag latest.
- Expor portas desnecessárias.
- Executar testes destrutivos em ambientes compartilhados.
- Considerar um container iniciado como necessariamente saudável.

## 24. Related Documents

- [Integration Testing](./integration-testing.md)
- [End-to-End Testing](./e2e-testing.md)
- [Docker](../devops/docker.md)
- [Docker Compose](../devops/docker-compose.md)
- [CI/CD](../devops/ci-cd.md)
- [Environments](../devops/environments.md)

## 25. References

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- [The Twelve-Factor App](https://12factor.net/)
- [Zod](https://zod.dev/)
- [Trivy](https://trivy.dev/)

---

Dev Studio | Engineering Handbook