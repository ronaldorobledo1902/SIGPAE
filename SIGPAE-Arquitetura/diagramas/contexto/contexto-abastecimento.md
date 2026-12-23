# Contexto — Abastecimento (logística)

## Contexto

O módulo chamado de **logística** trata, na prática, do **abastecimento**: o alimento que chega ao armazém e à escola, com a papelada que o edital exige. O primeiro módulo de logística foi abandonado e não faz parte do uso atual.

O fluxo passa por poucas pessoas. A escola quase não opera essas telas, salvo a ocorrência.

---

## Objetivos

- Saber quando, o que e quanto chega
- Guardar ficha técnica, layout de embalagem e documentos
- Registrar o recebimento
- Registrar ocorrência percebida depois da entrega

---

## Escopo

| Módulo | Situação |
| ------ | -------- |
| Pré-recebimento | Em uso; cronograma, ficha técnica, layout, documentos |
| Recebimento | Em evolução; ficha de recebimento |
| Pós-recebimento | Em desenvolvimento; memorando de ocorrência e etapas de pagamento |
| Logística legado | Fora de uso |

### Fora de escopo

- Roteirização de frota
- Cardápio da escola

---

## Sistemas envolvidos

| Sistema | Interação |
|---------|-----------|
| SPA React | Rotas `/logistica/...`, pré-recebimento, recebimento e pós-recebimento |
| API Django | `pre_recebimento`, `recebimento`, `pos_recebimento`, `logistica` |
| PAPA | Confirmação de remessa e SOAP |
| Celery | Avisos de entrega, relatórios e documentos de pagamento |

---

## Considerações

- Recebimento e pós-recebimento **ainda não estão completos**
- DILOG aparece como conjunto de perfis de abastecimento, qualidade, cronograma e diretoria
- Volume de usuários é baixo perto do bloco de alimentação
