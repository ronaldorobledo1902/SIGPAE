# Visão de Negócio — SIGPAE (Sistema de Gestão do Programa de Alimentação Escolar)

**Produto:** SIGPAE  
**Órgão:** SME (Secretaria Municipal de Educação) de São Paulo  
**Data:** Dezembro/2026  
**Versão:** 1.0  
**Público-alvo:** Product Owner, gestores, stakeholders de negócio e time multidisciplinar  

---

## 1. Propósito deste documento

Consolidar a **visão de negócio** do SIGPAE com base nos README dos repositórios `SME-SIGPAE-API` e `SME-SIGPAE-FrontEnd`, no código desses repositórios e na transcrição da reunião de levantamento arquitetural (*PLANO ARQUITETURAL SIGPAE*).

O SIGPAE **não é portal público**: escola, DRE (Diretoria Regional de Educação), CODAE (Coordenadoria de Alimentação Escolar) e empresas autenticam-se para usar o sistema.

---

## 2. Visão do produto

Para as **unidades educacionais da Rede Municipal de Ensino de São Paulo**, para a **CODAE**, para as **DREs** e para as **empresas** (terceirizadas, fornecedores e distribuidores), o **SIGPAE** é o sistema que permite:

- **solicitar e acompanhar** a alimentação escolar quando o dia foge do cardápio padrão;
- **autorizar dieta especial** de estudantes com necessidade alimentar específica;
- **homologar produtos** conforme as regras de cada edital;
- **medir** o que foi servido no mês, para faturar as empresas;
- **abastecer** armazéns e escolas, com cronograma, ficha técnica, recebimento e ocorrência posterior.

O SIGPAE nasceu para as escolas **terceirizadas**. Com o tempo, a maior parte da rede migrou para esse modelo, e outros tipos de unidade passaram a usar módulos do sistema (dieta especial, produtos, abastecimento).

---

## 3. Problema que resolve

| Situação anterior | Dor | Solução atual |
| ----------------- | --- | ------------- |
| Pedidos de alimentação em papel e planilha | Atraso, retrabalho e pouca rastreabilidade | Solicitações no sistema, com fluxo escola → DRE → CODAE → empresa |
| Dieta especial sem trilha de autorização | Risco de servir alimento inadequado | Solicitação pela escola e autorização pela CODAE |
| Produto servido sem conferência do edital | Descumprimento contratual | Cadastro e homologação de produtos por edital |
| Contagem mensal manual do que foi servido | Faturamento lento e contestável | Medição inicial lançada pela escola e consolidada para pagamento |
| Recebimento de alimento sem registro padronizado | Dificuldade de provar quantidade, estado e ocorrência | Pré-recebimento, ficha de recebimento e memorando de ocorrência |

---

## 4. Objetivos de negócio

1. Apoiar o **Programa de Alimentação Escolar** em todas as escolas da rede.
2. Dar à escola um canal para **solicitar exceções** de alimentação e acompanhar o atendimento.
3. Permitir que DRE e CODAE **autorizem, monitorem e fiscalizem** solicitações, produtos e contratos.
4. Permitir que as empresas **atendam, entreguem e comprovem** o fornecimento.
5. Gerar a base da **medição e do pagamento** do que foi efetivamente servido.
6. Reduzir papel e planilha, mantendo integração com EOL (Escola Online), SGP (Sistema de Gestão Pedagógica) e autenticação institucional.

---

## 5. Personas

| Persona | Necessidade principal |
| ------- | --------------------- |
| **Unidade Educacional** (diretor, assistente de direção, apoio) | Registrar solicitações, lançar medição e acompanhar o que a empresa deve atender |
| **Cogestor / coordenação da DRE** | Gerir as solicitações das escolas da regional |
| **CODAE** (coordenação, nutrição, produto, dieta, DINUTRE, DILOG) | Autorizar, parametrizar, homologar, fiscalizar e consolidar o programa |
| **Empresa terceirizada** | Atender solicitações de alimentação do lote |
| **Fornecedor / distribuidor / armazém** | Entregar alimento, registrar recebimento e tratar ocorrência |
| **Nutricionista / supervisão** | Acompanhar qualidade, manifestação e supervisão |
| **Órgão fiscalizador** | Consultar produto e conformidade |
| **Equipe de produto / desenvolvimento** | Evoluir módulos sem interromper o início do mês (pico de medição) |

**Premissa de acesso:** o cidadão em geral **não** usa o SIGPAE. O login é feito com RF, CPF ou código de operador. A validação da credencial ocorre nos sistemas institucionais (SME Integração / CoreSSO, com fallback no SGP).

