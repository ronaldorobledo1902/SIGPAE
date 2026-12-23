# ADRs (Architecture Decision Records) — SIGPAE (Sistema de Gestão do Programa de Alimentação Escolar)

**Pacote mínimo** de Architecture Decision Records gerado a partir da documentação arquitetural (dezembro/2026).

Formato: decisões com Contexto → Decisão → Consequências → Alternativas → Referências.

| Status | Significado |
|--------|-------------|
| **Accepted (as-is)** | Decisão já vigente em produção; documentada retrospectivamente |
| **Proposed** | Decisão recomendada; aguarda aceite e implementação |

---

## Índice

| ADR | Título | Status |
|-----|--------|--------|
| [ADR-001](./ADR-001-autenticacao.md) | Autenticação — login institucional + JWT (JSON Web Token) | Accepted (as-is) |
| [ADR-002](./ADR-002-monolito-modular.md) | Arquitetura — monolito modular, sem microsserviços neste ciclo | Accepted (as-is) |
| [ADR-003](./ADR-003-celery-pdf.md) | Assíncrono — Celery, Beat e fila de PDF | Accepted (as-is) |
| [ADR-004](./ADR-004-redis.md) | Cache e broker — Redis | Accepted (as-is) |
| [ADR-005](./ADR-005-integracoes.md) | Dados — EOL (Escola Online), SGP (Sistema de Gestão Pedagógica), CoreSSO e PAPA | Accepted (as-is) |
| [ADR-006](./ADR-006-cicd.md) | CI/CD (Integração Contínua / Entrega Contínua) — Jenkins e GitHub Actions | Accepted (as-is) |
| [ADR-007](./ADR-007-websocket.md) | Tempo real — WebSocket de solicitação aberta | Accepted (as-is) |
| [ADR-008](./ADR-008-branches.md) | Branches — unificar `development` / `homolog` / `master` | Proposed |
| [ADR-009](./ADR-009-frontend.md) | Frontend — SPA (Single Page Application) React + Vite | Accepted (as-is) |
| [ADR-010](./ADR-010-postgresql.md) | Dados — PostgreSQL único | Accepted (as-is) |

---

## Mapa de dependências

```text
ADR-001 (auth)
   └── ADR-005 (CoreSSO / SGP)
   └── ADR-009 (token no frontend)

ADR-002 (monolito)
   ├── ADR-010 (PostgreSQL único)
   ├── ADR-003 (Celery)
   └── ADR-004 (Redis)

ADR-003 (Celery)
   └── ADR-004 (Redis broker)

ADR-007 (WebSocket)
   └── ADR-004 (Channels no Redis)

ADR-006 (CI/CD as-is)
   └── ADR-008 (branches) [Proposed]
```

---

## Documentos de origem

- `visao-arquitetural/documento_arquitetural_sistema.md`
- `visao-arquitetural/documento_arquitetural_integracoes.md`
- `visao-arquitetural/documento_arquitetural_assincrono.md`
- `seguranca/index.md`
- Repositórios `SME-SIGPAE-API` e `SME-SIGPAE-FrontEnd`
- Transcrição *PLANO ARQUITETURAL SIGPAE*

---

*Gerado em 22/12/2026 — pacote mínimo (10 ADRs).*
