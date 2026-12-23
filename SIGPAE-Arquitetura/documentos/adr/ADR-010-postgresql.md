# ADR-010 — PostgreSQL único

| Campo            | Valor |
| ---------------- | ----- |
| **Status**       | Accepted (as-is) |
| **Data**         | 2026-12-22 |
| **Decisores**    | Equipe SIGPAE |
| **Sistema**      | SIGPAE API |
| **Relacionadas** | ADR-002 |

---

## Contexto

O levantamento confirmou que o banco do SIGPAE é PostgreSQL. O monolito concentra todos os módulos nesse banco. Há tabelas com milhões de linhas e outras ainda na casa dos milhares.

## Decisão

1. PostgreSQL é o banco de registro do SIGPAE.
2. Todos os apps Django usam a mesma base `default`.
3. Cada request HTTP roda em transação (`ATOMIC_REQUESTS`).
4. Painéis consolidados usam views SQL no mesmo banco.
5. A agenda do Celery Beat também fica nesse banco.

## Consequências

### Positivas

- Fluxo entre módulos não precisa de integração interna
- Backup e restore têm um único alvo de negócio

### Negativas

- Query pesada de um módulo compete com o lançamento de medição
- Não há réplica de leitura declarada no código
- Versão de produção não está fixada no repositório; compose local usa 12.17, CI de teste cita 11, README cita 14

## Alternativas consideradas

| Alternativa | Motivo |
| ----------- | ------ |
| Banco por módulo | Contradiz o monolito vigente |
| SQL Server | O sistema e o levantamento indicam PostgreSQL |

## Referências

- `config/settings/base.py` (`DATABASES`)
- `docker-compose.yml`
- Transcrição do levantamento (“o banco é Postgres”)
