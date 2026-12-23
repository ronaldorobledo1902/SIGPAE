# Processamento assíncrono — SIGPAE (Sistema de Gestão do Programa de Alimentação Escolar)

**Sistema:** SIGPAE  
**Data:** Dezembro/2026  
**Versão:** 1.0  
**Fontes:** `SME-SIGPAE-API` (`config/celery.py`, `config/settings/base.py`, tasks dos apps); transcrição do levantamento  

## 1. Visão geral

O SIGPAE tira da request HTTP o trabalho que pode esperar: sincronização com EOL (Escola Online), e-mail, encerramento de solicitação vencida, consolidação e geração de PDF/XLSX.

| Peça | Tecnologia | Papel |
| ---- | ---------- | ----- |
| Agenda | Celery Beat + `django-celery-beat` | Dispara tasks periódicas |
| Scheduler | `NaiveDatabaseScheduler` | Lê `PeriodicTask` no PostgreSQL; exclui a hora atual e a seguinte na semântica do crontab |
| Broker e resultado | Redis (`REDIS_URL`) | Fila e backend de resultado |
| Worker padrão | Celery | Tudo que não casa com a rota de PDF |
| Worker de PDF | Fila `pdf` | Tasks `src.*pdf*` |
| Painel | Flower | Listar e encerrar tasks; citado no Rancher; pacote só em dependência de desenvolvimento |

O levantamento descreveu **cerca de 20 a 30 tasks**, umas diárias, outras semanais ou mensais, inclusive de madrugada. A agenda **não está no código**: vive no banco.

A reunião alinhou manter Celery como orquestrador deste sistema, sem introduzir Airflow neste momento.

## 2. Por que existe fila de PDF

Relatórios WeasyPrint chegam a vários megabytes e pressionavam a memória do worker. A rota abaixo isola esse trabalho:

```text
CELERY_TASK_ROUTES = {"src.*pdf*": {"queue": "pdf"}}
```

Comentário no settings: a fila própria evita derrubar o worker padrão e permite escalar PDF à parte. Várias tasks de PDF/XLSX definem `time_limit` alto (3.000 a 15.000 segundos). O arquivo gerado fica disponível na **Central de Downloads**.

O Jenkinsfile da API reinicia `sigpae-celery`, e **não** declara um deployment separado de PDF. A existência do pod de PDF em cada ambiente precisa ser confirmada no Rancher; o código só garante a **rota da fila**.

## 3. Tasks por domínio

### 3.1 Institucional — `src/core/tasks.py`

- Atualização de escolas, alunos e totais
- Código CODAE e tipo de gestão
- Negativa de solicitações vencidas
- Matriculados por escola e período
- Calendário, cache de matriculados por faixa, histórico de matrícula
- PDF/XLSX de alunos matriculados

### 3.2 Comuns — `src/dados_comuns/tasks.py`

- E-mail
- `deleta_solicitacoes_abertas` (locks com mais de 10 segundos)
- Higiene de logs
- Atualização da versão do sistema

### 3.3 Perfil — `src/perfil/tasks.py`

- Cargo do usuário
- Planilhas CoreSSO (externo, servidor, unidade parceira)

### 3.4 Dieta, medição, produto, painéis, abastecimento

- Dieta: processamento, cancelamento automático, logs diários, relatórios
- Medição: solicitação do mês, PDFs/XLSX, relatórios financeiros, histórico de acesso da unidade
- Produto: relatórios de homologados, suspensos, reclamações
- Pré-recebimento: relatórios, feriados, avisos de etapa e documento de pagamento
- Logística: aviso de entrega e guia pendente
- IMR: PDF de supervisão e notificação
- Cardápio: ativação/desativação de vínculos de alimentação

## 4. Fluxo

![Fluxo de processamento assíncrono do SIGPAE](../diagramas/assets/SIGPAE-Arquitetura-Celery-C4.png)

## 5. Relação com o uso online

A separação existe para o relatório pesado **não** competir com a request da escola. O pico de negócio continua sendo o **início do mês**, quando cerca de 1.350 escolas lançam a medição. Nesse período, API, banco e workers compartilham o mesmo PostgreSQL e o mesmo Redis.

## 6. Riscos

A task sai da request HTTP e roda em processo próprio. A API ainda pode ficar lenta quando worker e Gunicorn disputam o mesmo recurso.

| Risco | Efeito |
| ----- | ------ |
| Beat sem agenda versionada | Ambiente novo sobe sem as tasks, ou com agenda diferente da produção |
| Worker PDF não implantado | Task `pdf` fica parada; relatório não chega à Central de Downloads |
| Redis indisponível | Fila, cache e WebSocket param juntos |
| `IGNORE_EXCEPTIONS` no cache | Falha de Redis no cache passa em silêncio; a fila Celery não tem esse amortecedor |
| Task longa no worker padrão | Se o nome não casar `src.*pdf*`, o relatório pesado volta a disputar o worker comum |
| XLSX fora da fila `pdf` | Tasks como `gera_xls_*`, `gera_xlsx_*` e `exporta_*_xlsx` têm `time_limit` de 3.000 s e o nome não casa a rota; o relatório de planilha ocupa o worker padrão |
| PostgreSQL único no pico | Relatório, consolidação e sync EOL leem e escrevem as mesmas tabelas da medição; no início do mês a request da escola espera no banco |
| Redis saturado | Fila e resultado Celery usam o mesmo `REDIS_URL` do cache e do Channels; pico de task atrasa cache e presença |
| Worker e API no mesmo nó | Os manifests Kubernetes não estão no Git; sem `requests`/`limits` conferidos no Rancher, o worker pesado disputa CPU e memória com o Gunicorn |
| Conexão longa no worker | Task de 3.000 a 15.000 s segura conexão; `CONN_MAX_AGE` padrão 60 e Gunicorn com 9 workers; o pool do PostgreSQL atrasa a request |
| Disco `MEDIA_ROOT` local | PDF e XLSX da Central de Downloads gravam no mesmo volume da API; I/O e espaço competem com o upload da escola |
| Flower exposto sem controle | Operação consegue derrubar task; o acesso precisa ficar restrito |

## 7. Referências

- [ADR-003](../documentos/adr/ADR-003-celery-pdf.md)

---

*Processamento assíncrono — SIGPAE — Dezembro/2026.*
