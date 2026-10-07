# Guia de Git para o grupo (GitHub Desktop)

Este guia é para quem nunca usou Git. Segue-o por ordem na primeira vez e depois usa a secção 12 como cola.

- **Repositório:** https://github.com/trfialho/g19-ml2627
- **Grupo:** 19
- **Canal do grupo:** WhatsApp

Legenda: ☐ = passo a fazer · ✅ = faz · ❌ = nunca faças · ⚠️ = pode apagar trabalho, **pergunta ao grupo antes**.

---

## Glossário rápido

| Termo | O que quer dizer |
|---|---|
| repository | A pasta do projeto com todo o histórico de alterações. |
| clone | Copiar o repository do GitHub para o teu computador (uma só vez). |
| commit | Uma "fotografia" guardada das tuas alterações, com uma mensagem. |
| push | Enviar os teus commits para o GitHub. |
| pull | Trazer para o teu computador os commits novos do GitHub. |
| fetch | Ver se há novidades no GitHub, sem alterar os teus ficheiros. |
| branch | Uma linha de trabalho própria, isolada do `main`. |
| main | A branch principal, que tem sempre a versão boa e a correr. |
| merge | Juntar o trabalho de uma branch noutra. |
| pull request (PR) | Pedido para juntar a tua branch ao `main`, com revisão de outro membro. |
| conflict | Duas pessoas alteraram o mesmo sítio e o Git não sabe qual escolher. |
| working tree | Os ficheiros que tens agora na pasta. |
| environment | O conjunto de pacotes Python do projeto (igual para todos). |
| kernel | O motor Python que corre o notebook. |

---

## 1. Regras de ouro

1. ❌ Nunca trabalhes diretamente no `main`; cria sempre a tua branch.
2. ❌ Nunca faças commit de dados (`train.csv`, `test.csv`, `clientes.csv`, etc.), tokens, passwords, `kaggle.json` ou `.env`.
3. ❌ Nunca uses "Force push" nem "Discard changes" sem perguntar ao grupo.
4. ❌ Nunca ajustes nada (scaler, imputação, modelo) com informação do `test.csv`.
5. ✅ Antes de começar, faz sempre **Fetch origin** e **Update from main**.
6. ✅ Avisa o grupo antes de editares um notebook: só uma pessoa de cada vez em cada notebook.
7. ✅ Antes de cada commit, confirma que o notebook corre de cima a baixo sem erros.
8. ✅ Se algo correr mal ou tiveres dúvidas, pára e pergunta em WhatsApp. Não tentes "arranjar" sozinho.

---

## 2. Setup do GitHub Desktop *(uma só vez, por pessoa)*

☐ **Instalar:** descarrega o GitHub Desktop em desktop.github.com e instala.

☐ **Iniciar sessão:** na primeira abertura, clica em **Sign in to GitHub.com**. Abre-se o browser; autoriza lá. Nunca escrevas passwords nem tokens em ficheiros do projeto.

☐ **Nome e email:** abre as definições (Windows: **File > Options…**; macOS: **GitHub Desktop > Settings…**), separador **Git**. Escreve o teu **nome verdadeiro** e o **email associado à tua conta GitHub**. É assim que os teus commits ficam atribuídos a ti, e isso conta para a percentagem de contribuição de cada membro.

☐ **Clone:** **File > Clone repository…**, separador **URL**, cola https://github.com/trfialho/g19-ml2627 e escolhe a pasta de destino.

☐ **Onde guardar:** escolhe uma pasta normal (por exemplo `Documentos/ML`). **Não** uses pastas sincronizadas com OneDrive ou Dropbox, salvo indicação do grupo, porque a sincronização pode corromper o repository.

> Se o repository for privado e não o vires, aceita primeiro o convite de collaborator (email ou github.com/notifications).

---

## 3. Setup da pasta e do environment *(uma só vez, por pessoa)*

Usamos o environment conda das aulas práticas, para termos todos as mesmas versões.

☐ **Abrir o terminal do conda:** Windows → **Anaconda Prompt**; macOS → **Terminal**.

☐ **Ir para a pasta do repository** (a que clonaste):

```bash
cd caminho/para/o/repositorio
```

☐ **Criar o environment** a partir do ficheiro do projeto:

```bash
conda env create -f environment.yml
conda activate machine_learning
```

