# ADR-005 — Integrações com EOL, SGP, CoreSSO e PAPA

| Campo            | Valor |
| ---------------- | ----- |
| **Status**       | Accepted (as-is) |
| **Data**         | 2026-12-22 |
| **Decisores**    | Equipe SIGPAE |
| **Sistema**      | SIGPAE API |
| **Relacionadas** | ADR-001 |

---

## Contexto

Escola, aluno, servidor e credencial nascem fora do SIGPAE. A logística também confirma remessa no PAPA. O levantamento registrou que a maior parte das reclamações de “não consigo logar” vem dessa fronteira.

## Decisão

1. Consumir APIs HTTP do CoreSSO, EOL, EOL/SGP e Novo SGP.
2. Usar o Novo SGP também para dias letivos e foto do aluno, com envio da foto de volta.
3. Integrar PAPA por API e por SOAP de solicitação de remessa.
4. Fazer chamadas pelo cliente HTTP do SME Sidecar, com circuit breaker.
5. Atualizar base escolar por tasks Celery, além das consultas pontuais.

## Consequências

### Positivas

- SIGPAE não duplica o cadastro oficial
- Foto do estudante permanece a do SGP

### Negativas

- Disponibilidade do login depende de terceiro
- Timeout externo segura a request de login
- Contrato de cada API precisa acompanhar mudança do EOL/SGP

## Alternativas consideradas

| Alternativa | Motivo |
| ----------- | ------ |
| Copiar base EOL por arquivo/SSIS dentro destes repositórios | Não é o desenho encontrado; a integração vigente é API |
| Frontend chamar EOL direto | Quebraria o controle de token de serviço |

## Referências

- `src/dados_comuns/constants.py`
- `src/eol_servico/`
- `src/core/services.py`
- `src/logistica/api/soup/`
- `documento_arquitetural_integracoes.md`
