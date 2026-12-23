# Documentação Arquitetural — SIGPAE (Sistema de Gestão do Programa de Alimentação Escolar)

**Sistema:** SIGPAE  
**Data da análise:** Dezembro/2026  
**Versão do documento:** 1.0  
**Fontes:** Repositórios `SME-SIGPAE-API` e `SME-SIGPAE-FrontEnd`; transcrição *PLANO ARQUITETURAL SIGPAE*; README dos dois repositórios  

## 1. Visão Geral do Sistema

O **SIGPAE** é o sistema da SME (Secretaria Municipal de Educação) de São Paulo para o **Programa de Alimentação Escolar**. A arquitetura as-is é um **monolito modular**: um backend Django e um frontend React, publicados em **Kubernetes** (Rancher).

O cidadão **não** acessa o SIGPAE. O usuário entra com RF (Registro Funcional), CPF ou código de operador. A API (Application Programming Interface) valida a credencial no SME Integração / CoreSSO e, se necessário, no SGP (Sistema de Gestão Pedagógica). Em seguida emite JWT (JSON Web Token).

O levantamento mostrou o Rancher com pods de backend, frontend, Celery, Celery PDF, Beat, WebSocket, Flower e um pod de documentação. 

### 1.1 — Mapa de produtos e repositórios

| Produto | Repositório | Tecnologia principal | Função | Situação |
| ------- | ----------- | -------------------- | ------ | -------- |
| **SIGPAE API** | `SME-SIGPAE-API` | Python **3.13.3**, Django **5.2.20**, DRF **3.18.3**, Celery **5.5.1**, Channels **4.3.1** | Regras de negócio, API REST, WebSocket, tasks | **Produção** |
| **SIGPAE FrontEnd** | `SME-SIGPAE-FrontEnd` | React **18.3.1**, Vite **8.3.5**, Node **22.15.1**, Nginx | Interface por perfil (escola, DRE, CODAE, empresa) | **Produção** |
| **PostgreSQL** | infra | Engine `django.db.backends.postgresql`; compose local `postgres:12.17-alpine` | Banco único do monolito | Produção; versão de produção **não** está nos repositórios |
| **Redis** | infra | compose local `redis:5.0.0-alpine` | Cache, broker Celery, result backend e Channels | Produção; versão de produção **não** está nos repositórios |

---

## 2. Diagrama de Arquitetura

Os diagramas estão no arquivo [ARQUITETURA - SIGPAE - C4.drawio](../diagramas/assets/ARQUITETURA - SIGPAE - C4.drawio). A topologia está descrita em [container.md](../diagramas/container/container.md) e na imagem abaixo.

![Diagrama de arquitetura](../diagramas/assets/DIAGRAMA_DE_ARQUITETURA.png)

---

## 3. Respostas às Questões Solicitadas (visão consolidada)

### 3.1 — Qual tipo de conexão?

Comunicação **síncrona HTTP/REST** entre o frontend e a API, **WebSocket** para presença de solicitação aberta, e **assíncrona via Celery/Redis** para tasks periódicas, e-mail, sincronização institucional e geração de PDF/XLSX.

#### Clientes → APIs

| Origem | Destino | Protocolo |
| ------ | ------- | --------- |
| SPA React | API Django (`/login/`, viewsets, relatórios) | HTTPS + header `Authorization: JWT <token>` |
| SPA React | `/ws/solicitacoes-abertas/` | WebSocket; em HTTPS o Nginx faz proxy para `${WEBSOCKET_SERVER}:8001` |
| SPA React | CES (pesquisa de satisfação) | HTTPS + `Authorization: Token` com `CES_TOKEN` injetado no container |
| SPA React | ViaCEP / repositório de CEP | HTTPS público |

As rotas Django **não** usam prefixo `/api/` no processo. O prefixo `/api` aparece na documentação OpenAPI (`SCHEMA_PATH_PREFIX_INSERT`) e, em produção, costuma ser tratado pelo proxy.

#### APIs / Workers → dados e integrações

| Conexão | Driver / padrão |
| ------- | --------------- |
| PostgreSQL | `psycopg2` 2.9.10; `ATOMIC_REQUESTS = True`; `CONN_MAX_AGE` padrão 60 em produção |
| Redis | `django-redis`, broker Celery, result backend e `channels_redis` |
| EOL / SGP / CoreSSO / PAPA | `httpx` via SME Sidecar SDK (`build_http_client`), com circuit breaker |
| PAPA logística | SOAP (Spyne) em `webserver/solicitacao-remessa/` |
| E-mail | `django-des` (`ConfiguredEmailBackend`) |
| Arquivos | Disco local em `src/media` |

