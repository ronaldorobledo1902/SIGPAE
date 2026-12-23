# Contexto — Dados, login e integrações

## Contexto

- Autenticar o usuário na fonte institucional
- Manter escola, aluno e matrícula alinhados ao EOL (Escola Online)
- Reusar a foto do SGP (Sistema de Gestão Pedagógica)
- Guardar no PostgreSQL só o que é do Programa de Alimentação Escolar

---

## Escopo

| Fluxo | Ritmo | Origem | Destino |
| ----- | ----- | ------ | ------- |
| **Login** | A cada acesso | CoreSSO; fallback SGP | JWT no frontend |
| **Sincronização escolar** | Tasks Celery (diárias e outras periodicidades) | APIs EOL / SGP | Tabelas `core` |
| **Foto do aluno** | Sob demanda | Novo SGP | Tela do SIGPAE e envio de volta |
| **Dado de negócio** | Online | Usuário | PostgreSQL do SIGPAE |
| **PDF / relatório** | Fila `pdf` | PostgreSQL | Central de Downloads |

### Fora de escopo deste contexto

- Carga SSIS (não aparece nestes repositórios)
- O frontend chamar EOL ou SGP diretamente

---

## Fluxo resumido

Detalhamento: [documento_arquitetural_integracoes.md](../../visao-arquitetural/documento_arquitetural_integracoes.md).

---

## Riscos de negócio

| Risco | Impacto |
|-------|---------|
| CoreSSO indisponível | Ninguém entra |
| Task de aluno falha | Dieta, medição e relatório usam base desatualizada |
| Foto não enviada ao SGP | Cadastro do estudante fica diferente entre sistemas |
| Redis fora | Login continua, mas fila, cache e presença param |

---

## Resultado esperado

Depois de um login bem-sucedido, o usuário vê só o que o perfil e o vínculo permitem. A estrutura escolar reflete a última sincronização com o EOL, não uma consulta ao vivo em cada tela.
