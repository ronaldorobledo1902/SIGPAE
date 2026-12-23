# ADR-007 — WebSocket de solicitação aberta

| Campo            | Valor |
| ---------------- | ----- |
| **Status**       | Accepted (as-is) |
| **Data**         | 2026-12-22 |
| **Decisores**    | Equipe SIGPAE |
| **Sistema**      | SIGPAE |
| **Relacionadas** | ADR-004 |

---

## Contexto

A CODAE pediu para ver, em tempo real, quando outra pessoa está com uma solicitação de dieta especial aberta, no estilo de presença de edição compartilhada.

## Decisão

1. Gravar `SolicitacaoAberta` via REST enquanto a tela está em edição, com heartbeat.
2. Publicar a lista no WebSocket `ws/solicitacoes-abertas/`.
3. Usar Channels e Redis como channel layer.
4. No frontend, abrir o socket só no perfil de dieta especial, nas listas de recebidas/pendentes.
5. Em HTTPS, o Nginx do frontend faz proxy de `/ws` para a porta 8001.
6. Task remove registro sem atualização há mais de 10 segundos.

## Consequências

### Positivas

- Evita duas pessoas editarem a mesma dieta sem saber
- Não exige polling pesado na lista

### Negativas

- O consumer aceita conexão **sem autenticar**
- O broadcast leva a lista inteira de solicitações abertas
- O frontend não envia token na URL do socket
- A porta 8001 e o processo ASGI não estão descritos no Dockerfile da API

## Alternativas consideradas

| Alternativa | Motivo |
| ----------- | ------ |
| Polling REST | Foi substituído pelo socket para a presença |
| Socket autenticado com JWT | **Recomendado como evolução**; o as-is não faz essa checagem |

## Referências

- `src/dados_comuns/consumers.py`
- `src/dados_comuns/urls.py`
- `SME-SIGPAE-FrontEnd/src/services/websocket.jsx`
- `SME-SIGPAE-FrontEnd/conf/default.conf`