**Não há GraphQL nem gRPC** nos repositórios analisados.

---

### 3.2 — Utiliza cache no sistema? Qual?

**Sim — Redis**, com três papéis no mesmo `REDIS_URL`.

| Camada | Mecanismo | Uso |
| ------ | --------- | --- |
| API Django | `django_redis.cache.RedisCache` | Cache de aplicação; `IGNORE_EXCEPTIONS: True` (falha de cache não derruba o request) |
| Token de serviço SGP | Redis | Token do Novo SGP reutilizado por cerca de 2h20, com lock |
| Celery | Redis broker + result backend | Fila padrão e fila `pdf` |
| Channels | `channels_redis` | Grupo `solicitacoes_abertas` |
| Frontend | `localStorage` | JWT, refresh e contexto de perfil; **não** é cache de servidor |
| Testes / docs | `LocMemCache` | Substitui Redis |

Não há evidência de CDN de API nem de cache HTTP na borda além do Nginx estático do frontend.

---

### 3.3 — Existe padrão de observabilidade?

**Observabilidade atual: parcial.** Há Sentry, Sidecar SME, Kibana citado no levantamento e Flower no Rancher. Não há health check HTTP no código.

| Capacidade | Backend | Frontend |
| ---------- | ------- | -------- |
| **Logging** | dictConfig; logger `sigpae`; arquivo `terceirizadas.log`; produção envia e-mail em HTTP 500 | `console` no WebSocket |
| **Erro de aplicação** | Sentry (`SENTRY_URL`, obrigatório no import de settings) | Sentry só quando `IS_DOCKER_ENVIRONMENT=true` |
| **APM / tracing** | SME Sidecar SDK (`ObservabilityMiddleware`, ASGI instrumentado, OTEL por env) | Não encontrado |
| **Métricas de uso** | Kibana citado na reunião (requisições) | Google Analytics e Microsoft Clarity em `index.html` |
| **Filas** | Flower (pacote de desenvolvimento; pod citado no Rancher; ausente do compose) | — |
| **Health check** | **Não encontrado** (`/health` ausente) | Nginx estático |
| **Análise estática** | Sonar no Jenkins em `homolog` (`SME-Terceirizadas`); Bandit no pre-commit | Sonar no Jenkins em `homolog` (`SME-Terceirizadas-Frontend`) |
| **Alerta de deploy** | Telegram no Jenkins | Telegram no Jenkins |

---

### 3.4 — Utiliza padrões de projeto? Quais?

#### Backend Django

| Padrão | Aplicado? | Implementação |
| ------ | --------- | ------------- |
| **Monolito modular por app Django** | Sim | Um app por domínio; URLs concatenadas em `config/urls.py` |
| **API REST com ViewSet + Serializer** | Sim | `DefaultRouter` por app |
| **Service layer** | Sim | `services.py` em vários apps; **não** há camada Repository |
| **Workflow / máquina de estados** | Sim | `django-xworkflows` em `src/dados_comuns/fluxo_status.py` (arquivo muito grande, concentra vários fluxos) |
| **Permissão por perfil e vínculo** | Sim | Classes DRF em `dados_comuns/permissions.py` e `permissions.py` dos apps |
| **Auditoria** | Sim | `django-auditlog` |
| **Task queue + scheduler em banco** | Sim | Celery + `django-celery-beat` com `NaiveDatabaseScheduler` |
| **CQRS / Event Sourcing** | Não | Há log de transição de solicitação, não um event store |
| **Microsserviços** | Não | Decisão as-is: manter o monolito |

#### Frontend

SPA React com rotas por módulo (`src/configs/rotas/`), serviços HTTP por domínio e, em vários fluxos, **um serviço por persona** (escola, DRE, CODAE, terceirizada). Estado: Redux clássico, Context e, sobretudo, `localStorage` para perfil. UI mista: Ant Design, Bootstrap/react-bootstrap e tema sb-admin-2. Formulários: `redux-form` e `react-final-form`.

---

### 3.5 — Pontos de entrada têm padrão de segurança?

#### Contexto

- Usuário autenticado por login institucional e JWT.
- Não é portal público, mas a API é alcançável pelos hosts `*.sme.prefeitura.sp.gov.br`.
- O frontend guarda o token no navegador e decide menu e rota com dados de `localStorage`. A autorização efetiva precisa estar na API.

