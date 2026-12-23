# ADR-001 — Autenticação: login institucional e JWT (JSON Web Token)

| Campo            | Valor |
| ---------------- | ----- |
| **Status**       | Accepted (as-is) |
| **Data**         | 2026-12-22 |
| **Decisores**    | Equipe SIGPAE / Levantamento arquitetural |
| **Sistema**      | SIGPAE |
| **Relacionadas** | ADR-005, ADR-009 |

---

## Contexto

O SIGPAE não é portal público. Escola, DRE (Diretoria Regional de Educação), CODAE (Coordenadoria de Alimentação Escolar) e empresas entram com RF (Registro Funcional), CPF ou código de operador. A senha institucional não é a origem local do cadastro.

## Decisão

1. O frontend envia usuário e senha para `POST /login/`.
2. A API valida primeiro no CoreSSO / SME Integração. Se a resposta não trouxer login, tenta o Novo SGP e o EOL/SGP.
3. O usuário precisa estar ativo e ter vínculo ativo.
4. A API emite JWT access e refresh (SimpleJWT, header `JWT`).
5. O frontend guarda os tokens em `localStorage` e envia `Authorization: JWT <token>`.
6. Perfis e vínculos (`ESCOLA`, `DRE`, `CODAE`, `EMPRESA`) autorizam a API. O menu do frontend só reflete esse perfil.

## Consequências

### Positivas

- Uma tela de login para todos os perfis
- A senha continua nos sistemas institucionais
- A API pode autorizar por vínculo, não só por “estar logado”

### Negativas

- Queda do CoreSSO ou do SGP impede o acesso
- Access e refresh valem **100 horas**
- Token no `localStorage` fica exposto a XSS
- O login regrava a senha no usuário local
- Não há blacklist de refresh configurada

## Alternativas consideradas

| Alternativa | Motivo de não adoção (histórico / atual) |
| ----------- | ---------------------------------------- |
| Redirect SSO completo no browser | O fluxo vigente é login na própria tela, com validação servidor a servidor |
| Sessão Django como mecanismo principal da SPA | A SPA usa JWT |
| Senha só no banco do SIGPAE | O levantamento e o código tratam o login como integração |

## Referências

- `SME-SIGPAE-API/src/perfil/api/login.py`
- `SME-SIGPAE-API/src/perfil/services/autenticacao_service.py`
- `SME-SIGPAE-API/config/settings/base.py` (`SIMPLE_JWT`)
- `SME-SIGPAE-FrontEnd/src/services/auth.jsx`
- `documento_arquitetural_integracoes.md`
