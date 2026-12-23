# ADR-008 — Unificar branches de esteira

| Campo | Valor |
|-------|-------|
| **Status** | Proposed |
| **Data** | 2026-12-22 |
| **Decisores** | Arquitetura / DevOps / equipe SIGPAE — *aguardando aceite* |
| **Sistema** | `SME-SIGPAE-API` e `SME-SIGPAE-FrontEnd` |
| **Relacionadas** | ADR-006 |

---

## Contexto

Os Jenkinsfiles aceitam `development`, `release`, `homolog`, `master` e `main`. O namespace de homologação está amarrado a `homolog`, mas `release` ainda dispara build, deploy e o ambiente de treinamento. GitHub Actions da API inclui `homolog-r2`; o `when` do Jenkins não inclui essa branch no build. Não há `test`.

## Decisão (proposta)

1. Eleger um trio único para os dois repositórios. O desenho já parcialmente implantado é **`development` → `homolog` → `master`**.
2. Ajustar Jenkins e GitHub Actions para o mesmo conjunto, inclusive `homolog-r2` se esse ambiente continuar existindo.
3. Tratar `release` e `main` como alias temporários, com data para desligar.
4. Incluir testes no pipeline que promove para `homolog` e `master`.

## Consequências

### Positivas

- Um vocabulário entre desenvolvimento, homologação e produção
- Menos deploy disparado por branch antiga

### Negativas

- Jobs e hábitos atuais usam `release`
- Troca sem janela pode publicar no namespace errado

## Alternativas consideradas

| Alternativa | Motivo |
|-------------|--------|
| Adotar `test` / `homolog` / `master` | Possível padrão de outros sistemas da casa; o SIGPAE hoje opera com `development`, não com `test` |
| Manter `release` e `homolog` juntos | Preserva o as-is e a ambiguidade |

## Referências

- Jenkinsfiles dos dois repositórios
- `.github/workflows/ci-cd.yml` e `CI-CD.yml`
- `documento_arquitetural_sistema.md` — seção 3.7
