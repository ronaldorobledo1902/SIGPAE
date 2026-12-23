# Contexto Geral do Sistema — SIGPAE (Sistema de Gestão do Programa de Alimentação Escolar)

O **SIGPAE** é o sistema da SME (Secretaria Municipal de Educação) de São Paulo para o Programa de Alimentação Escolar: exceções de alimentação, dieta especial, produtos, medição e abastecimento.

A arquitetura **as-is** é um monolito modular: SPA (Single Page Application) React e API (Application Programming Interface) Django em Kubernetes. Login e cadastro escolar vêm de sistemas institucionais.

**Premissa de negócio:** não é portal público. Escola, DRE (Diretoria Regional de Educação), CODAE (Coordenadoria de Alimentação Escolar) e empresas autenticam-se. Não há BFF (Backend for Frontend): o frontend fala direto com a API.

![Diagrama de contexto](<../assets/DIAGRAMA DE CONTEXTO.png>)

Para detalhamento das interações:

```{toctree}
:maxdepth: 1
:caption: Contextos

contexto-alimentacao
contexto-abastecimento
contexto-dados
```

---

## Atores e sistemas

| Elemento | Tipo | Papel |
|----------|------|-------|
| **Unidade Educacional** | Person | Solicita alimentação, dieta e lança medição |
| **DRE** | Person | Acompanha e trata solicitações das escolas da regional |
| **CODAE** | Person | Autoriza, homologa, parametriza e consolida |
| **Empresa** | Person | Atende solicitação, entrega e registra recebimento |
| **SPA React** | Container | Interface por perfil |
| **API Django** | Container | Regras, persistência e integrações |
| **Workers Celery** | Container | Tasks periódicas e PDF |
| **PostgreSQL** | Container | Banco único |
| **Redis** | Container | Cache, fila e WebSocket |
| **CoreSSO / SME Integração** | Software System externo | Login |
| **EOL / SGP** | Software System externo | Escola, aluno, servidor, foto, dias letivos |
| **PAPA** | Software System externo | Remessa da logística |

---

## O que não faz parte deste contexto

- Cardápio padrão do dia, mantido fora do SIGPAE
- Matrícula como sistema de origem (EOL / SGP)
- Portal de transparência para o cidadão
