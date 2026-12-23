# Container — backend, workers e tempo real

## Processamento de Backend (SIGPAE)

Arquivo único do servidor.

### API — Django 5.2

REST com Django REST Framework. Autenticação JWT, sessão, Basic e Token. Permissão padrão `IsAuthenticated`. Paginação LimitOffset 100, com exceções sem paginação. OpenAPI em `/docs-swagger/`.

PostgreSQL via psycopg2. Cada request HTTP abre transação (`ATOMIC_REQUESTS`). Mídia em disco. E-mail via django-des.

**Premissa:** a regra de negócio e a autorização ficam na API. O frontend só esconde menu.

### WebSocket — Channels

Única rota: `ws/solicitacoes-abertas/`. Channel layer Redis. O consumer entra no grupo `solicitacoes_abertas` e devolve a lista inteira. Signals de `SolicitacaoAberta` reenviam a lista. A task periódica apaga registro sem heartbeat.

### Celery

Broker Redis. Beat com agenda no banco. Fila `pdf` para tasks de PDF. Detalhe em [documento_arquitetural_assincrono.md](../../visao-arquitetural/documento_arquitetural_assincrono.md).

### Integrações

Clientes HTTP do Sidecar para CoreSSO, EOL, SGP e PAPA. SOAP de remessa no app `logistica`.

### Comunicação transversal

| Destino | Padrão |
|---------|--------|
| Redis | Cache, fila, resultado, Channels |
| PostgreSQL | Estado de negócio e agenda do Beat |
| Disco | Upload e PDF |
| Sistemas SME | HTTP síncrono e tasks |