---

## 6. Escopo do produto

### 6.1 — Em escopo (capacidade atual, por bloco)

O levantamento divide o sistema em dois blocos: **alimentação** e **logística/abastecimento**.

| Bloco / módulo | Papel de negócio | Situação (dez/2026) |
| -------------- | ---------------- | ------------------- |
| **Gestão de Alimentação** | Exceções do cardápio: inclusão, kit lanche (passeio), suspensão, alteração e inversão de cardápio, lanche emergencial | **Produção**; primeiro módulo do sistema |
| **Dieta Especial** | Solicitação, autorização, cancelamento, protocolo e relatórios | **Produção**; autorização pela CODAE |
| **Gestão de Produtos** | Produtos permitidos por edital, homologação, suspensão, reclamação e análise sensorial | **Produção** |
| **Medição inicial** | Lançamento mensal do que foi servido; base do faturamento | **Produção**; pico de acesso no início do mês |
| **Pré-recebimento** | Cronograma de entrega, ficha técnica, layout de embalagem, documentos de recebimento | **Produção**; melhorias pontuais |
| **Recebimento** | Ficha de recebimento no armazém (quantidade, data, estado do alimento) | **Em evolução**; módulo mais novo |
| **Pós-recebimento** | Memorando de ocorrência após o recebimento; burocracia e pagamento posteriores | **Em desenvolvimento**; ainda incompleto |
| **Supervisão / IMR** | Formulários de supervisão e painéis | Presente no código; menu de supervisão oculto em produção no frontend |
| **Logística legado** | Primeiro módulo de logística | **Abandonado**; fora do uso atual, conforme o levantamento |

### 6.2 — Fora de escopo (por desenho)

- Cadastro do **cardápio padrão** do dia (outro sistema da alimentação; o levantamento citou essa responsabilidade fora do SIGPAE)
- Matrícula e frequência escolar como sistema de origem (domínio do EOL e do SGP)
- Divisão imediata do monolito em microsserviços

### 6.3 — Dependências de dados (visão de negócio)

| Necessidade de negócio | Fonte / ritmo |
| ---------------------- | ------------- |
| Login do usuário | SME Integração / CoreSSO; se não autenticar, fallback no Novo SGP |
| Escolas, alunos, matrículas, servidores | APIs do EOL e do EOL/SGP; tasks Celery atualizam totais e dados de escola |
| Foto do aluno | API do SGP; leitura e envio para manter a foto unificada |
| Dias letivos | Novo SGP |
| Remessa / PAPA | API e SOAP do EOL PAPA (logística) |
| Estrutura interna (lotes, contratos, editais, perfis) | Banco PostgreSQL do SIGPAE |

> **Implicação de negócio:** se o SME Integração falha, o usuário não consegue entrar e a reclamação chega como “não consigo logar”, mesmo com o SIGPAE no ar. A maioria dos bugs relatados no levantamento está ligada a integração, não ao fluxo interno do módulo.

---

## 7. Jornadas do usuário

### Jornada A — Escola solicita uma exceção de alimentação

1. A escola entra no SIGPAE com o perfil da unidade.
2. Abre inclusão de alimentação, kit lanche, suspensão, alteração ou inversão de cardápio.
3. A solicitação segue o fluxo de autorização (DRE e/ou CODAE, conforme o tipo).
4. A empresa terceirizada do lote atende o que foi autorizado.

### Jornada B — Dieta especial

1. A escola registra a solicitação do estudante (intolerância, autismo, alimentação enteral e demais casos).
2. A CODAE analisa e autoriza ou nega.
3. Enquanto alguém da CODAE edita a solicitação, os demais veem que o registro está aberto (presença em tempo real, no estilo de edição compartilhada).

### Jornada C — Medição e faturamento

1. No início do mês, a escola lança quantos lanches e refeições foram servidos em cada dia.
2. Cerca de **1.350 escolas** concentram esse acesso; DRE e CODAE entram no mesmo período.
3. Os lançamentos alimentam relatórios e a base de pagamento das empresas.

### Jornada D — Abastecimento e recebimento

1. A empresa informa cronograma, ficha técnica, layout de embalagem e documentos.
2. A CODAE valida o que o edital exige.
3. No armazém, a ficha de recebimento registra o que chegou.
4. Se o problema só aparece depois (alimento estragado, conteúdo diferente), abre-se o memorando de ocorrência.
5. A escola tem pouca ação nesse fluxo; o trabalho fica entre fornecedor e CODAE.

