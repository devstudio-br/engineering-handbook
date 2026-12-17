
# Frontend Architecture

### `{Software Architecture — Dev Studio}`

## 1. Introdução

A arquitetura frontend da Dev Studio busca construir
interfaces modulares, responsivas, acessíveis,
reutilizáveis e de fácil manutenção.

A organização será baseada em funcionalidades,
separação de responsabilidades e composição
de componentes.

## 2. Tecnologias de referência

| Tecnologia | Finalidade |
| --- | --- |
| React | Construção de interfaces |
| TypeScript | Tipagem estática |
| Vite | Desenvolvimento e build |
| Styled Components | Estilização |
| React Router | Navegação |
| TanStack Query | Gerenciamento de estado remoto |
| React Hook Form | Gerenciamento de formulários |
| Zod | Validação de dados |
| ApexCharts | Visualização de dados |
| Framer Motion | Animações |
| Ionicons | Iconografia |
| Vitest | Testes unitários |
| Testing Library | Testes de componentes |
| Playwright | Testes End-to-End |

As tecnologias devem ser selecionadas conforme
as necessidades de cada produto.

## 3. Estrutura de diretórios

```text
frontend/
├── public/
├── src/
│   ├── app/
│   │   ├── providers/
│   │   ├── routes/
│   │   └── App.tsx
│   ├── assets/
│   │   ├── images/
│   │   ├── icons/
│   │   └── fonts/
│   ├── components/
│   │   ├── Button/
│   │   ├── Input/
│   │   ├── Modal/
│   │   ├── Spinner/
│   │   └── Layout/
│   ├── features/
│   │   └── price-analysis/
│   │       ├── components/
│   │       ├── hooks/
│   │       ├── services/
│   │       ├── schemas/
│   │       └── types/
│   ├── pages/
│   ├── hooks/
│   ├── services/
│   ├── contexts/
│   ├── styles/
│   │   ├── themes/
│   │   └── global.ts
│   ├── types/
│   ├── utils/
│   └── main.tsx
├── tests/
│   ├── integration/
│   └── e2e/
├── .env.example
├── Dockerfile
├── package.json
├── tsconfig.json
└── vite.config.ts
```

## 4. Responsabilidades

| Diretório | Responsabilidade |
| --- | --- |
| app | Inicialização, providers e rotas |
| assets | Recursos visuais |
| components | Componentes compartilhados |
| features | Funcionalidades de negócio |
| pages | Composição das páginas |
| hooks | Comportamentos compartilhados |
| services | Infraestrutura de comunicação |
| contexts | Estados globais compartilhados |
| styles | Temas e estilos globais |
| types | Contratos compartilhados |
| utils | Funções utilitárias genéricas |

## 5. Componentes

Componentes devem possuir responsabilidades claras.

Estrutura padrão:

```text
PriceCard/
├── PriceCard.tsx
├── PriceCard.test.tsx
└── styles.ts
```

Exemplo:

```tsx
interface PriceCardProps {
    priceInCents: number;
}

export function PriceCard({
    priceInCents
}: PriceCardProps) {
    const formattedPrice = new Intl.NumberFormat(
        "pt-BR",
        {
            style: "currency",
            currency: "BRL"
        }
    ).format(priceInCents / 100);

    return <article>{formattedPrice}</article>;
}
```

Diretrizes:

- Utilizar componentes funcionais.
- Tipar as propriedades.
- Priorizar composição.
- Evitar componentes excessivamente grandes.
- Separar regras complexas da apresentação.
- Utilizar HTML semântico.

## 6. Styled Components

A estilização deve utilizar styled-components
como abordagem de referência.

Exemplo:

```typescript
import styled from "styled-components";

export const Container = styled.article`
    padding: 1rem;
    border-radius: 0.75rem;
    background: ${({ theme }) =>
        theme.colors.surface};
    color: ${({ theme }) =>
        theme.colors.text};
`;
```

Os tipos do tema devem ser declarados
na configuração TypeScript do projeto.

## 7. Design System e temas

Os produtos devem centralizar seus design tokens.

```text
styles/
├── themes/
│   ├── light.ts
│   ├── dark.ts
│   └── index.ts
├── tokens.ts
├── styled.d.ts
└── global.ts
```

Exemplo:

```typescript
export const lightTheme = {
    colors: {
        primary: "#FF681F",
        secondary: "#FF174F",
        background: "#F8FAFC",
        surface: "#FFFFFF",
        text: "#111827"
    },
    spacing: {
        small: "0.5rem",
        medium: "1rem",
        large: "2rem"
    }
};
```

Cada produto pode possuir sua própria identidade visual,
mantendo a organização dos tokens.

## 8. Hooks

Hooks devem encapsular comportamentos reutilizáveis
e respeitar as regras de hooks do React.

Exemplo:

```typescript
import { useState } from "react";

export function useDisclosure() {
    const [isOpen, setIsOpen] = useState(false);

    const open = () => setIsOpen(true);
    const close = () => setIsOpen(false);

    return { isOpen, open, close };
}
```

Evite extrair comportamentos triviais quando
não houver benefício de reutilização ou legibilidade.

## 9. Comunicação com a API

A comunicação HTTP deve ser centralizada.

```typescript
import { z } from "zod";

const API_URL = import.meta.env.VITE_API_URL;

export async function request<T>(
    path: string,
    schema: z.ZodType<T>,
    options?: RequestInit
): Promise<T> {
    const response = await fetch(
        `${API_URL}${path}`,
        options
    );

    if (!response.ok) {
        throw new Error(
            `Request failed: ${response.status}`
        );
    }

    const data: unknown = await response.json();

    return schema.parse(data);
}
```

O exemplo representa endpoints com resposta JSON.

Respostas sem conteúdo, cancelamento de requisições,
autenticação e erros estruturados devem ser tratados
conforme os contratos da API.

## 10. Gerenciamento de estado

| Tipo de estado | Abordagem |
| --- | --- |
| Estado local | useState |
| Estado local complexo | useReducer |
| Estado global compartilhado | Context API |
| Estado remoto | TanStack Query |
| Formulários | React Hook Form |
| Filtros navegáveis | URL Search Params |

Evite armazenar globalmente estados que pertencem
a um único componente.

Não duplique dados que podem ser derivados
de estados existentes.

## 11. Fluxo de comunicação

```mermaid
sequenceDiagram
    participant User
    participant Page
    participant Hook
    participant Service
    participant API

    User->>Page: Interação
    Page->>Hook: Executar ação
    Hook->>Service: Solicitar dados
    Service->>API: HTTP Request
    API-->>Service: HTTP Response
    Service-->>Hook: Dados validados
    Hook-->>Page: Atualizar estado
    Page-->>User: Renderizar interface
```

## 12. Estados da interface

Toda funcionalidade assíncrona deve considerar:

- Loading.
- Success.
- Error.
- Empty State.
- Retry, quando aplicável.

Erros devem apresentar mensagens compreensíveis
e orientar o usuário sobre possíveis ações.

## 13. Acessibilidade

Os produtos devem buscar conformidade com WCAG 2.2 AA.

Diretrizes:

- Utilizar HTML semântico.
- Garantir navegação por teclado.
- Manter contraste adequado.
- Utilizar textos alternativos em imagens.
- Associar labels aos campos.
- Garantir foco visível.
- Respeitar prefers-reduced-motion.
- Não utilizar apenas cores para comunicar estados.
- Testar interfaces com tecnologias assistivas.

Recursos adicionais, como ajuste de fonte,
temas e integração com VLibras, podem ser adotados
conforme as necessidades do produto.

## 14. Responsividade

Adotar uma abordagem mobile-first quando apropriado.

Breakpoints iniciais de referência:

| Dispositivo | Largura |
| --- | --- |
| Mobile | Abaixo de 576px |
| Small Tablet | A partir de 576px |
| Tablet | A partir de 768px |
| Desktop | A partir de 1024px |
| Large Desktop | A partir de 1440px |

Os breakpoints devem considerar o comportamento
do conteúdo, não apenas modelos de dispositivos.

## 15. Segurança

- Não armazenar segredos no frontend.
- Validar entradas recebidas.
- Evitar renderização de HTML não confiável.
- Não confiar em permissões verificadas apenas na interface.
- Utilizar HTTPS em produção.
- Adotar uma estratégia segura de autenticação.
- Evitar armazenar dados sensíveis desnecessariamente.

Variáveis VITE_* são públicas no bundle do frontend.

## 16. Performance

- Utilizar lazy loading quando necessário.
- Evitar requisições duplicadas.
- Otimizar imagens.
- Monitorar o tamanho do bundle.
- Utilizar cache de dados remotos.
- Aplicar memoização somente quando houver benefício.
- Evitar animações que prejudiquem a usabilidade.

## 17. Estratégia de testes

| Teste | Ferramenta |
| --- | --- |
| Funções e hooks | Vitest |
| Componentes | Testing Library |
| Integração | Vitest e MSW |
| End-to-End | Playwright |
| Acessibilidade | axe e validação manual |

## 18. Checklist

- [ ] Componentes possuem responsabilidades claras.
- [ ] A estrutura segue as convenções do projeto.
- [ ] Os dados externos são validados.
- [ ] Os estados assíncronos são tratados.
- [ ] A interface é responsiva.
- [ ] A acessibilidade foi considerada.
- [ ] Não existem segredos no bundle.
- [ ] Os componentes relevantes possuem testes.
- [ ] O lint e o build foram executados.

## 19. Referências

- https://react.dev/
- https://www.typescriptlang.org/docs/
- https://styled-components.com/
- https://vite.dev/
- https://tanstack.com/query/
- https://www.w3.org/TR/WCAG22/

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026
