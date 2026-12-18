
# Docker

## 1. Overview

Este documento estabelece os padrões de containerização
adotados pelos projetos da Dev Studio.

Docker permite empacotar aplicações e suas dependências
em ambientes isolados, portáveis e reproduzíveis.

A estratégia busca garantir consistência entre os ambientes
de desenvolvimento, testes, homologação e produção.

## 2. Objectives

- Garantir ambientes reproduzíveis.
- Reduzir problemas de configuração.
- Padronizar a execução das aplicações.
- Facilitar a integração contínua.
- Simplificar deployments.
- Reduzir o tamanho das imagens.
- Melhorar a segurança da infraestrutura.
- Facilitar a manutenção dos produtos.

## 3. Docker Concepts

| Concept | Description |
|---------|-------------|
| Image | Artefato utilizado para criar containers. |
| Container | Instância de execução de uma imagem. |
| Dockerfile | Instruções para construção de uma imagem. |
| Registry | Serviço de armazenamento de imagens. |
| Volume | Mecanismo de persistência de dados. |
| Network | Comunicação entre containers. |
| Layer | Camada que compõe uma imagem. |
| Build Context | Arquivos disponibilizados durante o build. |

## 4. Container Architecture

```mermaid
flowchart TD
    A[Source Code] --> B[Dockerfile]
    B --> C[Docker Build]
    C --> D[Docker Image]
    D --> E[Container Registry]
    D --> F[Docker Container]
    E --> G[Deployment Environment]
    G --> H[Running Container]
```

## 5. Containerization Strategy

Cada serviço independente deve possuir
sua própria imagem Docker.

Exemplos:

- Frontend.
- Backend.
- Database.
- Cache.
- Background workers.

Evitar concentrar serviços independentes
em um único container.

Containers devem possuir responsabilidades
claras e bem definidas.

## 6. Project Organization

```text
project/
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   └── .dockerignore
├── backend/
│   ├── src/
│   ├── Dockerfile
│   └── .dockerignore
├── infrastructure/
├── compose.yaml
├── .env.example
└── README.md
```

A estrutura pode ser adaptada
à arquitetura de cada produto.

## 7. Dockerfile Instructions

| Instruction | Responsibility |
|-------------|----------------|
| FROM | Define a imagem base. |
| WORKDIR | Define o diretório de trabalho. |
| COPY | Copia arquivos para a imagem. |
| RUN | Executa comandos durante o build. |
| ENV | Define variáveis de ambiente. |
| EXPOSE | Documenta a porta utilizada. |
| USER | Define o usuário de execução. |
| HEALTHCHECK | Verifica a saúde do container. |
| ENTRYPOINT | Define o executável principal. |
| CMD | Define o comando ou argumentos padrão. |

EXPOSE não publica automaticamente
uma porta no host.

## 8. Base Image Strategy

Priorizar imagens:

- Oficiais ou de fornecedores confiáveis.
- Com versões explícitas.
- Mantidas e atualizadas.
- Compatíveis com a aplicação.
- Com tamanho adequado.
- Com suporte de segurança ativo.

Examples:

```text
node:22-bookworm-slim
python:3.13-slim
postgres:16-alpine
nginx:stable-alpine
```

As versões são exemplos de referência
e devem ser revisadas em cada projeto.

Para builds que exigem maior reprodutibilidade,
utilizar versões específicas ou digests.

## 9. Multi-stage Builds

Multi-stage builds permitem separar
a construção da aplicação de sua execução.

```mermaid
flowchart LR
    A[Source Code] --> B[Build Stage]
    B --> C[Compiled Application]
    C --> D[Runtime Stage]
    D --> E[Final Image]
```

Benefícios:

- Redução do tamanho da imagem.
- Separação de dependências de desenvolvimento.
- Redução da superfície de ataque.
- Melhor organização do build.
- Menor quantidade de arquivos desnecessários.

## 10. Backend Dockerfile

Exemplo para Node.js e TypeScript.

