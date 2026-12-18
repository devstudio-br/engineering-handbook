
# Environments

## 1. Overview

Este documento estabelece os padrões de gerenciamento
dos ambientes dos projetos da Dev Studio.

A estratégia busca garantir isolamento, segurança,
reprodutibilidade e consistência durante todo
o ciclo de desenvolvimento de software.

## 2. Objectives

- Padronizar os ambientes de execução.
- Isolar configurações e dados.
- Proteger credenciais.
- Reduzir diferenças entre ambientes.
- Facilitar testes e homologação.
- Garantir deployments rastreáveis.
- Melhorar a disponibilidade dos produtos.
- Facilitar recuperação de falhas.

## 3. Environment Strategy

| Environment | Purpose |
|-------------|---------|
| Development | Desenvolvimento local. |
| Testing | Execução de testes automatizados. |
| Staging | Homologação de releases. |
| Production | Disponibilização do produto. |

Projetos podem adotar uma estrutura reduzida
conforme sua maturidade, orçamento e requisitos.

A separação entre testes e dados reais
deve ser preservada.

## 4. Environment Lifecycle

```mermaid
flowchart LR
    A[Development] --> B[Testing]
    B --> C[Staging]
    C --> D[Production]
    D --> E[Monitoring]
    E --> A
```

Alterações devem ser validadas
antes de serem promovidas.

## 5. Development Environment

Características:

- Execução local.
- Hot reload.
- Debugging.
- Dados fictícios.
- Logs detalhados.
- Configuração simplificada.
- Docker Compose, quando aplicável.

Objetivo:

Facilitar a implementação e validação inicial
das funcionalidades.

## 6. Testing Environment

Características:

- Dados controlados.
- Banco de dados isolado.
- Execução automatizada.
- Configuração reproduzível.
- Serviços temporários.
- Limpeza após execução.

Objetivo:

Validar o comportamento da aplicação
sem interferir nos demais ambientes.

## 7. Staging Environment

Características:

- Configuração semelhante à produção.
- Artefatos candidatos à publicação.
- Dados fictícios ou devidamente anonimizados.
- Health checks.
- Smoke tests.
- Validação funcional.
- Monitoramento.

Objetivo:

Validar a release antes
de disponibilizá-la aos usuários.

## 8. Production Environment

Características:

- Configuração segura.
- Dados reais.
- Acesso restrito.
- Monitoramento.
- Backup.
- Logs estruturados.
- TLS.
- Estratégia de recuperação.

Objetivo:

Disponibilizar o produto
com segurança e confiabilidade.

## 9. Environment Comparison

| Characteristic | Development | Testing | Staging | Production |
|----------------|-------------|---------|---------|------------|
| Debug | Enabled | Controlled | Disabled | Disabled |
| Hot Reload | Yes | No | No | No |
| Data | Fake | Fixtures | Fake or anonymized | Real |
| Database | Local | Isolated | Dedicated | Dedicated |
| Logging | Detailed | Detailed | Structured | Structured |
| Monitoring | Optional | Test reports | Recommended | Required |
| Backup | Optional | Disposable | According to risk | Required for persistent data |
| TLS | Optional locally | According to tests | Required for public access | Required for public access |

## 10. Configuration Management

Configurações devem ser separadas
do código da aplicação.

Examples:

- Database connection.
- API URLs.
- Service ports.
- Logging levels.
- Feature flags.
- External service credentials.
- Runtime settings.

A aplicação deve receber configurações
de maneira explícita e validada.

## 11. Environment Variables

Padrão de nomenclatura:

```text
UPPER_SNAKE_CASE
```

Examples:

```env
APP_ENV=development
NODE_ENV=development
PORT=3000
DATABASE_URL=
LOG_LEVEL=debug
FRONTEND_URL=http://localhost:5173
```

Evitar nomes ambíguos
ou dependentes de detalhes internos.

## 12. Runtime Environment

Para aplicações Node.js:

```text
NODE_ENV=development
NODE_ENV=test
NODE_ENV=production
```

Utilizar APP_ENV para identificar
o ambiente operacional da aplicação.

Examples:

```env
NODE_ENV=production
APP_ENV=staging
```

```env
NODE_ENV=production
APP_ENV=production
```

Isso evita incompatibilidades
com bibliotecas que utilizam NODE_ENV
para definir otimizações de produção.

## 13. Environment Files

Estrutura recomendada:

```text
.env.example
.env
.env.development
.env.test
.env.staging
.env.production
```

Arquivos que contêm informações sensíveis
não devem ser versionados.

O arquivo .env.example deve conter
somente exemplos seguros.

Arquivos específicos de ambiente não são
carregados automaticamente por todas as ferramentas.

O mecanismo de carregamento deve ser documentado.

## 14. Git Ignore

Example:

```gitignore
.env
.env.*
!.env.example

*.pem
*.key

secrets/
```

Arquivos adicionais sem informações sensíveis
podem ser versionados mediante revisão explícita.

