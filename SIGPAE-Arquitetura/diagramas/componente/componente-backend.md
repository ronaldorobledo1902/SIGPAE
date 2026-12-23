# Componente: backend do SIGPAE (Sistema de Gestão do Programa de Alimentação Escolar)

O backend segue o desenho Django: URL → ViewSet/View → Serializer → Model, com services e workflows nos fluxos longos.

![Componentes do backend](../assets/DIAGRAMA_COMPONENTE_BACKEND.png)

---

## 1. Visão geral (C3)

HTTP síncrono na borda da API. Trabalho longo vai para Celery. Presença de edição vai para o WebSocket.

---

## 2. Componentes e responsabilidades

### 2.1 Borda

| Componente | Responsabilidade |
|------------|------------------|
| `config/urls.py` | Concatena routers dos apps, Admin, token, Swagger |
| `LoginView` | Autentica fora, exige vínculo, emite JWT |
| `JWTAuthenticationMiddleware` | Preenche `request.user` a partir do header JWT |
| OpenAPI | Schema, Swagger e Redoc |

### 2.2 Domínio

| Componente | Responsabilidade |
|------------|------------------|
| Apps de alimentação | Kit, inclusão, cardápio, lançamento |
| `dieta_especial` | Solicitação, protocolo, cancelamento, relatórios |
| `produto` | Homologação e ciclo do produto |
| `medicao_inicial` | Lançamento, conferência, financeiro |
| `pre_recebimento` / `recebimento` / `pos_recebimento` | Abastecimento |
| `logistica` | Guias, remessa, SOAP PAPA |
| `imr` | Supervisão |
| `perfil` | Usuário, perfil, vínculo |
| `core` | Escola, aluno, lote, DRE, CODAE |
| `paineis_consolidados` | Views SQL por visão |
| `dados_comuns` | Log, notificação, download, solicitação aberta, versão |

### 2.3 Transversal

| Componente | Responsabilidade |
|------------|------------------|
| `fluxo_status.py` | Transições de todos os fluxos principais |
| `permissions.py` | Autorização por visão e módulo |
| `eol_servico` | Cliente EOL/SGP |
| `http_client` | Pool HTTP e circuit breaker |
| Tasks | Sincronização, e-mail, PDF |
| `auditlog` | Trilha de alteração |

---

## 3. Diretrizes para o desenvolvedor

1. **Não colocar regra de autorização só no frontend.**
2. **Não gerar PDF grande na request** quando já existir task; respeitar a fila `pdf`.
3. **Não versionar segredo** de EOL, SGP, CoreSSO ou PAPA.
4. **Não tratar falha de login externo como bug de tela** sem checar a integração.
5. **Health check** `/health` com banco e Redis ainda precisa ser criado; não assumir que o processo vivo significa dependência viva.
6. Task periódica nova precisa de registro no Beat **e** de procedimento para repetir esse registro em cada ambiente.
7. Endpoint novo nasce autenticado; `AllowAny` é exceção justificada.

---

## 4. Relação com ADRs

| ADR | Tema |
|-----|------|
| ADR-001 | Login institucional + JWT |
| ADR-002 | Monolito modular |
| ADR-003 | Celery e fila PDF |
| ADR-004 | Redis |
| ADR-005 | Integrações EOL / SGP / PAPA |
| ADR-007 | WebSocket de solicitação aberta |
| ADR-010 | PostgreSQL único |
