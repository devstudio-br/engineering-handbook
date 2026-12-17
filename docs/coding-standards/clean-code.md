
# Clean Code

### `{Coding Standards — Dev Studio}`

## 1. Introdução

Clean Code é um conjunto de práticas de desenvolvimento
que busca produzir código legível, organizado, testável
e de fácil manutenção.

Na Dev Studio, a qualidade do código deve ser considerada
durante todo o ciclo de desenvolvimento.

## 2. Objetivos

- Melhorar a legibilidade do código.
- Reduzir a complexidade.
- Facilitar a manutenção.
- Reduzir dívidas técnicas.
- Facilitar a implementação de testes.
- Promover a consistência entre os projetos.

## 3. Diretrizes

### 3.1. Nomes significativos

Variáveis, funções, classes e métodos devem possuir
nomes que expressem claramente sua finalidade.

Inadequado:

```typescript
const p = 1500;
const d = 0.10;
const r = p - (p * d);
```

Adequado:

```typescript
const ticketPrice = 1500;
const discountRate = 0.10;
const discountedPrice =
    ticketPrice - (ticketPrice * discountRate);
```

### 3.2. Funções pequenas

Uma função deve possuir uma responsabilidade clara
e um nível de abstração consistente.

```typescript
function calculateDiscount(
    price: number,
    discountRate: number
): number {
    return price * discountRate;
}
```

### 3.3. Early Return

Utilize retornos antecipados para reduzir
condicionais aninhadas.

Inadequado:

```typescript
function isValidPrice(price: number): boolean {
    if (Number.isFinite(price)) {
        if (price > 0) {
            return true;
        }
    }

    return false;
}
```

Adequado:

```typescript
function isValidPrice(price: number): boolean {
    if (!Number.isFinite(price)) {
        return false;
    }

    return price > 0;
}
```

### 3.4. Evitar Magic Numbers

Valores que representam regras de negócio
devem possuir nomes significativos.

```typescript
const GOOD_PRICE_THRESHOLD = 0.90;

function isGoodPrice(
    currentPrice: number,
    averagePrice: number
): boolean {
    return currentPrice <=
        averagePrice * GOOD_PRICE_THRESHOLD;
}
```

### 3.5. Comentários

Comentários devem explicar decisões, restrições
e motivos que não são evidentes no código.

Evite comentários que apenas repetem a implementação.

### 3.6. Tratamento de erros

Erros devem ser tratados explicitamente.

```typescript
function validatePrice(price: number): void {
    if (!Number.isFinite(price) || price <= 0) {
        throw new Error("Invalid ticket price.");
    }
}
```

Não ignore exceções silenciosamente.

### 3.7. Evitar duplicação

Aplique o princípio DRY quando diferentes trechos
representarem o mesmo conhecimento ou regra de negócio.

Evite abstrações prematuras apenas porque dois
trechos de código são visualmente semelhantes.

## 4. Princípios complementares

| Princípio | Finalidade |
| --- | --- |
| DRY | Evitar duplicação de conhecimento |
| KISS | Priorizar soluções simples |
| YAGNI | Evitar funcionalidades desnecessárias |
| SoC | Separar responsabilidades |
| SOLID | Melhorar o design orientado a objetos |

## 5. Padrões TypeScript

- Habilitar o modo strict.
- Evitar o uso desnecessário de any.
- Preferir const quando não houver reatribuição.
- Utilizar tipos explícitos em contratos públicos.
- Validar dados recebidos de fontes externas.
- Utilizar ESLint e Prettier.
- Remover imports e códigos não utilizados.

## 6. Aplicação no frontend

- Separar apresentação e regras de negócio.
- Criar componentes com responsabilidades claras.
- Extrair comportamentos reutilizáveis para hooks.
- Evitar componentes excessivamente grandes.
- Garantir acessibilidade e tratamento de estados.

## 7. Aplicação no backend

- Separar domínio, aplicação e infraestrutura.
- Manter controllers responsáveis pela camada HTTP.
- Centralizar regras de negócio.
- Utilizar injeção de dependências quando necessário.
- Validar entradas e tratar exceções.

## 8. Checklist de revisão

- [ ] Os nomes são claros e significativos.
- [ ] As responsabilidades estão bem definidas.
- [ ] Não existem duplicações desnecessárias.
- [ ] Os erros são tratados corretamente.
- [ ] Não existem valores mágicos injustificados.
- [ ] A tipagem está adequada.
- [ ] O código pode ser testado.
- [ ] Não existem credenciais expostas.
- [ ] O lint e os testes aplicáveis foram executados.

## 9. Referências

- Robert C. Martin — Clean Code.
- https://refactoring.guru/
- https://www.typescriptlang.org/docs/
- https://eslint.org/
- https://prettier.io/

---

**Dev Studio — Software Development & Engineering**

Founded by André Ventura · Since 2026