O gitignore não remove informações
que já foram adicionadas ao histórico.

Credenciais expostas devem ser revogadas
ou substituídas imediatamente.

## 15. Environment Validation

A aplicação deve validar
suas configurações durante a inicialização.

Example with Zod:

```typescript
import { z } from 'zod';

const environmentSchema = z.object({
    APP_ENV: z.enum([
        'development',
        'test',
        'staging',
        'production',
    ]),

    NODE_ENV: z.enum([
        'development',
        'test',
        'production',
    ]),

    PORT: z.coerce.number().int().min(1).max(65535),

    DATABASE_URL: z.string().url(),

    LOG_LEVEL: z.enum([
        'debug',
        'info',
        'warn',
        'error',
    ]),
});

export const environment =
    environmentSchema.parse(process.env);
```

Configurações inválidas devem impedir
a inicialização inadequada da aplicação.

Regras específicas de segurança
devem ser verificadas adicionalmente.

## 16. Frontend Configuration

Variáveis utilizadas pelo frontend
devem ser consideradas públicas.

Example with Vite:

```env
VITE_API_URL=http://localhost:3000/api/v1
VITE_APP_NAME=FareRadar
```

Access:

```typescript
const apiUrl = import.meta.env.VITE_API_URL;
```

Nunca disponibilizar no frontend:

- Database passwords.
- Private API keys.
- JWT signing secrets.
- Private service credentials.

Variáveis VITE_* normalmente são incorporadas
durante o build da aplicação.

Para promover a mesma imagem entre ambientes,
utilizar configuração pública em runtime
ou um reverse proxy com URLs relativas.

## 17. Secrets Management

Secrets devem ser armazenados
fora do código-fonte.

| Environment | Recommended Strategy |
|-------------|----------------------|
| Development | Local ignored environment files. |
| Testing | Temporary credentials or CI secrets. |
| Staging | Environment secrets or secret manager. |
| Production | Managed secrets or protected environment secrets. |

Secrets devem possuir:

- Access control.
- Rotation strategy.
- Restricted permissions.
- Revocation procedures.
- Auditability, quando disponível.

## 18. Database Isolation

Cada ambiente deve possuir
um banco independente ou isolamento equivalente.

Examples:

```text
fare_radar_dev
fare_radar_test
fare_radar_staging
fare_radar_prod
```

A separação por nome não substitui
o isolamento de permissões e infraestrutura.

Credenciais de testes não devem
possuir acesso ao banco de produção.

## 19. Data Management

| Environment | Data Strategy |
|-------------|---------------|
| Development | Synthetic data and seeds. |
| Testing | Fixtures and controlled datasets. |
| Staging | Synthetic or anonymized datasets. |
| Production | Authorized real data. |

Dados pessoais devem ser tratados
conforme os requisitos de privacidade
e segurança aplicáveis.

Não copiar dados reais para ambientes
inferiores sem autorização e proteção adequadas.

## 20. Database Migrations

Migrations devem ser versionadas
junto ao código da aplicação.

```mermaid
flowchart TD
    A[Create Migration] --> B[Validate Locally]
    B --> C[Run Integration Tests]
    C --> D[Validate Staging]
    D --> E[Review Recovery Strategy]
    E --> F[Apply Production Migration]
    F --> G[Verify Database]
```

Alterações destrutivas devem possuir
procedimentos de recuperação.

Sempre que possível, utilizar migrations
compatíveis com a versão anterior da aplicação.

## 21. GitHub Environments

Configurar ambientes conforme
a necessidade de cada produto.

Examples:

```text
testing
staging
production
```

GitHub Environments podem fornecer:

- Environment-specific secrets.
- Environment variables.
- Deployment history.
- Deployment protection rules.
- Required reviewers, quando disponíveis.

Recursos dependem da configuração
e do plano utilizado.

## 22. Branch and Environment Mapping

