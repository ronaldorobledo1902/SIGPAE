# Integrações institucionais — SIGPAE (Sistema de Gestão do Programa de Alimentação Escolar)

**Sistema:** SIGPAE  
**Data:** Dezembro/2026  
**Versão:** 1.0

## 1. Visão geral

O SIGPAE **não é origem** do login nem do cadastro escolar. A API consulta sistemas da SME (Secretaria Municipal de Educação) em tempo de request e em tasks Celery. Os clientes HTTP saem pelo SME Sidecar SDK (`httpx`), com pool e circuit breaker.

## 2. Mapa de integrações

| Sistema | Direção | Uso no SIGPAE |
| ------- | ------- | ------------- |
| **SME Integração / CoreSSO** | SIGPAE → autenticação | Login; cadastro e perfil de usuário |
| **Novo SGP (Sistema de Gestão Pedagógica)** | SIGPAE ↔ SGP | Fallback de login; token de serviço; dias letivos; foto do aluno |
| **EOL (Escola Online) / SGP** | SIGPAE → EOL | Matrícula, dados de servidor, alunos da unidade, usuário/e-mail/senha/perfil CoreSSO |
| **EOL** | SIGPAE → EOL | Totais de alunos, DREs, escola/turma/aluno |
| **EOL PAPA** | SIGPAE ↔ PAPA | Confirmação de envio/cancelamento; SOAP de solicitação de remessa |
| **GitHub** | SIGPAE → GitHub | Task `atualiza_versao_sistema` lê a última release |
| **E-mail** | SIGPAE → SMTP configurável | Notificação e falha de task |
| **CES** | Front → CES | Pesquisa de satisfação; o front intercepta `fetch` |

## 3. Fluxo de login

![Fluxo de autenticação do SIGPAE](../diagramas/assets/SIGPAE-Fluxo-Autenticacao-C4.png)

Regras observadas em `src/perfil/api/login.py`:

1. `LoginView` é `AllowAny`.
2. Servidor com login de 7 caracteres pode ter vínculo/cargo sincronizado; alguns cargos de diretor são criados no login.
3. Sem vínculo ativo, o acesso é negado.
4. A senha informada é regravada no usuário local (`set_password`) depois do sucesso externo.
5. A resposta devolve JWT também nos campos `token` e `refresh`, além do par SimpleJWT.

O frontend **não** redireciona para uma tela SSO. CoreSSO aparece de novo no cadastro (`/cadastro-com-coresso/`) e na carga de usuários por planilha.

## 4. Dados escolares e foto

| Dado | Caminho |
| ---- | ------- |
| Totais e cadastro de escola/aluno | Tasks em `src/core/tasks.py` (`atualiza_dados_escolas`, `atualiza_alunos_escolas`, `atualiza_total_alunos_escolas`); falha de alunos dispara e-mail |
| Consulta pontual | Endpoints em `src/eol_servico/urls.py` (`dados-usuario-eol-completo`, `dados-servidor-eol`, `dados-alunos-eol`) |
| Foto | `GET/POST/DELETE` no Novo SGP em `/v1/estudante/{codigo}/foto`; o levantamento descreveu a foto como unificada com o SGP |

Timeouts das chamadas externas observados na análise ficam na faixa de 10 a 120 segundos. Enquanto a integração não responde, o login ou a sincronização espera.

## 5. PAPA e logística

A logística usa a API PAPA para confirmar envio e cancelamento, e expõe um **servidor SOAP** (`webserver/solicitacao-remessa/`) para solicitação de remessa. O WSDL está entre os pontos `AllowAny`. O upload SOAP admite conteúdo maior (até 50 MB quando `API_URL` está definido).

## 6. O que a integração não faz

- Não há carga SSIS dentro destes dois repositórios.
- Não há leitura direta do banco do EOL; o acesso é por API.
- O frontend não chama EOL nem SGP; só a API SIGPAE e serviços auxiliares (CES, CEP).

## 7. Riscos

| Risco | Efeito |
| ----- | ------ |
| SME Integração fora do ar | Login falha; o chamado chega como defeito do SIGPAE |
| Token ou URL de integração ausente | Settings/constants exigem várias variáveis sem default |
| Circuit breaker aberto | Tasks de atualização EOL falham até o circuito fechar |
| Foto divergente | SGP e SIGPAE mostram imagens diferentes se o envio falhar |
| SOAP PAPA exposto | Superfície extra, com autenticação própria por token DRF |

---

*Integrações — SIGPAE — Dezembro/2026.*