☐ **Arrancar o Jupyter a partir da raiz do repository**, com o environment ativo:

```bash
jupyter lab
```

☐ **Escolher o kernel certo:** em cada notebook, **Kernel > Change Kernel…** e seleciona o kernel do machine_learning.

☐ **Colocar os dados:** descarrega os CSV do Moodle/Kaggle e põe-nos na pasta `data/`. Depois abre o GitHub Desktop, separador **Changes**: os CSV **não** podem aparecer lá. Se aparecerem, **não faças commit** e avisa o grupo.

### Regras do environment

- ✅ **Caminhos relativos:** a partir de `notebooks/homework/` ou `notebooks/project/`, os dados estão em `../../data/` (por exemplo `../../data/train.csv`). Nunca uses caminhos absolutos como `C:\Users\...`.
- ❌ **Não instales pacotes à pressa** (`pip install` / `conda install` por tua conta). Cada pessoa acabaria com versões diferentes.
- ❌ **Nunca corras** `conda update --all`.
- ✅ **Precisas de um pacote novo?** (1) Diz ao grupo. (2) Confirma que é permitido pelas regras do curso (só Scikit-Learn, TensorFlow, Keras, PyTorch/skorch e Transformers; nada de AutoML). (3) Uma só pessoa acrescenta-o ao `environment.yml` numa branch e abre uma pull request. (4) Depois do merge, todos atualizam:

```bash
conda env update -f environment.yml --prune
```

---

## 4. Fluxo de trabalho diário *(todas as sessões de trabalho)*

☐ 1. **Fetch origin** (botão no topo): vê se há novidades no GitHub, sem mexer nos teus ficheiros.
☐ 2. **Current Branch** (menu no topo): escolhe a **tua** branch.
☐ 3. **Branch > Update from main:** traz para a tua branch o que já entrou no `main`. Faz isto antes de começares a trabalhar.
☐ 4. **Trabalha** no Jupyter (com o kernel certo).
☐ 5. **Guarda** os ficheiros no Jupyter (Ctrl+S / Cmd+S).
☐ 6. **Commit:** no separador **Changes**, confirma a lista de ficheiros, escreve a mensagem em **Summary** e clica **Commit to [a tua branch]**.
☐ 7. **Push origin** (ou **Publish branch** na primeira vez): envia os commits para o GitHub. Faz push no fim de cada sessão, para o trabalho não ficar só no teu computador.
☐ 8. **Quando a tarefa estiver pronta:** **Branch > Create pull request** (secção 7).

---

## 5. Branches

**Para que servem:** cada pessoa trabalha isolada, sem estragar o `main` nem o trabalho dos outros.

**Nome:** `nome/descricao-curta`, por exemplo `ana/eda-homework`, `rui/feature-selection`. Uma branch por tarefa.

| Quero… | Como fazer no GitHub Desktop |
|---|---|
| Criar | **Branch > New branch…**, escreve o nome, base = `main`, **Create branch** |
| Mudar | **Current Branch** > escolhe a branch |
| Publicar | **Publish branch** (aparece no topo na primeira vez) |
| Apagar | Depois do merge, **Branch > Delete…** (só a tua) |

**Mudar de branch com alterações por guardar:** o GitHub Desktop pergunta o que fazer. Opções:

- **Leave my changes on [branch]:** ficam guardadas (stash) na branch onde estavas. Podes recuperá-las ao voltar.
- **Bring my changes to [branch]:** levas as alterações para a nova branch. ⚠️ Só se perceberes porquê; na dúvida, faz commit antes de mudar.

❌ Nunca mudes para o `main` para trabalhar nele. Só lá vais para fazer **Pull origin** depois de um merge.

---

## 6. Commits

**Um bom commit** faz uma coisa só e tem uma mensagem que explica o quê.

- **Mensagem:** curta, no imperativo, informativa. Língua: inglês. Exemplos: `Add missing-value analysis for purchase columns` · `Fix scaler fitted before train/test split`.
- **Frequência:** faz commits pequenos e frequentes (por exemplo, no fim de cada secção do notebook), não um commit gigante no fim do dia.
- **Antes de clicar em Commit:** lê a lista de ficheiros no separador **Changes** e desmarca o que não pertence a esta tarefa.

❌ **Nunca faças commit de:**

