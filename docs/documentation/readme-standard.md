
# README Standard

### `{Software Documentation — Dev Studio}`

## 1. Overview

Este documento estabelece os padrões de criação,
organização e apresentação dos arquivos README
dos repositórios da Dev Studio.

O README representa o principal ponto de entrada
para desenvolvedores, colaboradores, usuários
e demais interessados no projeto.

## 2. Objectives

- Padronizar a apresentação dos repositórios.
- Fortalecer a identidade visual da organização.
- Facilitar a compreensão dos produtos.
- Documentar tecnologias e arquitetura.
- Facilitar a instalação e execução.
- Demonstrar práticas de engenharia de software.
- Garantir consistência entre os projetos.

## 3. Documentation Principles

A documentação deve ser:

- Clear.
- Concise.
- Accurate.
- Accessible.
- Consistent.
- Maintainable.
- Traceable.
- Reproducible.

O README deve refletir o estado real do projeto.

## 4. Visual Identity

Cada produto pode possuir sua própria:

- Logo.
- Color palette.
- Typography.
- Application icon.
- Screenshots.
- Promotional assets.

A identidade individual deve coexistir
com a identidade institucional da Dev Studio.

## 5. Branding Assets

Recommended structure:

```text
assets/
├── branding/
│   ├── logo.svg
│   ├── logo-light.svg
│   ├── logo-dark.svg
│   ├── icon.svg
│   └── banner.png
├── screenshots/
├── diagrams/
└── demos/
```

Utilizar SVG para elementos vetoriais
sempre que possível.

Imagens devem possuir textos alternativos
e dimensões adequadas.

## 6. README Header

Recommended structure:

```html
<div align="center">

  <img
    src="./assets/branding/logo.svg"
    alt="Product logo"
    width="120"
  />

  <h1>Product Name</h1>

  <p>Product description</p>

  <p>Developed by Dev Studio</p>

</div>
```

O cabeçalho deve identificar claramente o produto.

## 7. Badges

Badges podem representar:

- Technology stack.
- Build status.
- Test status.
- Code coverage.
- Current release.
- License.
- Project status.

Example:

```markdown
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

![React](https://img.shields.io/badge/React-20232A?logo=react)

![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
```

Badges de qualidade devem utilizar resultados reais.

Não apresentar cobertura, testes ou builds
como aprovados sem evidências correspondentes.

## 8. Standard README Structure

Recommended sections:

1. Product Header.
2. Badges.
3. Table of Contents.
4. Overview.
5. Objectives.
6. Features.
7. Application Preview.
8. Technology Stack.
9. Architecture.
10. Project Structure.
11. Getting Started.
12. Environment Variables.
13. Running the Application.
14. Testing.
15. API Documentation.
16. Project Management.
17. Roadmap.
18. Engineering Standards.
19. Contributing.
20. Security.
21. License.
22. Author.

Seções não aplicáveis podem ser omitidas.

## 9. Overview

A descrição do produto deve apresentar:

- Problema identificado.
- Público-alvo.
- Proposta de valor.
- Contexto de utilização.
- Objetivo principal.

Example:

FareRadar is a platform designed to monitor
and analyze historical flight prices,
supporting travelers in their purchasing decisions.

## 10. Features

Funcionalidades devem ser organizadas
de acordo com o estado real de implementação.

Example:

- [x] Project foundation.
- [ ] Flight route search.
- [ ] Historical price visualization.
- [ ] Price classification.
- [ ] Price alerts.

Não apresentar funcionalidades planejadas
como funcionalidades disponíveis.

## 11. Application Preview

Utilizar:

- Screenshots.
- GIF demonstrations.
- Short demonstration videos.
- Public application links.

Example:

```markdown
## Application Preview

![Dashboard](./assets/screenshots/dashboard.png)
```

Imagens devem representar versões reais
ou ser identificadas como protótipos.

Não expor dados pessoais, credenciais
ou informações sensíveis.

## 12. Technology Stack

Organizar tecnologias por responsabilidade.

| Category | Technologies |
|----------|--------------|
| Frontend | React, TypeScript |
| Backend | Node.js, Express |
| Database | PostgreSQL, Prisma |
| Testing | Vitest, Supertest, Playwright |
| DevOps | Docker, GitHub Actions |
| Management | GitHub Projects |

As tecnologias apresentadas são exemplos.

Cada README deve refletir a stack
efetivamente utilizada pelo produto.

## 13. Architecture

Apresentar uma visão geral da arquitetura.

```mermaid
flowchart LR
    U[User] --> F[Frontend]
    F --> A[REST API]
    A --> S[Application Services]
    S --> D[Database]
```

Detalhes adicionais devem ser mantidos
na documentação arquitetural do produto.

## 14. Project Structure

Example:

```text
product/
├── apps/
│   ├── frontend/
│   └── backend/
├── assets/
├── docs/
├── tests/
├── .github/
├── docker-compose.yml
├── .env.example
└── README.md
```

A estrutura apresentada deve corresponder
à organização real do repositório.

## 15. Getting Started

Documentar os pré-requisitos:

