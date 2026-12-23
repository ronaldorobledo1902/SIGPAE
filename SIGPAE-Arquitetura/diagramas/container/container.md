# Container da Solução — SIGPAE (Sistema de Gestão do Programa de Alimentação Escolar)

Diagrama de **contêineres (C2)** do SIGPAE: topologia as-is do monolito modular em Kubernetes.

![Diagrama de arquitetura](../assets/DIAGRAMA_DE_ARQUITETURA.png)

O processo da porta 8001 e o worker exclusivo de PDF foram descritos no levantamento do Rancher. Nos repositórios, o Nginx do frontend aponta `/ws` para a porta 8001, a API roteia PDF para a fila `pdf`, e o Jenkins reinicia `sigpae-backend`, `sigpae-beat`, `sigpae-celery` e `sigpae-frontend`.

---

## Descrição das fronteiras e fluxos

### 1. Camada de apresentação

* **SPA React 18 + Vite** — uma aplicação, menus por perfil.
* **Nginx** — estáticos, fallback de rota e proxy WebSocket.
* Não há aplicativo mobile neste escopo.

### 2. Camada de ingresso

* Hosts observados em `CSRF_TRUSTED_ORIGINS`: `dev-sigpae`, `hom-sigpae`, `hom2-sigpae`, `treinamento-sigpae`, `fia-sigpae`, `qa-sigpae` e `sigpae`, todos em `sme.prefeitura.sp.gov.br`.
* Prefixo `/api` é convenção de proxy/documentação; o Django expõe as rotas na raiz.

### 3. Camada de API e workers

| Container | Tecnologia | Papel |
|-----------|------------|-------|
| API | Django 5.2 / Gunicorn Tornado | REST, login, regras |
| WebSocket | Channels + Daphne | Solicitações abertas |
| Beat | Celery Beat | Agenda no banco |
| Worker | Celery | Tasks gerais |
| Worker PDF | Celery fila `pdf` | Relatórios WeasyPrint |
| Flower | Flower | Operação das filas |

### 4. Camada de dados

* **PostgreSQL** — banco único; `ATOMIC_REQUESTS`
* **Redis** — cache, broker, resultado e Channels
* **Disco** — `MEDIA_ROOT` local; sem S3/MinIO nos repositórios

### 5. Operação

* **Jenkins** + registry SME + `kubectl rollout restart`
* **GitHub Actions** em paralelo, também com build e deploy
* Sonar em `homolog`
* Aprovação manual para `master`/`main`
* Telegram ao fim do job Jenkins

### 6. Serviços externos

* CoreSSO / SME Integração, EOL, SGP, PAPA, CES, ViaCEP, Sentry, GitHub (versão)

---

## O que existe neste C2

| Padrão | SIGPAE as-is |
|--------|----------------|
| BFF único | **Ausente** — a SPA chama a API |
| Mensageria | **Celery/Redis** |
| Login cidadão | **Ausente** |
| Banco por módulo | **Ausente** — um PostgreSQL |
| Microsserviço por domínio | **Ausente** — apps no mesmo deploy |