#### Controles existentes

| Controle | Status | Detalhe |
| -------- | ------ | ------- |
| HTTPS na borda | Esperado no Ingress SME | Hosts `dev-sigpae`, `hom-sigpae`, `hom2-sigpae`, `treinamento-sigpae`, `qa-sigpae`, `sigpae` |
| Login | Sim | `POST /login/`; CoreSSO e fallback SGP |
| JWT | Sim | Header `JWT`; access e refresh com **100 horas** |
| Permissão default da API | Sim | `IsAuthenticated`, com exceções `AllowAny` (login, versão, feriados, recuperação de senha, alguns PDFs de produto, WSDL PAPA) |
| Hash de senha | Sim | Argon2 primeiro |
| CORS | **Aberto** | `CORS_ORIGIN_ALLOW_ALL = True` em `production.py` |
| CSRF | Middleware **ausente** | `CsrfViewMiddleware` não está em `MIDDLEWARE`; a API principal usa JWT, mas Admin e sessão continuam no mesmo processo |
| Rate limiting | **Não encontrado** | Sem throttle DRF |
| WebSocket | **Sem autenticação no consumer** | `connect()` aceita e entra no grupo; o frontend também não envia token na URL |
| Segredos | Variáveis de ambiente | `.env` ignorado pelo Git; `CES_TOKEN` do frontend entra no JavaScript publicado |
| HTTPS/HSTS no Django | Condicional | Só se `ENABLE_SECURITY`; HSTS de 60 segundos |
| Basic Authentication | Habilitada | Presente em `DEFAULT_AUTHENTICATION_CLASSES` |

Detalhamento: [seguranca/index.md](../seguranca/index.md).

---

### 3.6 — Utiliza mensageria?

**Sim, Celery sobre Redis.** Não há RabbitMQ nem Kafka nos repositórios.

| Fila / mecanismo | Papel |
| ---------------- | ----- |
| Fila Celery padrão | Tasks de sincronização, e-mail, workflow, relatórios que não são PDF |
| Fila `pdf` | Tasks cujo nome casa `src.*pdf*` (WeasyPrint; pico de memória) |
| Celery Beat | Agenda em `django_celery_beat.PeriodicTask` no PostgreSQL; o crontab **não** está versionado no código |
| Channels | Presença de solicitação aberta; não é fila de negócio |
| SME Sidecar | `SME_BROKER_URL` / `SME_LOG_QUEUE` para observabilidade, quando habilitado |

O levantamento citou **20 a 30 tasks** periódicas (diárias, semanais e mensais). A lista de tasks no código está em [documento_arquitetural_assincrono.md](./documento_arquitetural_assincrono.md).

---

### 3.7 — Padrão de branches

O Jenkinsfile dos dois repositórios publica e faz deploy quando a branch é `master`, `main`, `development`, `release` ou `homolog`. O namespace é:

| Branch | Namespace |
| ------ | --------- |
| `development` | `sme-sigpae-dev` |
| `homolog` | `sme-sigpae-hom` |
| `homolog-r2` | `sme-sigpae-hom2` (só no cálculo de namespace; o `when` do build Jenkins **não** inclui `homolog-r2`) |
| demais (`master` / `main` / `release`) | `sme-sigpae` |

GitHub Actions da API dispara em `master`, `main`, `homolog` e `homolog-r2`; o frontend, em `master`, `homolog` e `homolog-r2`. Desenvolvimento vai por workflow separado na branch `development`.

**O SIGPAE ainda usa** `development` **e também reconhece** `release` **e** `homolog`**.** Homologação operacional não está reduzida a um único nome. Produção (`master`/`main`) exige aprovação manual no Jenkins, com prazo de 24 horas. Em `homolog`/`release`, o Jenkins também reinicia o namespace `sme-sigpae-treino`.

Não há branch `test` nos pipelines analisados.

---

### 3.8 — Infra Kubernetes e dados (síntese)

