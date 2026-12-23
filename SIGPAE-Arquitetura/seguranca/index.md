# Recomendações Prioritárias — SIGPAE (Sistema de Gestão do Programa de Alimentação Escolar)

**Sistema:** SIGPAE  
**Documento base:** [documento_arquitetural_sistema.md](../visao-arquitetural/documento_arquitetural_sistema.md)  
**Data:** Dezembro/2026  
**Versão:** 1.0  
**Público-alvo:** Equipe técnica, gestão de produto e stakeholders de operação

---

## 1. Contexto

Este documento consolida as **ações prioritárias** da análise arquitetural do SIGPAE, com o **motivo** de cada recomendação. O sistema atende o uso atual como monolito modular. O que pede atenção é o pico de medição, a dependência do login externo, a fila de PDF, e lacunas de segurança na API, no WebSocket e no frontend.

---

## 2. Análise de degradação de performance (início do mês)

### 2.1 — Situação atual

| Origem | Padrão | Cache / fila? |
|--------|--------|----------------|
| SPA React | HTTPS síncrono | Token e perfil no `localStorage` |
| API Django | Request + transação no PostgreSQL | Redis, com falha de cache ignorada |
| Login | Chamada síncrona a CoreSSO/SGP | Token de serviço SGP no Redis |
| Celery | Tasks e PDF | Fila Redis; PDF em fila própria |
| WebSocket | Lista de solicitações abertas | Redis Channels |
| Medição | 1.350 escolas no início do mês | Sem fila na request de lançamento |

### 2.2 — Por que degrada

- **Início do mês:** escolas, DRE e CODAE entram juntas para fechar a medição.
- **CPU baixa:** o levantamento registrou lentidão recente resolvida com aumento de CPU, não com queda total.
- **PDF grande:** sem a fila `pdf`, o worker comum perde memória e atrasa o restante.
- **Tabela grande:** há tabela com milhões de linhas; listagem sem paginação amplia o custo.
- **Login externo lento:** a request de entrada espera CoreSSO/SGP.
- `ATOMIC_REQUESTS`**:** toda request segura transação, inclusive leitura.

### 2.3 — Quando o impacto se torna perceptível

| Cenário | Impacto esperado |
|---------|------------------|
| Semana comum | Baixo a moderado; centenas de acessos simultâneos já seriam muito, segundo o levantamento |
| Início do mês | **Alto** — medição das escolas |
| Madrugada das tasks | **Médio** — sincronização EOL e relatórios |
| Redis ou worker PDF fora | Relatório e presença param; a tela pode continuar abrindo |
| CoreSSO fora | **Alto** — ninguém entra |

### 2.4 — Conclusão

O monolito **está atendendo**. A capacidade precisa ser olhada no pico de medição e no isolamento do PDF. Microsserviço não é o primeiro passo; o primeiro passo é health check, fila de PDF implantada, query e limite de request.

---

## 3. Curto prazo — segurança e estabilidade

### 3.1 — Autenticar o WebSocket e restringir o broadcast

**Por quê:** `SolicitacoesAbertasConsumer.connect` aceita a conexão e devolve todas as solicitações abertas. O frontend não envia token.

### 3.2 — Fechar CORS e revisar CSRF no que ainda usa sessão

**Por quê:** `CORS_ORIGIN_ALLOW_ALL = True` em produção. A whitelist está comentada. Admin e sessão Django continuam no mesmo processo, sem `CsrfViewMiddleware`.

### 3.3 — Reduzir a vida do JWT e tirar segredo do navegador

**Por quê:** access e refresh duram 100 horas e ficam no `localStorage`. O primeiro acesso grava a senha em `senhaAtual`. `CES_TOKEN` é publicado no bundle.

### 3.4 — Health check com PostgreSQL e Redis

**Por quê:** não há `/health` no código. O Kubernetes pode manter no ar um pod que não alcança o banco ou a fila.

### 3.5 — Confirmar worker PDF e processo da porta 8001 em cada ambiente

**Por quê:** o código roteia PDF e o Nginx espera WebSocket na 8001; o Jenkinsfile reinicia só `sigpae-celery` além de backend, beat e frontend. Se o pod certo não existir, o sintoma aparece só no relatório ou na presença.

### 3.6 — Tratar indisponibilidade de login como incidente de integração

**Por quê:** a maior parte das reclamações recentes, segundo o levantamento, é falha do SME Integração. O usuário vê o SIGPAE.

### 3.7 — Desligar ou proteger endpoints abertos demais

