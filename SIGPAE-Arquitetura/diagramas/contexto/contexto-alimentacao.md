# Contexto — Alimentação, dieta, produto e medição

## Contexto

O bloco de **alimentação** cobre a exceção do dia a dia da escola: o que pedir quando o cardápio padrão não se aplica, a dieta do estudante, o produto homologado e a medição do que foi servido.

---

## Objetivos

- Registrar solicitação da escola e conduzir a autorização
- Impedir dieta especial sem análise da CODAE (Coordenadoria de Alimentação Escolar)
- Garantir que o produto respeite o edital
- Fechar o mês para faturar a empresa

---

## Escopo

### Em escopo

- Inclusão de alimentação, kit lanche, suspensão, alteração e inversão de cardápio
- Dieta especial e presença de edição em tempo real
- Homologação, suspensão, reclamação e análise de produto
- Medição inicial, relatórios e base financeira

### Fora de escopo

- Cardápio padrão
- Recebimento de alimento no armazém (ver [contexto-abastecimento.md](./contexto-abastecimento.md))

---

## Sistemas envolvidos

| Sistema | Interação |
|---------|-----------|
| SPA React | Telas por persona (`escola`, `dre`, `codae`, `terceirizada`, nutrição) |
| API Django | Apps `kit_lanche`, `inclusao_alimentacao`, `cardapio`, `dieta_especial`, `produto`, `medicao_inicial` |
| WebSocket | Presença na edição de solicitação de dieta |
| Celery | Relatórios, cancelamentos automáticos, solicitação de medição do mês |
| EOL / SGP | Aluno, escola e foto usados na dieta e nos relatórios |

---

## Considerações

- O pico de acesso é o **início do mês**, com cerca de 1.350 escolas lançando medição
- Lotes: 13 DREs e 14 lotes, no retrato do levantamento
- Menu de gestão de alimentação ainda tem filtro por DRE/empresa em produção (`exibirGA`)