- Dados: `train.csv`, `test.csv`, `clientes.csv`, `sample_submission.csv` (a pasta `data/` é ignorada, mas confirma sempre).
- Tokens, passwords, `kaggle.json`, `.env`.
- `.ipynb_checkpoints/`, `__pycache__/`.
- Ficheiros pessoais ou muito grandes.

---

## 7. Pull requests e merges

☐ 1. **Update from main** na tua branch (**Branch > Update from main**) e resolve conflicts, se houver (secção 9).
☐ 2. Confirma que o notebook corre de cima a baixo (secção 8).
☐ 3. **Push origin**.
☐ 4. **Branch > Create pull request** abre o browser. Escreve título e descrição curta (o que mudou e porquê) e indica o revisor: [REVISORES].
☐ 5. **Revisão:** pelo menos **uma outra pessoa** tem de aprovar antes do merge. Quem revê verifica:
  - O notebook corre de cima a baixo, sem erros.
  - Não há dados nem credenciais nos ficheiros.
  - Cada célula tem um propósito claro.
  - Nada é ajustado com o `test.csv`.
  - Só foram alterados os ficheiros esperados.
☐ 6. **Merge no GitHub:** usa **Create a merge commit**, que preserva o histórico de quem fez o quê.
☐ 7. **Apagar a branch** (botão **Delete branch** no GitHub e, depois, **Branch > Delete…** no GitHub Desktop).
☐ 8. **Atualizar o teu `main`:** muda para `main` e clica **Pull origin**. Só depois cria a próxima branch, a partir do `main` atualizado.

❌ Ninguém faz merge da sua própria PR sem revisão.

---

## 8. Notebooks e Git

Os notebooks são ficheiros que o Git lê mal, por isso geram a maioria dos conflicts. Estas regras evitam-nos.

- ✅ **Um notebook, uma pessoa de cada vez.** Avisa em WhatsApp antes de começares ("estou a editar `X.ipynb`") e diz quando terminares (PR aberta ou merge feito).
- ✅ Sempre que possível, divide o trabalho em **notebooks ou secções diferentes por pessoa**.
- ✅ **Antes de cada commit:** **Kernel > Restart Kernel and Run All Cells…** (Restart & Run All) e confirma que corre de cima a baixo sem interrupções. Os professores vão correr os notebooks, e uma falha traz penalização severa.
- ✅ **`random_state` em tudo** (splits, modelos, CV), para os resultados serem iguais em todos os computadores.
- ✅ **Outputs:** nas branches de trabalho, limpa os outputs antes do commit (**Edit > Clear All Outputs** no JupyterLab) e guarda. Isto reduz muito os conflicts. Se o notebook final entregue mantém outputs: [OUTPUTS NO NOTEBOOK FINAL].
- ❌ **Não mudes o nome nem a localização de ficheiros** enquanto houver branches abertas de outras pessoas.
- ❌ **Nunca ajustes nada com o `test.csv`.** Todos os passos de pré-processamento são ajustados só com o `train.csv`.

---

## 9. Conflitos

**O que é:** tu e outra pessoa alteraram o mesmo sítio do mesmo ficheiro, e o Git não sabe qual versão manter.

**Como reconhecer:** ao fazer **Update from main** ou um merge, o GitHub Desktop mostra **Resolve conflicts before merging** com a lista dos ficheiros em conflito.

### Ficheiros de texto normais (`.py`, `.md`, `.yml`…)

☐ 1. Clica no ficheiro e abre-o no editor (**Open in Visual Studio Code** ou o editor configurado).
☐ 2. Procura as marcas `<<<<<<<`, `=======` e `>>>>>>>`. Entre elas estão as duas versões.
☐ 3. Decide o que fica (uma das versões, ou uma mistura), **apaga as marcas** e guarda.
☐ 4. Volta ao GitHub Desktop; quando todos os ficheiros estiverem resolvidos, confirma com **Continue merge** [verificar o nome exato do botão].
☐ 5. **Push origin**.

❌ Nunca faças push com marcas `<<<<<<<`, `=======` ou `>>>>>>>` num ficheiro.

### Notebooks (`.ipynb`)

⚠️ **Não edites o JSON do notebook à mão.** Procedimento seguro:

☐ 1. Escolhe **uma** versão completa do notebook para manter (normalmente a que tem mais trabalho; combina com a outra pessoa).
☐ 2. Resolve o conflict mantendo essa versão.
☐ 3. Abre o notebook no Jupyter e **volta a aplicar manualmente** as alterações da outra versão.
☐ 4. Corre **Restart & Run All**, guarda e faz commit.
☐ 5. Se tiveres dúvidas, pára e pergunta no grupo antes de continuar.