---

## 8. Roadmap histórico de produto

| Momento | Entrega de negócio |
| ------- | ------------------ |
| **2019** | Início do desenvolvimento; frontend em Create React App |
| **Release 1** | Gestão de Alimentação |
| **Release 2** | Gestão de Produtos e Dieta Especial |
| **Release 3** | CoreSSO |
| **Release 4** | Gestão de nutricionistas |
| **Releases 5 a 7** | Medição inicial (EMEF, depois DRE/CODAE, depois CEI e EMEI) |
| **Release 8** | Cardápio |
| **Release 9** | Supervisão |
| **Produção** | No ar desde cerca de 2021/2022, após cerca de três anos de construção |
| **Migração Vite** | Frontend deixou o Create React App |
| **Fila de PDF** | Worker Celery separado para relatórios grandes |
| **Próximo ciclo** | Evolução dos módulos atuais (IMR / alimentação, recebimento, pós-recebimento e pagamento); POs ainda não fecharam o restante do ano seguinte |

Evolução estratégica declarada na reunião: **manter o monolito modular** enquanto ele atender. Microsserviço só se um pedaço passar a carregar o sistema inteiro.

---

## 9. Stakeholders e governança

| Papel | Responsabilidade típica |
| ----- | ----------------------- |
| Product Owner | Priorização dos módulos de alimentação e abastecimento |
| CODAE | Dona do Programa de Alimentação Escolar |
| DRE | Gestão regional das solicitações das escolas |
| Squad SIGPAE | Backend Django, frontend React, tasks e integrações |
| Infraestrutura | Kubernetes, CPU dos pods, registry |
| Sistemas institucionais | SME Integração, EOL, SGP, PAPA |

Comunidade beneficiada: escolas, DREs, CODAE, empresas contratadas e, de forma indireta, estudantes e famílias.

No levantamento participaram, pelo lado do produto e da operação, Calvin Feitosa Rossinhole (alimentação), Luis Henrique Zimmermann (logística/abastecimento) e Tatiane Pinheiro do Nascimento (produto).

---

## 10. Regras e premissas de negócio relevantes

1. **O SIGPAE trata a exceção**, não o cardápio padrão do dia.
2. **Lote e empresa** definem quem atende a escola. No levantamento: 13 DREs, 14 lotes; 12 DREs com um lote e uma DRE com o lote dividido em dois.
3. **Dieta especial exige autorização da CODAE.**
4. **Produto servível depende do edital.**
5. **Medição inicial é o fechamento do mês** e antecede o pagamento.
6. **Abastecimento é restrito**: poucas pessoas, pouco acesso de escola.
7. **Recebimento e pós-recebimento ainda estão em construção.**
8. **Login depende de sistema externo.**
9. **Foto do aluno é a do SGP**, com envio de volta quando o SIGPAE atualiza.
10. **O monólito modular é a arquitetura vigente.** A reunião concluiu que, neste momento, não há motivo para fatiar o sistema.

---

## 11. Riscos de negócio

| Risco | Impacto | Mitigação sugerida |
| ----- | ------- | ------------------ |
| Indisponibilidade do SME Integração / SGP | Usuário não entra; parece falha do SIGPAE | Tratar como incidente de integração; monitorar o login externo |
| Pico de medição no início do mês | Lentidão com as ~1.350 escolas lançando ao mesmo tempo | Capacidade de CPU já foi o gargalo recente; acompanhar o Kibana nesse período |
| PDF grande na fila errada | Worker padrão perde memória e atrasa o restante | Manter a fila `pdf` isolada e o worker correspondente implantado |
| Tabela com milhões de linhas | Consulta lenta em relatório e listagem | Continuar otimizando query e código, como a equipe já faz |
| Módulos de recebimento incompletos | Pagamento e ocorrência sem trilha completa | Concluir recebimento, pós-recebimento e o fluxo de pagamento |
| Dependência de um único deploy | Falha de um módulo pode afetar o processo inteiro | Observar módulos que crescerem demais antes de extrair serviço |

---

## 12. Critérios de sucesso (negócio)

- Escola registra a exceção de alimentação e acompanha a autorização.
- Dieta especial só segue depois da análise da CODAE.
- Produto homologado respeita o edital.
- Medição do mês fecha e sustenta o faturamento.
- Recebimento e ocorrência ficam registrados.
- Login institucional funciona quando os sistemas de origem estão disponíveis.
- O sistema segue atendendo o pico de início de mês sem queda.

---

*Documento de visão de negócio — SIGPAE — Dezembro/2026.*
