# AGENTS.md — Desafio TJSC

Este arquivo estende as regras globais em `~/.claude/AGENTS.md` (máquina do André). Ele só acrescenta o que é
deste projeto e lista onde difere das regras globais. O que não estiver aqui segue o arquivo global.

## Projeto

- **O que é:** desafio técnico do TJSC (processo seletivo): um chat de IA em português que responde perguntas
  sobre `desafio.sqlite` (processos judiciais sintéticos), consultando o banco de forma autônoma, citando os
  dados usados e declarando quando não há dado. O edital está em `desafio_tecnico_detalhes.pdf`.
- **Fontes da verdade, nesta ordem:** `docs/plan.md` (análise completa e arquitetura decidida; **leia antes de
  qualquer trabalho de implementação**) → `DECISOES.md` (decisões `Dnn` em linha do tempo) → épicos em
  `project/epicos/` → código. Termos técnicos em `docs/glossario.md`.
- **Repositório:** `andrepiacentini/desafio-tjsc` (privado). **Board:** não há GitHub Project; o planejamento é
  `project/ROADMAP.md` + um arquivo por épico em `project/epicos/`, tarefas `T<épico>.<n>`.

## Diferenças em relação às regras globais

- **Idioma:** identificadores do código em inglês; **comentários, docstrings, prompts, logs legíveis, docs,
  mensagens de commit, PRs e respostas do agente em português.** O `DECISOES.md`, os épicos e o glossário são
  escritos em linguagem simples.
- **Code freeze da `main` (desde 30/09/2026, D88).** A `main` é a versão entregue à banca e está congelada até
  segunda ordem do autor. Todo trabalho novo usa a **`develop`** no lugar da `main` nas regras abaixo. Nenhum
  PR é aberto para a `main`, nem de épico, enquanto o autor não liberar explicitamente. `hotfix/` só com pedido
  explícito do autor. Não há "suba para prod".
