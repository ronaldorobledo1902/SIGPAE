# Container — cliente (SPA React)

## Processamento de FrontEnd

Arquivo único do cliente **SIGPAE**.

### SIGPAE FrontEnd — `SME-SIGPAE-FrontEnd`

React 18.3.1, Vite 8.3.5, React Router 7, Redux 4, Axios 1.20, Ant Design 5, Bootstrap 5. Node 22.15.1 no Docker.

| Destino | Protocolo | Uso |
|---------|-----------|-----|
| API SIGPAE | HTTPS + `Authorization: JWT` | Login, telas, relatórios |
| `/ws/solicitacoes-abertas/` | WebSocket | Presença na dieta especial |
| CES | HTTPS + token de serviço | Pesquisa de satisfação |
| Sentry | SDK | Erro no browser, só no container Docker |

O frontend **não** acessa PostgreSQL, Redis, EOL nem SGP.

### Build e runtime

1. `npm ci` e `npm run build` geram `dist/`.
2. Nginx alpine serve os arquivos com usuário não root.
3. `entrypoint.sh` troca placeholders (`API_URL_REPLACE_ME`, `SENTRY_URL_REPLACE_ME`, `CES_TOKEN_REPLACE_ME` e correlatos).
4. Em HTTPS, o WebSocket usa `wss://{host}/ws/...`; o Nginx encaminha para `${WEBSOCKET_SERVER}:8001`.

### Autenticação no cliente

- `POST /login/`
- Access e refresh em `localStorage`
- Refresh em `POST /api-token-refresh/`
- Perfil, visão, lotes e flags de módulo também ficam em `localStorage`
- Logout limpa o armazenamento e volta a `/login`; não há invalidação do token no servidor neste fluxo

### Fronteira

A SPA não agenda Celery, não gera PDF no servidor e não valida a senha institucional. Isso fica na API e nos sistemas externos.
