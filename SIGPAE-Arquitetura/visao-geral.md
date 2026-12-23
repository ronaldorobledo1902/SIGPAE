# Visão Geral

O **SIGPAE (Sistema de Gestão do Programa de Alimentação Escolar)** é o sistema da SME (Secretaria Municipal de Educação) de São Paulo, desenvolvido com a CODAE (Coordenadoria de Alimentação Escolar), para gerir o fornecimento de alimentação em todas as escolas da rede.

Não é um conjunto de microsserviços: é um **monolito modular**. Há um repositório de backend (`SME-SIGPAE-API`, Django) e um repositório de frontend (`SME-SIGPAE-FrontEnd`, React). Os dois são implantados em Kubernetes (Rancher).

## O que o sistema oferece

- Solicitações de alimentação (inclusão, kit lanche, suspensão, alteração e inversão de cardápio) atendidas pela empresa terceirizada do lote
- Dieta especial (intolerância, autismo, alimentação enteral e demais casos) com autorização da CODAE
- Gestão de produtos homologados por edital
- Medição inicial: contabilização mensal do que foi servido, base do faturamento das empresas
- Abastecimento (chamado de logística por convenção): cronograma, ficha técnica, layout de embalagem, documentos, ficha de recebimento e memorando de ocorrência
- Supervisão / IMR (Índice de Medição de Resultados) e painéis gerenciais
- Integração com EOL (Escola Online), SGP (Sistema de Gestão Pedagógica) e autenticação institucional (CoreSSO / SME Integração)

## Como a solução está organizada

| Camada | Componentes |
|--------|-------------|
| **Apresentação** | SPA (Single Page Application) React 18 + Vite, servida por Nginx |
| **API (Application Programming Interface)** | Django 5.2 + Django REST Framework, Python 3.13 |
| **Tempo real** | Django Channels + Redis; Nginx faz proxy de `/ws` para a porta 8001 |
| **Processamento assíncrono** | Celery + Celery Beat; fila `pdf` separada da fila padrão |
| **Dados** | PostgreSQL (banco único do monolito) + Redis (cache, broker, channel layer) |
| **Arquivos** | Sistema de arquivos local (`MEDIA_ROOT`); PDFs grandes vão para a Central de Downloads |
| **Runtime** | Kubernetes (Rancher), registry `registry.sme.prefeitura.sp.gov.br` |
| **CI/CD (Integração Contínua / Entrega Contínua)** | Jenkins e GitHub Actions, com `kubectl rollout restart` |

## Premissas importantes

- Não é portal público: o usuário autentica com RF (Registro Funcional), CPF ou código de operador; a senha é validada nos sistemas institucionais
- O cardápio do dia a dia **não** é cadastrado no SIGPAE; o sistema trata a **exceção** (troca, inversão, suspensão, kit de passeio, lanche emergencial)
- Escolas são agrupadas em **lotes**; cada lote é atendido por uma empresa vencedora de licitação
- A estrutura escolar e o login dependem de sistemas externos; falha no SME Integração impede o acesso
- A arquitetura as-is permanece monolítica; a divisão em microsserviços fica para quando um módulo passar a degradar o conjunto

## Onde aprofundar

| Seção | Conteúdo |
|-------|----------|
| [Visão de negócio](visao-negocio/index.md) | Personas, jornadas, escopo e riscos |
| [Visão arquitetural](visao-arquitetural/index.md) | Documentação técnica do monolito, integrações e processamento assíncrono |
| [Documentos / ADRs (Architecture Decision Records)](documentos/index.md) | Decisões arquiteturais |
| [Diagramas C4 (Context, Containers, Components, Code)](diagramas/index.md) | Contexto, container e componentes (texto, Mermaid e PNG; draw.io em assets) |

> Esta documentação descreve o SIGPAE **as-is** (dezembro/2026), com base nos repositórios `SME-SIGPAE-API` e `SME-SIGPAE-FrontEnd` e na transcrição *PLANO ARQUITETURAL SIGPAE*.
