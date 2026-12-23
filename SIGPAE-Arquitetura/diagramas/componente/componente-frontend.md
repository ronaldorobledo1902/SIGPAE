# Componente: cliente do SIGPAE (Sistema de Gestão do Programa de Alimentação Escolar)

A SPA (Single Page Application) organiza rotas por módulo e escolhe a tela pelo perfil gravado no login.

![Componentes do frontend](../assets/DIAGRAMA_COMPONENTE_FRONTEND.png)

---

## 1. Visão geral (C3)

Estado de sessão no `localStorage`. Redux cobre formulários e filtros antigos. Context cobre downloads, tema e dados do usuário. A maior parte das telas usa estado local.

---

## 2. Componentes e responsabilidades

| Componente | Responsabilidade |
|------------|------------------|
| `src/index.jsx` | Store Redux, Sentry no Docker, bloqueio de PrintScreen em alguns ambientes |
| `src/App.tsx` | Interceptação CES, contexto global, toast |
| `src/routes.jsx` | Rotas públicas e `PrivateRoute` |
| `src/configs/rotas/` | Catálogo por módulo: alimentação, dieta, produto, medição, supervisão, abastecimento, pré/pós/recebimento, cadastros, configurações |
| `src/services/auth.jsx` | Login, refresh, logout, `meus-dados` |
| `src/services/_base.ts` | Axios, header JWT, refresh e fila de retry |
| `src/helpers/utilities.jsx` | Predicados de perfil |
| `src/components/Shareable/Sidebar/` | Menu por perfil |
| `src/services/websocket.jsx` | WebSocket nativo, sem token |
| `entrypoint.sh` | Injeta URL da API, Sentry, CES e servidor de WebSocket |

Módulos de rota: gestão de alimentação, dieta especial, gestão de produtos, medição inicial, supervisão, abastecimento, pré-recebimento, pós-recebimento, recebimento, cadastros, configurações e FAQ.

---

## 3. Diretrizes para o desenvolvedor

1. **Não gravar senha em `localStorage`.** O primeiro acesso ainda guarda `senhaAtual`; isso deve sair.
2. Chamada nova usa o Axios `_base`, para herdar refresh. `fetch` com token capturado na importação fica defasado depois do refresh.
3. Permissão de tela não substitui a permissão da API.
4. Fechar o WebSocket ao desmontar a tela.
5. Placeholder de ambiente (`API_URL_REPLACE_ME` e correlatos) precisa continuar alinhado ao `entrypoint.sh`.
6. Tela nova evita arquivo de milhares de linhas; medição e dieta já concentram esse risco.

---

## 4. Relação com ADRs / jornadas

| Tema | Referência |
|------|------------|
| Login e JWT | ADR-001 |
| SPA única | ADR-009 |
| Presença | ADR-007 |
| Jornada alimentação | contexto-alimentacao.md |
| Jornada abastecimento | contexto-abastecimento.md |
