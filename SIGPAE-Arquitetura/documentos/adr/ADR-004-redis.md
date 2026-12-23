# ADR-004 — Redis como cache, broker e channel layer

| Campo            | Valor |
| ---------------- | ----- |
| **Status**       | Accepted (as-is) |
| **Data**         | 2026-12-22 |
| **Decisores**    | Equipe SIGPAE |
| **Sistema**      | SIGPAE |
| **Relacionadas** | ADR-003, ADR-007 |

---

## Contexto

A API precisa de cache, de fila Celery e de canal para WebSocket. O compose local sobe um único Redis.

## Decisão

Usar **Redis** (`REDIS_URL`) para:

1. Cache Django (`django-redis`), com `IGNORE_EXCEPTIONS: True`
2. Broker e result backend do Celery
3. Channel layer do Channels
4. Token de serviço do Novo SGP, com lock

## Consequências

### Positivas

- Uma peça de infra para três usos
- Cache indisponível não derruba a request

### Negativas

- Redis fora do ar para fila, resultado e presença ao mesmo tempo
- Falha de cache fica silenciosa
- Versão de produção não está declarada no repositório; o compose local usa Redis 5.0.0

## Alternativas consideradas

| Alternativa | Motivo |
| ----------- | ------ |
| RabbitMQ para Celery | Não adotado; o broker vigente é Redis |
| Cache em memória do processo | Não serve para vários workers Gunicorn nem para Channels |

## Referências

- `config/settings/base.py` (`CACHES`, `CELERY_BROKER_URL`, `CHANNEL_LAYERS`)
- `docker-compose.yml`
