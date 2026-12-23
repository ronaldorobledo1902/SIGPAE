# ADR-002 — Monolito modular

| Campo            | Valor |
| ---------------- | ----- |
| **Status**       | Accepted (as-is) |
| **Data**         | 2026-12-22 |
| **Decisores**    | Arquitetura / equipe SIGPAE — reunião de levantamento |
| **Sistema**      | SIGPAE |
| **Relacionadas** | ADR-003, ADR-010 |

---

## Contexto

O SIGPAE nasceu monolito e assim permanece. Há um repositório de backend e um de frontend. Os módulos (alimentação, dieta, produto, medição, abastecimento) são apps e rotas dentro do mesmo deploy.

Na reunião, a arquitetura perguntou se o volume justificava microsserviços. A conclusão foi que o sistema modular atende, que os incidentes de performance até aqui foram resolvidos com CPU, código ou query, e que a divisão fica para quando um pedaço passar a prejudicar o conjunto.

## Decisão

1. Manter o **monolito modular** como arquitetura vigente.
2. Continuar separando domínio por app Django e por rota de frontend.
3. Isolar apenas o processamento pesado já identificado (fila de PDF), sem fatiar o domínio em serviços.
4. Reavaliar extração de microsserviço se um módulo passar a concentrar carga e degradar o restante.

## Consequências

### Positivas

- Um deploy, um banco, uma esteira
- Transação e fluxo escola → DRE → CODAE → empresa permanecem locais
- A equipe não assume o custo de rede, contrato e observabilidade de vários serviços

### Negativas

- Escala é do processo inteiro, não de um módulo
- Falha de memória, migration ou deploy afeta todos os módulos
- Fronteiras de domínio dependem de disciplina; `fluxo_status.py` já concentra muitos fluxos

## Alternativas consideradas

| Alternativa | Motivo |
| ----------- | ------ |
| Microsserviço por módulo agora | Volume atual não justificou; a reunião adiou |
| Extrair só medição ou PDF como serviço | PDF já foi isolado por fila/worker, sem novo serviço de negócio |

## Referências

- Transcrição *PLANO ARQUITETURAL SIGPAE* (monolito; Celery; crescimento futuro)
- `SME-SIGPAE-API/config/settings/base.py` (`LOCAL_APPS`)
- `documento_arquitetural_sistema.md`
