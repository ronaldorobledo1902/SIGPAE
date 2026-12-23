# ADR-009 — Frontend SPA React + Vite

| Campo            | Valor |
| ---------------- | ----- |
| **Status**       | Accepted (as-is) |
| **Data**         | 2026-12-22 |
| **Decisores**    | Equipe SIGPAE |
| **Sistema**      | SIGPAE FrontEnd |
| **Relacionadas** | ADR-001 |

---

## Contexto

O frontend nasceu em 2019 com Create React App. Depois migrou para Vite. A interface é uma única SPA, com menu conforme o perfil.

## Decisão

1. Manter uma SPA React 18, construída com Vite.
2. Servir o build pelo Nginx, com configuração injetada no start do container.
3. Organizar rotas por módulo de negócio.
4. Falar com a API por HTTPS/JWT e com o WebSocket de presença.

## Consequências

### Positivas

- Um frontend para todas as personas
- Build mais rápido que o Create React App
- A mesma imagem recebe URL de API por ambiente

### Negativas

- Código ainda mistura JSX e TypeScript, Axios e `fetch`, Redux Form e Final Form, Ant Design e Bootstrap
- Permissão de rota é calculada na carga, a partir do `localStorage`
- `CES_TOKEN` entra no JavaScript publicado

## Alternativas consideradas

| Alternativa | Motivo |
| ----------- | ------ |
| Um frontend por persona | Multiplicaria deploy sem necessidade atual |
| Permanecer no Create React App | Abandonado; o repositório já está em Vite |

## Referências

- `SME-SIGPAE-FrontEnd/package.json`
- `SME-SIGPAE-FrontEnd/Dockerfile`
- `SME-SIGPAE-FrontEnd/entrypoint.sh`
- `SME-SIGPAE-FrontEnd/src/configs/rotas/index.ts`
