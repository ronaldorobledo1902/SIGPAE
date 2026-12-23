# ADR-006 — CI/CD Jenkins e GitHub Actions

| Campo            | Valor |
| ---------------- | ----- |
| **Status**       | Accepted (as-is) |
| **Data**         | 2026-12-22 |
| **Decisores**    | DevOps SME / equipe SIGPAE |
| **Sistema**      | SIGPAE API e FrontEnd |
| **Relacionadas** | ADR-008 |

---

## Contexto

Os dois repositórios precisam de imagem no registry interno e de deploy em namespace Kubernetes. Há Jenkinsfile e workflows GitHub Actions nos dois lados.

## Decisão (as-is)

```text
Push Git → Jenkins e/ou GitHub Actions
         → Docker build/push em registry.sme.prefeitura.sp.gov.br
         → kubectl rollout restart
         → Telegram (Jenkins)
```

- API: imagem `{branch}/sme-sigpae-api`; restart de backend, beat, celery e frontend
- Front: imagem `{branch}/sigpae-frontend`; restart do frontend
- `development` → `sme-sigpae-dev`
- `homolog` → `sme-sigpae-hom`
- `master`/`main` → `sme-sigpae`, com aprovação manual no Jenkins
- `homolog`/`release` também reiniciam `sme-sigpae-treino`
- Sonar roda no Jenkins quando a branch é `homolog`

## Consequências

### Positivas

- Deploy repetível nos ambientes SME
- Produção não sobe sem aprovação

### Negativas

- Duas esteiras (Jenkins e GitHub Actions) para o mesmo deploy
- Testes não fazem parte do job de deploy
- Jenkins da API não declara restart de worker PDF nem do processo WebSocket
- Nomes de branch ainda misturam `development`, `release` e `homolog`

## Alternativas consideradas

| Alternativa | Status |
| ----------- | ------ |
| GitOps (Argo CD / Flux) | Não adotado |
| Uma única esteira | Ainda não; as duas estão versionadas |

## Referências

- `SME-SIGPAE-API/Jenkinsfile`
- `SME-SIGPAE-FrontEnd/Jenkinsfile`
- `.github/workflows/` dos dois repositórios