- Runtime versions.
- Package manager.
- Database requirements.
- Docker requirements.
- External service requirements.

Example:

```bash
git clone https://github.com/devstudio-br/product.git
cd product
npm ci
```

Os comandos devem ser adaptados
e validados em cada repositório.

## 16. Environment Variables

Disponibilizar um arquivo `.env.example`.

| Variable | Description | Required |
|----------|-------------|----------|
| PORT | Application port | Yes |
| DATABASE_URL | Database connection | Yes |
| NODE_ENV | Execution environment | Yes |

Não incluir credenciais reais,
tokens ou secrets na documentação.

## 17. Running the Application

Example:

```bash
npm run dev
```

Docker example:

```bash
docker compose up --build
```

Documentar:

- Application URL.
- API URL.
- Required services.
- Database initialization.
- Shutdown instructions.

Os comandos devem existir no projeto.

## 18. Testing

Example:

```bash
npm run test:unit
npm run test:integration
npm run test:e2e
npm run test:coverage
```

Documentar:

- Testing frameworks.
- Test categories.
- Execution instructions.
- Environment requirements.
- Coverage requirements.

## 19. API Documentation

Disponibilizar links para:

- OpenAPI specification.
- Swagger UI.
- Authentication instructions.
- API examples.

Example:

```markdown
[API Documentation](./docs/api/README.md)
```

## 20. Project Management

Apresentar links para:

- GitHub Projects.
- Product Backlog.
- GitHub Issues.
- Milestones.
- Roadmap.
- Releases.

Links devem apontar para recursos existentes
e acessíveis ao público pretendido.

## 21. Roadmap

Example:

| Version | Objective | Status |
|---------|-----------|--------|
| v0.1.0 | Project Foundation | Planned |
| v0.2.0 | Core Features | Planned |
| v0.3.0 | Analytics | Planned |
| v1.0.0 | Stable Release | Planned |

O roadmap representa planejamento,
não garantia de entrega.

## 22. Engineering Standards

Cada produto deve referenciar
o Engineering Handbook da Dev Studio.

```markdown
## Engineering Standards

This project follows the engineering guidelines
established by Dev Studio.

[Engineering Handbook](https://github.com/devstudio-br/engineering-handbook)
```

## 23. Contributing

Documentar:

- Contribution workflow.
- Branch conventions.
- Commit conventions.
- Pull Request requirements.
- Quality requirements.

Referenciar os documentos institucionais
quando aplicável.

## 24. Security

Informar o procedimento adequado
para comunicação de vulnerabilidades.

Não incentivar a publicação de vulnerabilidades
sensíveis em issues públicas.

## 25. License

Identificar a licença efetivamente adotada
pelo repositório.

Example:

```markdown
## License

See the [LICENSE](./LICENSE) file for details.
```

Não assumir que todos os produtos
possuem a mesma licença do Engineering Handbook.

## 26. Language Standards

Utilizar inglês preferencialmente
nos repositórios públicos dos produtos.

Documentação em português pode ser mantida
quando adequada ao público-alvo.

Versões traduzidas podem ser disponibilizadas:

```text
README.md
README.pt-BR.md
```

Manter as versões sincronizadas.

## 27. Accessibility

- Utilizar hierarquia adequada de títulos.
- Adicionar textos alternativos às imagens.
- Evitar informações exclusivamente visuais.
- Garantir legibilidade em temas claro e escuro.
- Utilizar links descritivos.
- Evitar excesso de elementos decorativos.

## 28. Maintenance

Atualizar o README quando houver alterações em:

- Installation procedures.
- Dependencies.
- Architecture.
- Environment variables.
- Available features.
- Testing commands.
- Release information.
- Project status.

Alterações relevantes devem acompanhar
o Pull Request correspondente.

## 29. README Quality Checklist

- [ ] Product name and description.
- [ ] Branding assets.
- [ ] Accurate badges.
- [ ] Feature documentation.
- [ ] Technology stack.
- [ ] Architecture overview.
- [ ] Installation instructions.
- [ ] Environment configuration.
- [ ] Testing instructions.
- [ ] Project management links.
- [ ] Engineering Handbook reference.
- [ ] License information.
- [ ] Valid internal and external links.
- [ ] No sensitive information.

## 30. Anti-patterns

Evitar:

- Badges com resultados fictícios.
- Screenshots desatualizados.
- Comandos de instalação não funcionais.
- Excesso de elementos decorativos.
- Funcionalidades inexistentes.
- Links quebrados.
- Credenciais expostas.
- Documentação incompatível com o código.

## 31. Related Documents

- [Requirements](./requirements.md)
- [UML Diagrams](./uml-diagrams.md)
- [API Documentation](./api-documentation.md)
- [Architecture Decision Records](./architecture-decision-records.md)
- [Definition of Done](../project-management/definition-of-done.md)

## 32. References

- [GitHub Markdown](https://docs.github.com/en/get-started/writing-on-github)
- [Shields.io](https://shields.io/)
- [Mermaid](https://mermaid.js.org/)
- [Make a README](https://www.makeareadme.com/)

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026