**Por quê:** há `AllowAny` em PDF de produto, WSDL e rotas de e-mail de teste (`email-teste/`, `visualiza-email/`). Basic Authentication está habilitada. Não há rate limit.

---

## 4. Médio prazo — observabilidade e resiliência

### 4.1 — Unificar branches e esteiras (ADR-008)

**Por quê:** `development`, `release` e `homolog` ainda convivem; Jenkins e GitHub Actions publicam em paralelo.

### 4.2 — Colocar testes no pipeline de promoção

**Por quê:** o deploy atual não executa pytest nem Jest. A API exige 83% de cobertura no `setup.cfg`, mas isso não segura o rollout. O frontend declara cobertura mínima de 1%.

### 4.3 — Versionar a agenda do Beat

**Por quê:** as 20 a 30 tasks periódicas não estão no Git. Ambiente novo depende de cópia manual do banco.

### 4.4 — Painel do pico de medição

**Por quê:** o Kibana mostra requisição, mas falta visão de login externo, fila `pdf`, tempo de lançamento e erro por módulo no início do mês.

### 4.5 — Rate limiting no login e nas listagens pesadas

**Por quê:** sem throttle, retry de tela ou abuso satura API e banco no pico.

### 4.6 — Alinhar runtime de teste e local ao de produção

**Por quê:** Docker da API usa Python 3.13.3; `.tool-versions` cita 3.11.7; GitHub Actions de teste cita Python 3.8 e Postgres 11. Redis e Postgres de produção não estão pinados no repositório.

---

## 5. Longo prazo — evolução

### 5.1 — Concluir recebimento, pós-recebimento e pagamento

**Por quê:** o levantamento descreveu esses módulos como incompletos. Sem eles, a trilha do alimento para no recebimento parcial.

### 5.2 — Reduzir dívida do frontend

| Tema | Situação | Direção |
|------|----------|---------|
| JS / TS | Maioria ainda JSX; `strict: false` | TypeScript nas telas novas |
| HTTP | Axios e `fetch` | Um cliente com refresh |
| UI | Ant Design + Bootstrap + CDN | Um kit principal |
| Telas | Arquivos com milhares de linhas | Quebrar medição e dieta |
| Serviços por persona | Pastas escola/DRE/CODAE/terceirizada | Serviço único com recorte de perfil |

### 5.3 — Quebrar `fluxo_status.py` por domínio

**Por quê:** um arquivo concentra os workflows. Mudança de dieta não deveria exigir ler o fluxo de guia e de medição.

### 5.4 — Extrair microsserviço só com evidência de carga

**Por quê:** a reunião manteve o monolito. A extração faz sentido quando um módulo degradar o restante e a escala do processo inteiro não bastar. Candidatos a observar: medição, PDF e sincronização EOL.

### 5.5 — Storage de arquivo fora do disco do pod

**Por quê:** `MEDIA_ROOT` local não aparece como volume compartilhado nestes repositórios. Réplica ou restart pode perder upload se o volume não estiver garantido na infra.

### 5.6 — Documentação Sphinx completa

**Por quê:** a equipe aposentou o MkDocs e documenta com Sphinx, ainda em poucos módulos. Endpoint e regra de negócio continuam espalhados.

---

## 6. Resumo executivo

| Horizonte | Foco | Qtd. itens | Prioridade geral |
|-----------|------|------------|------------------|
| Curto prazo (0–3 meses) | Segurança e pico operacional | 7 | **Crítica** — WebSocket, CORS, JWT, health, PDF/8001, login externo |
| Médio prazo (3–6 meses) | Esteira, agenda, observabilidade | 6 | **Alta** — branches, testes no deploy, Beat, painel do mês |
| Longo prazo (6–12 meses) | Módulos incompletos e dívida | 6 | **Planejada** — recebimento, frontend, workflow, storage |

**Destaques de maior impacto imediato:**

1. **Autenticar o WebSocket**
2. **Fechar CORS e proteger sessão/Admin**
3. **Encurtar JWT e remover senha/token do armazenamento inseguro**
4. **Health check e confirmação dos workers PDF e WebSocket**
5. **Monitorar login externo e o início do mês**

---

## 7. Referência

Documento arquitetural: [documento_arquitetural_sistema.md](../visao-arquitetural/documento_arquitetural_sistema.md)  
Integrações: [documento_arquitetural_integracoes.md](../visao-arquitetural/documento_arquitetural_integracoes.md)  
Assíncrono: [documento_arquitetural_assincrono.md](../visao-arquitetural/documento_arquitetural_assincrono.md)

---