| Item                                        | Valor observado                                                                                                                                                    |
| ------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Orquestração                                | Rancher SME (levantamento)                                                                                                                                         |
| Registry                                    | `registry.sme.prefeitura.sp.gov.br`                                                                                                                                |
| Imagem API                                  | `{branch}/sme-sigpae-api`                                                                                                                                          |
| Imagem Front                                | `{branch}/sigpae-frontend`                                                                                                                                         |
| Deployments reiniciados pelo Jenkins da API | `sigpae-backend`, `sigpae-beat`, `sigpae-celery`, `sigpae-frontend`                                                                                                |
| Worker PDF dedicado                         | Citado no levantamento e previsto na rota Celery; **o Jenkinsfile deste repositório não reinicia um deployment** `sigpae-celery-pdf`                               |
| WebSocket                                   | Nginx do frontend encaminha `/ws` para a porta **8001**; o processo ASGI de produção **não** está no `Dockerfile` da API (a imagem só expõe 8000 e não define CMD) |
| Namespaces                                  | `sme-sigpae-dev`, `sme-sigpae-hom`, `sme-sigpae-hom2`, `sme-sigpae`, `sme-sigpae-treino`                                                                           |
| Banco                                       | PostgreSQL                                                                                                                                                         |
| Cache / fila                                | Redis                                                                                                                                                              |
| Manifests Kubernetes no Git                 | **Não encontrados** nos dois repositórios                                                                                                                          |
| Gunicorn                                    | 9 workers, `worker_class = tornado`, bind `0.0.0.0:8000`                                                                                                           |

---

## 4. Sistemas em detalhe

### 4.1 — Backend — `SME-SIGPAE-API`

**Papel:** única API do produto. 

| Camada | Tecnologia |
| ------ | ---------- |
| HTTP | Gunicorn + Tornado (`config/gunicorn.ini`) |
| ASGI / WebSocket | Daphne/Channels em `config/asgi.py` |
| API | Django REST Framework, SimpleJWT, drf-spectacular (`/docs-swagger/`) |
| Domínio | Apps Django + services + xworkflows |
| PDF | WeasyPrint 70 |
| Admin | Django Admin; URL definida por `DJANGO_ADMIN_URL` em produção |

### 4.2 — Frontend — `SME-SIGPAE-FrontEnd`

**Papel:** interface única, com menu e rota conforme o perfil.

Build multi-stage: Node 22.15.1 gera `dist/`; Nginx alpine serve os estáticos. No start, `entrypoint.sh` exige `API_URL`, `SERVER_NAME`, `SENTRY_URL`, `NODE_ENV`, `WEBSOCKET_SERVER`, `CES_URL` e `CES_TOKEN`, e substitui placeholders no JavaScript.

Login grava JWT em `localStorage` e recarrega a aplicação para reavaliar as rotas. `PrivateRoute` exige token; `tipoUsuario` é um booleano calculado na carga do módulo de rotas.

### 4.3 — Processamento assíncrono

Ver [documento_arquitetural_assincrono.md](./documento_arquitetural_assincrono.md).

Beat agenda; o worker executa. PDFs grandes vão para a Central de Downloads. A separação da fila `pdf` ocorreu porque relatórios de vários megabytes pressionavam a memória do worker.

### 4.4 — Integrações

Ver [documento_arquitetural_integracoes.md](./documento_arquitetural_integracoes.md).

### 4.5 — Módulos de negócio no código

| Módulo | Apps / pastas | Observação |
| ------ | ------------- | ---------- |
| Alimentação | `kit_lanche`, `inclusao_alimentacao`, `cardapio`, `lancamento_inicial` | Fluxos por persona no frontend |
| Dieta especial | `dieta_especial` | Usa o WebSocket de solicitação aberta |
| Produto | `produto` | Homologação, reclamação, análise |
| Medição | `medicao_inicial` | Pico de início de mês; relatórios financeiros |
| Abastecimento | `pre_recebimento`, `recebimento`, `pos_recebimento`, `logistica` | Logística legado permanece no código |
| Supervisão | `imr` | Menu de supervisão oculto em produção no frontend |
| Cadastro institucional | `core`, `perfil`, `terceirizada`, `escola_aberta` | Escola, lote, DRE, CODAE, contrato, perfil |

---

## 5. Fluxos de negócio principais

### 5.1 — Login institucional

Detalhamento: [contexto-dados.md](../diagramas/contexto/contexto-dados.md).

```text
Usuário → SPA → POST /login/ → CoreSSO
                              ↘ fallback Novo SGP + EOL/SGP
         ← JWT access/refresh
SPA grava localStorage e carrega /usuarios/meus-dados/
```

### 5.2 — Solicitação de alimentação

```text
Escola cria solicitação → fluxo xworkflow (DRE / CODAE) → empresa do lote atende
Logs e notificações ficam em dados_comuns
```

### 5.3 — Dieta especial com presença

```text
CODAE abre a solicitação → REST cria SolicitacaoAberta
WebSocket /ws/solicitacoes-abertas/ avisa os demais
Heartbeat a cada 5 s; task remove registro parado há mais de 10 s
```