| Branch or Event | Environment |
|-----------------|-------------|
| feature/* | Development and CI testing |
| fix/* | Development and CI testing |
| develop | Testing or integration environment |
| release/* | Staging |
| main with approved release | Production |
| hotfix/* | Testing and staging before release |

Branches não devem ser consideradas
ambientes de execução por si mesmas.

A publicação depende dos workflows
e da infraestrutura configurada.

## 23. Artifact Promotion

O mesmo artefato deve ser promovido
entre ambientes sempre que possível.

```mermaid
flowchart LR
    A[Build Image] --> B[Registry]
    B --> C[Testing]
    C --> D[Staging]
    D --> E[Production]
```

Identificar artefatos por versão,
commit SHA ou digest.

Evitar reconstruções que produzam
artefatos diferentes para a mesma release.

## 24. Feature Flags

Feature flags podem ser utilizadas
para controlar funcionalidades.

Examples:

- Experimental features.
- Gradual releases.
- Controlled testing.
- Temporary feature disabling.

Feature flags devem possuir:

- Responsável.
- Finalidade.
- Estado padrão.
- Critério de remoção.

Feature flags não substituem
controles de autenticação e autorização.

## 25. Logging Strategy

| Level | Purpose |
|-------|---------|
| debug | Informações detalhadas de desenvolvimento. |
| info | Eventos operacionais relevantes. |
| warn | Comportamentos inesperados recuperáveis. |
| error | Falhas que exigem investigação. |

Logs devem possuir informações suficientes
para investigação de problemas.

Não registrar dados sensíveis.

## 26. Monitoring and Observability

A estratégia de observabilidade
deve considerar:

- Logs.
- Metrics.
- Traces.
- Health checks.
- Alerts.
- Error tracking.

Indicadores recomendados:

- Request latency.
- Error rate.
- Request throughput.
- CPU usage.
- Memory usage.
- Database connectivity.
- Service availability.

Ferramentas possíveis:

- OpenTelemetry.
- Prometheus.
- Grafana.
- Sentry.

A adoção deve considerar
a complexidade e o orçamento do produto.

## 27. Health Checks

Endpoints recomendados:

```text
GET /health/live
GET /health/ready
```

Liveness verifica se a aplicação
está operacional.

Readiness verifica se a aplicação
está preparada para receber requisições.

Os endpoints não devem expor
informações internas sensíveis.

## 28. Backup and Recovery

Ambientes persistentes devem possuir
estratégias de backup.

A estratégia deve definir:

- Backup frequency.
- Retention period.
- Storage location.
- Encryption.
- Recovery procedures.
- Restore validation.

### Recovery Objectives

| Metric | Description |
|--------|-------------|
| RPO | Perda máxima de dados aceitável. |
| RTO | Tempo máximo de recuperação aceitável. |

Os valores devem ser definidos
conforme os requisitos do produto.

Backups devem ser testados
por procedimentos de restauração.

## 29. Production Security

Requisitos:

- HTTPS para serviços públicos.
- Restricted access.
- Least privilege.
- Protected credentials.
- Dependency updates.
- Vulnerability management.
- Secure database connections.
- Audit logs, quando aplicável.
- Backup and recovery.
- Network isolation.

Ambientes administrativos não devem
ser expostos publicamente sem proteção.

## 30. Environment Documentation

Cada projeto deve documentar:

- Required environment variables.
- Setup instructions.
- Service dependencies.
- Ports.
- Database configuration.
- Migration procedures.
- Test commands.
- Deployment procedures.
- Recovery procedures.

O README deve apresentar instruções
suficientes para execução local.

Documentações operacionais mais extensas
podem ser mantidas em docs/.

## 31. Environment Checklist

### Development

- [ ] Dependencies installed.
- [ ] Environment variables configured.
- [ ] Local services available.
- [ ] Database migrations applied.
- [ ] Application starts successfully.

### Testing

- [ ] Test database isolated.
- [ ] Fixtures configured.
- [ ] Required tests passed.
- [ ] Temporary resources removed.

### Staging

- [ ] Release artifact validated.
- [ ] Environment secrets configured.
- [ ] Database migrations validated.
- [ ] Smoke tests passed.
- [ ] Recovery strategy reviewed.

### Production

- [ ] Stable release approved.
- [ ] Secrets protected.
- [ ] Backup strategy configured.
- [ ] Monitoring configured.
- [ ] Health checks passed.
- [ ] Rollback strategy available.

## 32. Best Practices

- Manter configurações separadas do código.
- Validar variáveis durante a inicialização.
- Isolar dados e credenciais.
- Utilizar artefatos rastreáveis.
- Automatizar a preparação dos ambientes.
- Monitorar serviços críticos.
- Documentar procedimentos operacionais.
- Testar estratégias de recuperação.

## 33. Anti-patterns

Evitar:

- Compartilhar credenciais entre ambientes.
- Executar testes em produção.
- Versionar arquivos com secrets.
- Expor variáveis privadas no frontend.
- Utilizar dados reais em fixtures.
- Configurar ambientes manualmente sem documentação.
- Ignorar backups.
- Publicar aplicações sem monitoramento.
- Utilizar NODE_ENV=staging indiscriminadamente.

## 34. Related Documents

- [Docker](./docker.md)
- [Docker Compose](./docker-compose.md)
- [CI/CD](./ci-cd.md)
- [Environment Testing](../quality/environment-testing.md)
- [Integration Testing](../quality/integration-testing.md)
- [Database Design](../architecture/database-design.md)
- [Git Flow](../version-control/git-flow.md)

## 35. References

- [The Twelve-Factor App](https://12factor.net/)
- [GitHub Environments](https://docs.github.com/en/actions/deployment/targeting-different-environments)
- [Docker Documentation](https://docs.docker.com/)
- [OpenTelemetry](https://opentelemetry.io/)
- [Prometheus](https://prometheus.io/)
- [Grafana](https://grafana.com/)
- [OWASP Secrets Management](https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html)

---

Dev Studio | Engineering Handbook