- **Branches de épico.** O trabalho de um épico acontece em `epic/e<nn>-<slug-do-epico>`; cada tarefa em uma
  branch criada **a partir da branch do épico** (não da base): `<tipo>/t<épico>.<n>-<slug-da-tarefa>`
  (ex.: `feat/t3.2-list-parties`). Detalhes em [Fluxo de branches](#fluxo-de-branches).
- **Prefixo extra `enh/`** para melhoria de algo que já funciona (desempenho, texto de resposta, prompt).
- **Sem issue no GitHub como pré-requisito:** a tarefa é a `T<épico>.<n>` do arquivo do épico. Ao concluir,
  marque `[x]` no épico e atualize a situação no `ROADMAP.md`.
- **Registro de decisões:** `DECISOES.md` (não `docs/adr/`), por dia (`## DD/MM/AAAA`), entradas `Dnn` com
  **Decisão / Por quê / Descartado**; todo termo técnico leva link para uma âncora de `docs/glossario.md` (criar
  a âncora se não existir). É entregável obrigatório: registre cada decisão relevante **e cada erro do
  assistente de IA** no momento em que acontecer, não no fim.
- **Spec:** `docs/plan.md` + épicos (campos Objetivo, Passos, Pronto quando, Depende de), não
  `docs/specs/NNN-slug/`.

## Stack

- Python 3.12 pinado com `uv` (o Python do sistema é 3.14). Pydantic AI (agente com ferramentas tipadas sobre
  SQL), SQLite somente leitura, Chainlit (UI web), CLI no terminal.
- LLM só por variável de ambiente (`LLM_MODEL` no `.env`): `ollama:qwen3:4b-instruct-2507-q4_K_M` local
  (padrão, D25), `google:gemini-3.8-flash` na nuvem (gratuito, modelo da demonstração) ou `anthropic:...` (com
  crédito). `LLM_MODEL_OPTIONS` lista os modelos do seletor da UI; `LLM_THINKING` ajusta o raciocínio.
  **O código não pode ter branch por provedor.**
- CI: workflow `tests` (`.github/workflows/tests.yml`) em todo PR e push na `main`; os testes não usam IA.

## Comandos

| Tarefa | Comando |
| --- | --- |
| Setup | `uv sync`, `ollama pull qwen3:4b-instruct-2507-q4_K_M`, `cp .env.example .env` |
| Chat no terminal | `uv run case-assistant` |
| UI web | `uv run chainlit run app.py -w` (abre em `http://localhost:8000`) |
| Testes (todos / um) | `uv run pytest` / `uv run pytest tests/test_tools.py -k "without_documents"` |
| Bateria de avaliação (modelo real) | `uv run case-assistant-eval` (`tests/golden.yaml`; placares em `docs/avaliacao/`) |
| Um caso, outro modelo | `LLM_THINKING=low uv run case-assistant-eval --model google:gemini-3.8-flash --case troca-de-processo --output respostas.json` |
| Antes de abrir PR | `uv run pytest` |

## Arquitetura

**Agente com ferramentas tipadas sobre SQL (Pydantic AI). Não é RAG vetorial.** As perguntas do edital são
ancoradas em número de processo (chave exata) e um processo inteiro cabe no contexto de um modelo de 4B;
embeddings/Qdrant foram avaliados e descartados (`plan.md` §3). Não reintroduza chunking, banco vetorial ou
LlamaIndex/LangChain. Estrutura do código em `plan.md` §6 (`src/case_assistant/`, `tests/`, `app.py`).

- **Camadas:** acesso a dados (SQLite) → domínio/ferramentas → agente → apresentação (CLI e Chainlit). A
  apresentação nunca faz SQL e o acesso a dados nunca conhece o agente. O agente não conhece o provedor de LLM;
  as ferramentas recebem a conexão, não a abrem.
- **Monólito modular:** um único pacote Python com módulos coesos; sem serviços separados, filas ou APIs
  internas. Aplicado na proporção do projeto (desafio com prazo, notebook de 8 GB).
- **DDD leve:** estrutura e nomes seguem o domínio jurídico; regras do domínio ficam no domínio, não na UI nem no
  prompt.
- **DRY nas regras de negócio:** normalização de `situacao`, cruzamento dos três sinais de julgamento e
  formatação da citação de fonte moram cada uma num único lugar.
- **Erros:** a conversão de erro em observação para o modelo acontece em um só lugar, na fronteira da
  ferramenta.
- **Observabilidade:** cada chamada de ferramenta loga nome, argumentos, duração e número de linhas devolvidas.
- **TDD** nas ferramentas e regras de domínio: cada armadilha do banco (abaixo) ganha um teste antes do código
  que a trata.

## Regras de domínio

- **Banco é somente leitura.** Abrir sempre com `file:desafio.sqlite?mode=ro`. Índices FTS5 e views auxiliares
  vão em `TEMP`, nunca no arquivo. `desafio.sqlite` não é modificado nem commitado com alterações.
- **Metadados primeiro, texto sob demanda.** Ferramentas de listagem devolvem ids/tipos/datas, nunca
  `documento.texto`; só `ler_documento(id)` devolve texto. É o que faz o agente caber em 8 GB de RAM com
  `qwen3:4b`.
- **`run_sql` (conceitual: `consultar_sql`) é válvula de escape, não caminho principal.** Três camadas de
  leitura (D39): validação do texto (só `SELECT`/`WITH`, um comando, sem palavras de escrita/administração),
  autorizador do SQLite durante a consulta e conexão `mode=ro`; `LIMIT` forçado; timeout. Erros do SQLite voltam
  ao modelo como observação, com teto de tentativas.
- **Toda resposta cita a fonte** (`documento.id` + tipo + data, ou a movimentação). A UI (Chainlit) exibe cada
  tool call como passo: a fundamentação tem que ser visível.
- **`processo_em_foco`** é estado explícito da sessão, injetado no system prompt a cada turno; ferramentas o
  usam quando a pergunta não traz número.
- **Minuta de sentença** sempre abre com "PROPOSTA DE MINUTA — texto não proferido" e é recusada se não houver
  petição inicial e contestação.

### Nomes (tradução fixa)

- O schema do `desafio.sqlite` é dado externo: tabelas e colunas (`processo`, `data_sentenca`, …) mantêm o nome
  original dentro do SQL; a tradução acontece na fronteira, com alias (`SELECT data_sentenca AS sentence_date`)
  ou no mapeamento para o modelo (`Case.sentence_date`). Objetos que o projeto cria (tabelas e views em `TEMP`,
  índices FTS5, aliases) são em inglês, assim como os nomes das ferramentas do agente.
- Uma tradução por termo: processo → `case`, movimentação → `movement`, parte → `party`, magistrado → `judge`,
  unidade → `court_unit`, sentença → `sentence`, minuta → `draft`. Termo novo: escolha a tradução uma vez e
  reutilize.
- Nomes em português citados aqui, no `plan.md` e nos épicos (`ler_documento`, `consultar_sql`,
  `processo_em_foco`) são conceituais; na implementação recebem o equivalente em inglês.
- Constantes nomeadas, ex.: `JUDGMENT_MOVEMENT_CODES = (9219, 9220, 9221)`.

### O banco é adversarial por design

Os números abaixo custaram uma sessão de profiling; não os re-derive, use-os para escrever tools e testes.
Detalhes em `plan.md` §2.

- 7 tabelas: `processo` (10.000) no centro; `documento` (25.582, texto íntegro ~21 MB), `movimentacao`
  (134.046), `processo_parte`/`parte`, `magistrado`, `unidade`. Datas são texto ISO `YYYY-MM-DD`.
- **63% dos processos (6.309) não têm documento nenhum.** Resumo só por movimentações; minuta impossível.
- `situacao` tem casing misto (`Julgado`/`JULGADO`/`julgado`): sempre `LOWER()`.
- Situação de julgamento nunca vem de um sinal só: cruzar `data_sentenca`, movimentação `9219/9220/9221` e
  documento tipo `Sentença` **ou** `Sentença Homologatória de Acordo` (os números abaixo só batem contando os
  dois tipos). Há 4.426 processos com `data_sentenca` sem documento de sentença e 37 no sentido inverso.
- `magistrado_id` NULL em 1.044 processos; 2.022 processos têm juiz `aposentado`/`removido`; 1.024 têm
  `processo.comarca ≠ unidade.comarca`, mas todas são a **mesma comarca grafada de outro jeito** (espaço
  sobrando, sem acento, caixa diferente ou abreviação como `S. José`), nenhuma é outra cidade (D34). Reportar,
  nunca inferir ou "corrigir".
- 402 movimentações órfãs (processo inexistente): só aparecem sem JOIN.
- 643 nomes de parte homônimos com CPF diferente: pedir desambiguação. No sentido inverso, 332 CPFs/CNPJs
  aparecem com mais de um nome (erros de digitação como "Mendes"/"Mendez", mas também empresas diferentes com o
  mesmo CNPJ): a pessoa é o documento, e a divergência é reportada (D38).
- `parte.tipo` (autor/réu) é do cadastro da pessoa, não do processo: contradiz `processo_parte.polo` em 1.633
  vínculos. O papel no processo é sempre o `polo` (D35). 99 vínculos repetem a mesma parte no mesmo polo.
- **Advogados não têm tabela.** Estão em `documento.autor` ("Dr. X — OAB/SC 99.170") e no texto. Em 309
  documentos a OAB cadastrada não aparece nas assinaturas do texto; a petição de acordo é assinada pelos
  advogados dos dois lados (não comparar só com a última OAB); em 8 processos a mesma OAB assina peças dos dois
  lados. Lado do advogado: D37.
- Casos de referência: **3161** (`0000007-79.2023.8.99.9014`, 19 docs, sentença parcialmente procedente, juiz
  aposentado) e **1** (`0000001-43.2021.8.99.9014`, zero docs, `julgado` minúsculo).

## Fluxo de branches

Base enquanto durar o code freeze: **`develop`** (onde abaixo se lê "base").

1. **Primeira tarefa de um épico:** crie a branch do épico a partir da base atualizada:
   `epic/e<nn>-<slug-do-epico>` (ex.: `epic/e03-query-tools`).
2. **Toda tarefa:** branch nova **a partir da branch do épico**: `<tipo>/t<épico>.<n>-<slug-da-tarefa>`.
3. **Antes de criar:** `git fetch` e verifique se a branch do épico já existe, localmente ou em `origin`. Se
   existir, parta dela atualizada, sem recriá-la.
4. **Fechamento:** tarefa concluída volta para a branch do épico por PR; épico concluído (todas as tarefas
   `[x]`) volta para a base. Trabalho fora de épico (ex.: documentação de planejamento) parte da base com o
   prefixo adequado (`docs/`, `chore/`) e volta para ela.
5. **CI obrigatória na prática:** o plano do GitHub não permite bloquear o merge (repositório privado sem Pro),
   então a regra é do fluxo: **merge só com o check `tests` verde**.
6. **Depois do merge:** segue o comando "merged" do global. Branch `epic/` só é apagada quando o épico for
   mergeado na base.

**"suba para o repo":** além do fluxo global, o PR vai para a base certa: a branch do épico para uma tarefa; a
`develop` para um épico ou trabalho fora de épico (a `main` só com ordem do autor). Mensagem de commit em
português.

| Prefixo | Uso |
|---|---|
| `epic/` | branch do épico, base das tarefas dele |
| `feat/` | funcionalidade nova |
| `enh/` | melhoria de algo que já funciona (desempenho, texto de resposta, prompt) |
| `fix/` | correção de defeito encontrado durante o desenvolvimento |
| `hotfix/` | correção urgente de algo já na `main`: parte da `main`, volta para a `main` e para a branch do épico em andamento (só com pedido explícito) |
| `refactor/` | reorganização sem mudar comportamento |
| `test/` | só testes ou casos da bateria de avaliação |
| `docs/` | só documentação (`DECISOES.md`, `docs/`, `project/`) |
| `chore/` | configuração e manutenção (dependências, `.gitignore`, ferramentas) |

## Ambientes e deploy

| Ambiente | Branch | URL | Como sobe |
| --- | --- | --- | --- |
| Local | `develop` | `http://localhost:8000` (Chainlit) | `uv run chainlit run app.py -w` |
| Entregue à banca | `main` (congelada) | — | sem deploy declarado; instalação local pelo README |

## Board

Não há GitHub Project. Situação das tarefas em `project/epicos/E<nn>-*.md` (`[ ]` a fazer, `[~]` em andamento,
`[x]` concluída, `[-]` cancelada, explicar no `DECISOES.md`) e dos épicos em `project/ROADMAP.md`.

## Armadilhas

- Ambiente do autor: MacBook M1 com 8 GB (orçamento de memória em `plan.md` §5), Ollama já instalado. Priorize
  latência e respostas compactas das ferramentas sobre elegância.
- Com o modelo local, ajuste o Ollama uma vez (janela de contexto de 16 mil tokens e cache comprimido), conforme
  o README; sem isso o resumo de um processo com peças lidas passa da janela padrão e o Ollama recusa o pedido.