---

## 10. Submissões Kaggle e tags

- ☐ **Antes de carregar um ficheiro no Kaggle**, reserva o próximo número de versão na tabela de `submissions/homework/README.md` ou `submissions/project/README.md` (e faz push dessa alteração). Assim duas pessoas nunca carregam a mesma versão.
- ✅ Nome do ficheiro: `ML_Group_19_VersionYY.csv`, com versão nova a cada upload.
- ✅ O ficheiro escolhido como submissão final tem de ser **reproduzível pelo notebook entregue**. Regista na tabela qual é a versão e que modelo a gerou.
- ❌ **Não apagues nem reescrevas** ficheiros de submissões antigos.
- ❌ **Não cries nem movas a tag `homework-submission`.** Só o representante do grupo, [REPRESENTANTE DO GRUPO], o faz, no commit exato que for entregue.

---

## 11. Quando algo corre mal

⚠️ = pode apagar trabalho. Pergunta ao grupo antes.

| Problema | O que fazer |
|---|---|
| Fiz commit no `main` por engano | **Se ainda não fiz push:** ⚠️ avisa o grupo e, só depois, usa **Edit > Undo** (ou o botão **Undo** no separador **Changes**). **Se já fiz push:** não tentes corrigir; avisa o grupo. |
| Fiz commit de um ficheiro de dados ou de um token | **Avisa o grupo de imediato.** Apagar o ficheiro não o tira do histórico, e o repository vai ficar público. Se for um token ou password, **revoga-o** já. Não faças mais push até haver decisão. |
| Estou na branch errada | **Sem commits:** muda para a branch certa e escolhe **Bring my changes to [branch]**. **Com commits feitos:** ⚠️ não faças push e pergunta ao grupo. |
| Cliquei em **Discard changes** e arrependi-me | ⚠️ Em geral não há volta atrás. Verifica a lixeira do sistema e o histórico do Jupyter (checkpoints), e avisa o grupo. Prevenção: faz commit com frequência. |
| Entrei em pânico com um conflict | Não cliques em mais nada. Lê a secção 9 e, se ainda tiveres dúvidas, pergunta em WhatsApp e mostra o ecrã. |
| O push foi rejeitado porque o remoto tem commits novos | Clica em **Fetch origin** e depois **Pull origin** (ou **Update from main**, se o problema for o `main`). Resolve conflicts, se houver, e volta a fazer push. ❌ Nunca uses **Force push**. |
| A aplicação pede login outra vez | **File > Options…** (Windows) ou **GitHub Desktop > Settings…** (macOS) > **Accounts**: termina e inicia sessão de novo, pelo browser. |
| O notebook corre no meu computador mas não no de um colega | Verifica: (1) o environment é o machine_learning e está atualizado com `conda env update -f environment.yml --prune`; (2) o kernel é o certo; (3) os dados estão em `data/`; (4) não há caminhos absolutos; (5) há `random_state`. |
| Quero desfazer o meu último commit | **Antes do push:** botão **Undo** (⚠️ confirma que o commit é teu e que é mesmo o último). **Depois do push:** separador **History**, clica com o botão direito no commit > **Revert changes in commit**, que cria um novo commit a desfazer o anterior. |

---

## 12. Resumo de uma página

**Rotina de cada sessão**

1. **Fetch origin**
2. Escolher a tua branch em **Current Branch**
3. **Branch > Update from main**
4. Trabalhar e guardar
5. **Restart & Run All** → limpar outputs → guardar
6. **Commit to [a tua branch]**
7. **Push origin**
8. Tarefa pronta? **Branch > Create pull request**

**Os 5 botões que mais vais usar:** Fetch origin · Current Branch · Update from main · Commit to [branch] · Push origin.

**Se tiveres dúvidas:** pára, não uses Force push nem Discard changes, e pergunta em WhatsApp.

---

## 13. Decisões em aberto *(o grupo preenche)*

| Placeholder | Valor |
|---|---|
| [REPRESENTANTE DO GRUPO] | |
| [OUTPUTS NO NOTEBOOK FINAL] | |
| [REVISORES] | |
| [verificar o nome exato do botão] | |
