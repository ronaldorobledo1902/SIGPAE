# ADR-003 — Celery, Beat e fila de PDF

| Campo            | Valor |
| ---------------- | ----- |
| **Status**       | Accepted (as-is) |
| **Data**         | 2026-12-22 |
| **Decisores**    | Equipe SIGPAE |
| **Sistema**      | SIGPAE API |
| **Relacionadas** | ADR-002, ADR-004 |

---

## Contexto

O sistema tem tasks periódicas (madrugada, dia, semana, mês) e relatórios PDF grandes. Gerar esses PDFs no worker comum pressionava memória. A reunião confirmou o worker separado e a permanência do Celery como orquestrador, sem migrar para Airflow neste ciclo.

## Decisão

1. Celery executa o trabalho assíncrono; Redis é o broker.
2. Celery Beat agenda; a agenda fica em `django_celery_beat` no PostgreSQL.
3. Tasks cujo nome casa `src.*pdf*` vão para a fila `pdf`.
4. PDF longo é publicado na Central de Downloads.
5. Flower fica disponível para listar e encerrar tasks.

## Consequências

### Positivas

- Request da escola não espera o relatório grande
- Worker de PDF pode receber mais memória sem inflar o worker comum
- Tasks institucionais rodam fora do horário de pico, quando a agenda assim definir

### Negativas

- Agenda não versionada no Git
- O Jenkinsfile deste repositório não reinicia um deployment de PDF; a implantação precisa ser conferida no cluster
- Beat, worker, cache e WebSocket compartilham o Redis

## Alternativas consideradas

| Alternativa | Motivo |
| ----------- | ------ |
| Gerar PDF na request | Já causou problema de memória |
| Airflow | Citado como prática de outro processo; a reunião manteve Celery no SIGPAE |
| Fila única | Insuficiente para o pico de WeasyPrint |

## Referências

- `documento_arquitetural_assincrono.md`