### 5.4 — Medição e PDF

```text
Escola lança o mês → API grava medição
Relatório pesado → Celery fila pdf → WeasyPrint → Central de Downloads
```

### 5.5 — Recebimento

```text
Pré-recebimento (cronograma, ficha, layout, documentos)
  → ficha de recebimento no armazém
  → memorando de ocorrência no pós-recebimento
```

---

## 6. Avaliação consolidada

| Dimensão | Nota |
| -------- | ---- |
| **Funcionalidade** | Adequada ao programa; recebimento e pós-recebimento ainda incompletos |
| **Segurança** | Média: login institucional e Argon2; CORS aberto, JWT de 100 h, WebSocket sem autenticação, token no `localStorage` |
| **Resiliência** | Média: Kubernetes e fila; login depende de sistema externo; sem health check no código |
| **Performance** | Adequada no uso semanal; pico de medição e PDF já exigiram CPU e fila separada; há tabelas com milhões de linhas |
| **Observabilidade** | Parcial: Sentry, Sidecar, Kibana e Flower; health check ausente |
| **Manutenibilidade** | Média: apps por domínio ajudam; frontend ainda mistura JS/TS, dois clientes HTTP e telas muito grandes |
| **DevOps / Deploy** | Esteira Jenkins + GitHub Actions existe; testes não entram no deploy; branches misturam `development`, `release` e `homolog` |
| **Escalabilidade** | O monolito atende o volume atual; escala hoje é vertical/réplica do mesmo serviço, não por módulo |

---

## Diagramas

A fonte dos diagramas está em draw.io. A estrutura C4 está descrita nos documentos abaixo:

| Documento | Conteúdo |
| --------- | -------- |
| [diagramas/contexto/contexto.md](../diagramas/contexto/contexto.md) | Contexto do sistema |
| [diagramas/container/container.md](../diagramas/container/container.md) | Containers |
| [diagramas/componente/componente-backend.md](../diagramas/componente/componente-backend.md) | Componentes da API |
| [diagramas/componente/componente-frontend.md](../diagramas/componente/componente-frontend.md) | Componentes do frontend |
| [diagramas/assets/index.md](../diagramas/assets/index.md) | Fonte draw.io e páginas |

---

## 7. Sugestão de pontos de falha que precisam ser analisados

#### Críticos (ação imediata recomendada)

| #   | Ponto de falha                                                                     | Impacto                                                  | Onde                                          |
| --- | ---------------------------------------------------------------------------------- | -------------------------------------------------------- | --------------------------------------------- |
| 1   | **Login síncrono depende de CoreSSO/SGP**                                          | Rede inteira sem acesso quando a integração cai          | `src/perfil/api/login.py`                     |
| 2   | **WebSocket sem autenticação** e broadcast da lista de solicitações abertas        | Exposição de quem está editando o quê                    | `src/dados_comuns/consumers.py`               |
| 3   | **CORS** `AllowAnyOrigin`                                                          | Qualquer origem chama a API no navegador                 | `config/settings/production.py`               |
| 4   | **JWT de 100 horas** no `localStorage`, sem blacklist configurada                  | Token roubado vale por vários dias                       | `SIMPLE_JWT` + `auth.jsx`                     |
| 5   | **Worker PDF e processo WebSocket** pouco explícitos no pipeline deste repositório | Relatório ou presença podem falhar mesmo com a API no ar | Jenkinsfile, Dockerfile, levantamento Rancher |
| 6   | **Sem health check**                                                               | Pod pode permanecer no Service sem banco ou Redis        | API                                           |

#### Relevantes

| # | Ponto | Impacto |
| - | ----- | ------- |
| 7 | Agenda do Beat só no banco | Task periódica some ou duplica sem rastro no Git |
| 8 | CI de teste desalinhado (GitHub Actions da API ainda cita Python 3.8 e Postgres 11) | Falso verde ou falso vermelho |
| 9 | Deploy sem testes automatizados | Regressão chega a homologação/produção |
| 10 | `fluxo_status.py` e telas de medição com milhares de linhas | Mudança de regra com alto risco |
| 11 | Versões de PostgreSQL e Redis divergentes entre compose, CI e README | Ambiente local diferente do esperado |
| 12 | Twisted pinado em pré-release `26.10.0rc1` | Runtime de WebSocket em versão não estável |

---

*Documentação arquitetural — SIGPAE — Dezembro/2026. Estado as-is.*