```dockerfile
FROM node:22-bookworm-slim AS build

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM node:22-bookworm-slim AS runtime

ENV NODE_ENV=production

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci --omit=dev

COPY --from=build /app/dist ./dist

USER node

EXPOSE 3000

CMD ["node", "dist/server.js"]
```

O exemplo pressupõe:

- package-lock.json versionado.
- Script de build configurado.
- Código compilado no diretório dist.
- Dependências de runtime corretamente declaradas.
- Aplicação escutando em 0.0.0.0.

Projetos que utilizam Prisma ou outros geradores
podem exigir artefatos adicionais no runtime.

## 11. Frontend Dockerfile

Exemplo para React e Vite.

```dockerfile
FROM node:22-bookworm-slim AS build

WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM nginx:stable-alpine AS runtime

COPY nginx.conf /etc/nginx/conf.d/default.conf

COPY --from=build /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### Nginx Configuration

```nginx
server {
    listen 80;

    root /usr/share/nginx/html;

    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

A configuração permite o funcionamento
de rotas client-side em aplicações SPA.

Em produção, avaliar uma imagem Nginx
configurada para execução sem privilégios.

## 12. Python Dockerfile

Exemplo para aplicações FastAPI.

```dockerfile
FROM python:3.13-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

RUN useradd --create-home appuser

COPY --chown=appuser:appuser . .

USER appuser

EXPOSE 8000

CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

As dependências devem possuir versões controladas.

O módulo de inicialização deve ser adaptado
à estrutura do projeto.

## 13. Docker Ignore

Cada contexto de build deve possuir
um arquivo .dockerignore.

Example:

```text
node_modules
dist
coverage
.git
.github
.env
.env.*
!.env.example
*.log
playwright-report
test-results
__pycache__
.venv
.pytest_cache
```

Não incluir arquivos desnecessários
ou informações sensíveis nas imagens.

## 14. Build Cache

Organizar as instruções do Dockerfile
para aproveitar o cache de build.

Recommended:

```dockerfile
COPY package.json package-lock.json ./

RUN npm ci

COPY . .
```

Evitar copiar todo o código antes
da instalação de dependências quando
isso invalidar o cache desnecessariamente.

## 15. Image Naming Convention

Padrão recomendado:

```text
ghcr.io/devstudio-br/<project>-<service>:<version>
```

Examples:

```text
ghcr.io/devstudio-br/fare-radar-backend:1.0.0
ghcr.io/devstudio-br/fare-radar-frontend:1.0.0
ghcr.io/devstudio-br/tasker-backend:1.0.0
ghcr.io/devstudio-br/maply-backend:1.0.0
```

Os nomes devem utilizar letras minúsculas
e identificar claramente o produto e o serviço.

## 16. Image Versioning

As imagens devem possuir tags rastreáveis.

Examples:

```text
1.0.0
1.1.0
1.1.1
1.2.0-rc.1
sha-abc123
```

A tag latest pode ser disponibilizada
como conveniência, mas não deve ser
a única referência de uma release.

Imagens publicadas devem manter
rastreabilidade com os commits de origem.

## 17. Container Security

Requisitos:

- Evitar execução como root.
- Utilizar imagens confiáveis.
- Manter dependências atualizadas.
- Não armazenar secrets nas imagens.
- Evitar containers privilegiados.
- Expor somente portas necessárias.
- Aplicar o princípio do menor privilégio.
- Analisar vulnerabilidades.
- Evitar montagem do Docker socket.

Credenciais necessárias durante o build
devem utilizar mecanismos apropriados,
como BuildKit secrets.

## 18. Health Checks

Containers devem possuir verificações
de saúde quando aplicável.

Example:

```dockerfile
HEALTHCHECK --interval=30s \
    --timeout=5s \
    --start-period=15s \
    --retries=3 \
    CMD node -e "fetch('http://localhost:3000/health/ready').then(r => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"
```

Health checks devem verificar
a disponibilidade real do serviço.

O comportamento deve respeitar
a estratégia de liveness e readiness.

## 19. Persistent Data

Containers devem ser considerados descartáveis.

Dados que precisam ser preservados
devem utilizar armazenamento persistente.

Examples:

- Database volumes.
- Object storage.
- Managed database services.

Não armazenar dados críticos exclusivamente
na camada gravável do container.

## 20. Logging

Aplicações devem direcionar logs
para stdout e stderr.

Os logs devem possuir:

- Timestamp.
- Severity level.
- Service identifier.
- Context information.
- Correlation identifier, quando aplicável.

Não registrar senhas, tokens,
credenciais ou dados pessoais desnecessários.

## 21. Graceful Shutdown

Aplicações devem tratar sinais
de encerramento, como SIGTERM.

Durante o encerramento:

- Interromper novas requisições.
- Finalizar operações em andamento.
- Encerrar conexões.
- Liberar recursos.
- Finalizar dentro do tempo configurado.

Utilizar a forma executável de CMD
ou ENTRYPOINT para facilitar
o recebimento adequado de sinais.

## 22. Docker Commands

### Build Image

```bash
docker build -t fare-radar-backend:0.1.0 ./backend
```

### Run Container

```bash
docker run --rm -p 3000:3000 --env-file .env fare-radar-backend:0.1.0
```

### List Images

```bash
docker images
```

### List Containers

```bash
docker ps -a
```

### Inspect Logs

```bash
docker logs <container-name>
```

### Inspect Container

```bash
docker inspect <container-name>
```

### Execute Command

```bash
docker exec -it <container-name> sh
```

### Stop Container

```bash
docker stop <container-name>
```

## 23. Container Registry

A Dev Studio utiliza preferencialmente
GitHub Container Registry.

Registry:

```text
ghcr.io
```

A publicação deve ser automatizada
por pipelines autorizados.

Permissões de leitura e escrita
devem seguir o princípio do menor privilégio.

## 24. Vulnerability Scanning

Ferramentas como Trivy podem identificar
vulnerabilidades nas imagens.

Example:

```bash
trivy image --severity CRITICAL --exit-code 1 fare-radar-backend:0.1.0
```

Vulnerabilidades devem ser avaliadas
considerando severidade, exposição,
disponibilidade de correções e risco.

Exceções devem ser documentadas.

## 25. Quality Requirements

- Imagens devem ser construídas com sucesso.
- Containers devem iniciar corretamente.
- Health checks obrigatórios devem ser aprovados.
- Secrets não devem estar presentes nas imagens.
- Dependências devem possuir versões controladas.
- Imagens devem possuir tags rastreáveis.
- Vulnerabilidades críticas devem ser tratadas.
- A execução deve ser documentada.

## 26. Anti-patterns

Evitar:

- Utilizar exclusivamente a tag latest.
- Executar serviços desnecessariamente como root.
- Armazenar credenciais no Dockerfile.
- Copiar node_modules do host.
- Instalar dependências sem lockfile.
- Utilizar imagens excessivamente grandes.
- Armazenar dados críticos dentro do container.
- Ignorar health checks.
- Executar containers privilegiados sem justificativa.

## 27. Related Documents

- [Docker Compose](./docker-compose.md)
- [CI/CD](./ci-cd.md)
- [Environments](./environments.md)
- [Environment Testing](../quality/environment-testing.md)
- [Semantic Versioning](../version-control/semantic-versioning.md)
- [Backend Architecture](../architecture/backend-architecture.md)

## 28. References

- [Docker Documentation](https://docs.docker.com/)
- [Dockerfile Reference](https://docs.docker.com/reference/dockerfile/)
- [Multi-stage Builds](https://docs.docker.com/build/building/multi-stage/)
- [Docker Build Best Practices](https://docs.docker.com/build/building/best-practices/)
- [GitHub Container Registry](https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-container-registry)
- [Trivy](https://trivy.dev/)

---

Dev Studio | Engineering Handbook