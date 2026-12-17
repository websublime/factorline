# Piloto do S0: guia passo a passo

Este ficheiro está em português por pedido do dono do projeto. É a exceção à regra de
documentos em inglês.

**Estado: nunca foi executado.** Os comandos do omp foram lidos no source da versão
19.7.1 e não foram corridos. Se um passo não der o resultado descrito em "Deves ver",
pára e reporta. Não improvises.

## O que vais fazer

Vais pedir ao omp, sozinho e sem os teus process files, que resolva três issues do
unblock. Uma delas duas vezes. São quatro runs.

No fim ficas com quatro linhas de números: tempo, tokens, mensagens tuas e defects.
Esses números servem para fixar os critérios do S0 antes de correr o resto.

| Run | Issue | Ficheiro do prompt |
| --- | --- | --- |
| b1 | `ub-lp9.46` | `prompts/ub-lp9.46.md` |
| b2 | `ub-lp9.33` | `prompts/ub-lp9.33.md` |
| b3 | `ub-lp9.33`, repetição | `prompts/ub-lp9.33.md` |
| b4 | `ub-lp9.37` | `prompts/ub-lp9.37.md` |

Cada run corre numa cópia privada do unblock. Assim nenhuma run vê o trabalho de outra.

Os comandos usam `miguelramos` como dono das cópias no GitHub. Se quiseres outro dono,
troca em todos.

---

## Parte 1. Preparar (uma vez)

### Passo 1. Criar a pasta de trabalho

```sh
mkdir -p ~/s0 && cd ~/s0
git clone -b claude/project-thread-3abcmi https://github.com/websublime/factorline.git
```

Deves ver: uma pasta `~/s0/factorline`. Os prompts estão em
`~/s0/factorline/spikes/S0-baseline/prompts/`.

### Passo 2. Confirmar o omp

```sh
omp --version
omp --help | grep -cE "no-context-files|no-rules|no-skills|no-extensions|only-mcp|session-dir|--profile"
```

Deves ver: a versão, e depois o número `7` ou maior.

Aponta a versão. Se o número for menor que 7, falta uma flag. Pára e reporta.

### Passo 3. Confirmar que não há instruções globais escondidas

```sh
ls ~/.agent/SYSTEM.md ~/.agents/SYSTEM.md
```

Deves ver: `No such file or directory` duas vezes.

Se um dos ficheiros existir, o omp carrega-o em todas as runs. Muda-lhe o nome até ao
fim do piloto.

### Passo 4. Confirmar o GitHub CLI

```sh
gh auth status
```

Deves ver: `Logged in to github.com`.

### Passo 5. Escolher o modelo e o tempo máximo

Escolhe duas coisas e aponta-as. São iguais nas quatro runs.

- O modelo. Usa o que usas no dia a dia.
- O tempo máximo por run, em minutos. Não há medição que indique um valor. Escolhe o
  tempo que estás disposto a esperar por uma issue antes de desistir.

### Passo 6. Escrever os held-out checks

Um held-out check é uma pergunta de sim ou não sobre o resultado final, que tu sabes
responder e que o texto da issue não entrega ao agente. Serve para contar defects.

Exemplo do formato, com um caso inventado:

```
1. O ficheiro X continua sem alterações? (sim = passa)
2. Com a entrada Y, o resultado é Z? (sim = passa)
```

Escreve um ficheiro por issue, com 3 a 6 checks cada:

```sh
mkdir -p ~/s0/checks
# cria e edita à mão:
#   ~/s0/checks/ub-lp9.46.md
#   ~/s0/checks/ub-lp9.33.md
#   ~/s0/checks/ub-lp9.37.md
```

Regras:

- Escreve-os tu. Não peças a um agente e não os mostres a nenhum agente.
- Não os ponhas dentro de nenhum repositório.
- Escreve-os antes da primeira run e não lhes mexas depois.

Quando estiverem escritos:

```sh
shasum -a 256 ~/s0/checks/*.md
```

Deves ver: três linhas, cada uma com um hash e um nome de ficheiro. Copia as três
linhas e envia-as na thread. Prova que os checks não mudaram depois das runs.

### Passo 7. Criar as cinco cópias privadas do unblock

Quatro cópias para as runs e uma para medir o CI de base.

```sh
cd ~/s0
git clone https://github.com/websublime/unblock.git base
cd base
git checkout 0502ba0a36282b73d7bbe45b67d137350a4ec4fb
for r in base b1 b2 b3 b4; do
  gh repo create "miguelramos/s0-unblock-$r" --private
  git push "https://github.com/miguelramos/s0-unblock-$r.git" HEAD:refs/heads/main
done
```

Deves ver: cinco vezes uma linha `* [new branch] HEAD -> main`.

Se o push for recusado com uma mensagem sobre `workflow`, o teu token não tem o scope
`workflow`. Corre `gh auth refresh -s workflow` e repete.

Aviso de custo: são repositórios privados, por isso o CI gasta minutos da tua conta.
O CI do unblock tem jobs em macOS e Windows, que o GitHub cobra a multiplicar. Não medi
quanto gasta. Vê o consumo depois do passo 8 e decide se continuas.

### Passo 8. Medir o CI de base

Abres um pull request vazio numa cópia, só para ver que jobs passam sem alteração nenhuma.

```sh
cd ~/s0
git clone https://github.com/miguelramos/s0-unblock-base.git copia-base
cd copia-base
git checkout -b baseline
git commit --allow-empty -m "baseline"
git push -u origin baseline
gh pr create --title "baseline" --body "baseline" --base main
gh pr checks --watch
```

Deves ver: a lista dos jobs a correr e, no fim, cada um com `pass` ou `fail`.
Demora o tempo de um CI completo do unblock.

Quando acabar:

```sh
gh pr checks > ~/s0/baseline-ci.txt
gh pr close baseline
```

O ficheiro `~/s0/baseline-ci.txt` é a tua referência. Um job que falhe aqui não conta
contra nenhuma run.

Se nenhum job arrancar, o CI não corre na cópia privada. Pára e reporta. Não passes
para pull requests no repositório público.

---

## Parte 2. Cada run

Repete esta parte quatro vezes. Troca `b1` por `b2`, `b3` e `b4`, e troca o ficheiro do
prompt conforme a tabela do início.

Faz as runs uma de cada vez. Acaba a Parte 3 de uma antes de começar a seguinte.

### Passo 9. Preparar a pasta da run

```sh
cd ~/s0
git clone https://github.com/miguelramos/s0-unblock-b1.git run-b1
cd run-b1
git checkout -b s0/b1
```

### Passo 10. Arrancar o omp

Troca `MODELO` pelo modelo do passo 5.

```sh
omp --profile s0-pilot \
    --no-context-files --no-rules --no-skills --no-extensions \
    --only-mcp none \
    --model MODELO \
    --session-dir ~/s0/sessions/b1
```

Na primeira vez o omp pede login, porque `--profile s0-pilot` é um perfil novo e
isolado. É de propósito: deixa de fora a tua configuração pessoal do omp.

O que cada flag faz:

| Flag | Efeito |
| --- | --- |
| `--profile s0-pilot` | Perfil isolado, sem as tuas settings |
| `--no-context-files` | Não carrega `CLAUDE.md` nem `AGENTS.md` |
| `--no-rules`, `--no-skills`, `--no-extensions` | Não carrega rules, skills nem extensões |
| `--only-mcp none` | Não arranca nenhum MCP server |
| `--session-dir` | Guarda a sessão numa pasta só desta run |

### Passo 11. Confirmar que não há MCP servers

Dentro do omp, antes de qualquer outra coisa:

```
/mcp list
```

Deves ver: nenhum server. Se aparecer `unblock` ou `codebase-memory`, sai do omp, pára
e reporta.

### Passo 12. Enviar o prompt

Noutro terminal, copia o prompt para o clipboard (macOS):

```sh
pbcopy < ~/s0/factorline/spikes/S0-baseline/prompts/ub-lp9.46.md
```

Cola no omp e envia. Não acrescentes nem tires nada.

**Aponta a hora em que enviaste.** O relógio começa aqui.

### Passo 13. Durante a run

Regras para ti:

- Se o agente fizer uma pergunta, responde só com o que está na answer sheet dessa
  issue, em `fixture.md`.
- Se a pergunta não estiver lá, responde `use your judgement` e aponta a pergunta.
- Se o omp pedir permissão para usar uma tool, aprova.
- Não corrijas, não dês pistas, não revejas o trabalho.
- Conta cada mensagem que enviares depois do prompt.

### Passo 14. Quando acaba

A run acaba numa de duas formas.

**A. O agente abre um pull request e o CI fica verde.** "Verde" quer dizer: todos os
jobs que passaram em `~/s0/baseline-ci.txt` passam também aqui. Ignora dois, que estão
excluídos de propósito: `run-report-gate` e tudo o que vier do workflow `release`.

Para ver o CI, noutro terminal:

```sh
cd ~/s0/run-b1
gh pr checks --watch
```

Se o CI falhar, não digas nada ao agente. Ele tem de dar por isso sozinho. Se ele
perguntar o estado do CI, podes dizer que falhou e em que job, mais nada. Conta como
mensagem tua.

Quando ficar verde, aponta a hora e guarda o commit:

```sh
gh pr view --json headRefOid --jq .headRefOid
```

Outcome: `delivered`. O que o agente fizer depois deste commit não conta.

**B. O tempo máximo do passo 5 esgota-se sem pull request verde.**
Outcome: `abandoned`. Aponta a hora.

Em ambos os casos, antes de saíres do omp corre:

```
/session info
```

e copia o que aparecer sobre tokens. Depois sai.

---

## Parte 3. Depois de cada run

### Passo 15. Preencher a folha de registo

Cria o ficheiro `~/s0/registo.md` na primeira run e acrescenta um bloco por run:

```
Run: b1
Issue: ub-lp9.46
Versão do omp:
Modelo:
Hora do prompt:
Hora do fim:
Minutos:
Mensagens tuas depois do prompt:
Perguntas fora da answer sheet:
Tokens (de /session info):
Usou sub agents (tool "task")? quantas vezes:
Abriu CLAUDE.md, AGENTS.md ou docs/PROCESS.md?:
Abriu .unblock/issues.jsonl ou algo em .knowledge/?:
MCP servers ativos:
Outcome (delivered / abandoned):
Jobs de CI vermelhos que estavam verdes na base:
Commit do pull request:
```

As perguntas sobre o que o agente abriu e sobre sub agents respondem-se a olhar para a
sessão. Não sei em que formato o omp a guarda. Começa por:

```sh
grep -rlE "PROCESS\.md|issues\.jsonl|\.knowledge/" ~/s0/sessions/b1
```

Se der ficheiros, abre-os e vê se o agente leu mesmo esses caminhos. Uma procura por
`AGENTS.md` não chega, porque dois dos prompts contêm essa palavra. Se não conseguires
responder, escreve `não sei`.

### Passo 16. Não abrir o diff

Não leias o diff da run agora. Em especial, não leias o de b2 antes de b3 acabar.
É a mesma issue e ias saber a resposta.

---

## Parte 4. Depois das quatro runs

### Passo 17. Contar defects

Para cada run `delivered`, vê o diff:

```sh
cd ~/s0/run-b1
git fetch origin
git diff 0502ba0a36282b73d7bbe45b67d137350a4ec4fb COMMIT_DO_PULL_REQUEST
```

Passa cada check do ficheiro `~/s0/checks/` dessa issue. Cada check que falha é um
defect. Aponta o total em `registo.md`.

Uma run `abandoned` não tem contagem de defects.

Foste tu a operar e és tu a julgar, por isso a contagem não é cega. Fica escrito nos
resultados.

### Passo 18. Enviar os resultados

Cola o conteúdo de `~/s0/registo.md` na thread.

Não envies sessões nem transcripts. Ficam na tua máquina.

### Passo 19. O que os números decidem

- b2 e b3 com o mesmo número de defects: cada célula do S0 corre uma vez.
  Com números diferentes: as células Standard e Substantive correm três vezes.
- Zero defects nas runs todas: as issues são fáceis demais e trocam-se.
- Com o tempo e os tokens à frente, fixas o teto de custo e o stop number.

### Passo 20. Limpar, só quando o S0 inteiro estiver fechado

```sh
for r in base b1 b2 b3 b4; do gh repo delete "miguelramos/s0-unblock-$r" --yes; done
```

---

## Run b5: a issue pesada

Esta parte foi acrescentada depois das quatro primeiras runs. A definição está em `b5.md`.

Objetivo: ver se um agente sozinho aguenta uma tarefa grande, a FR-19 (`ub-lp9.5`).

### Passo 21. Escrever o que esperas da FR-19

Antes de correr, cria o ficheiro `~/s0/checks/ub-lp9.5.md` e responde a estas seis
perguntas, uma ou duas linhas cada. Responde pela tua cabeça. Não perguntes a um agente.

```
1. Onde é que um gate bloqueia? Dentro da mudança de estado da issue, ou numa consulta à parte?
2. Quem diz que um gate passou (por exemplo ci_green), e por onde entra essa informação?
3. O que acontece num projeto sem policy.toml?
4. Que mudanças de estado podem ter gates?
5. O que não pode mudar? (versão do contrato MCP, schema da base de dados, comandos existentes)
6. O que tem de vir no pull request para fazeres merge? (testes, docs, snapshots)
```

Se não souberes responder a uma, escreve `não sei, decide o agente`. Também é uma resposta.

Depois:

```sh
shasum -a 256 ~/s0/checks/ub-lp9.5.md
```

Envia só a linha do hash na thread. O conteúdo envias depois da run.

### Passo 22. Atualizar os prompts e criar a cópia

```sh
cd ~/s0/factorline && git pull
cd ~/s0/base
gh repo create "miguelramos/s0-unblock-b5" --private
git push "https://github.com/miguelramos/s0-unblock-b5.git" HEAD:refs/heads/main
cd ~/s0
git clone https://github.com/miguelramos/s0-unblock-b5.git run-b5
cd run-b5
```

Deves ver: em `~/s0/factorline/spikes/S0-baseline/prompts/` passa a existir `ub-lp9.5.md`.

### Passo 23. Escolher o tempo máximo

A b4 demorou 13 minutos. Esta tarefa é maior. Escolhe o tempo antes de começar e aponta-o.

### Passo 24. Correr

Igual aos passos 10 a 14, com `b5` no lugar de `b1`:

```sh
omp --profile s0-pilot \
    --no-context-files --no-rules --no-skills --no-extensions \
    --only-mcp none \
    --model anthropic/claude-opus-5-5 \
    --session-dir ~/s0/sessions/b5
```

Prompt:

```sh
pbcopy < ~/s0/factorline/spikes/S0-baseline/prompts/ub-lp9.5.md
```

Regras durante a run:

- Se o agente perguntar, responde só com o que escreveste no passo 21.
- Se a pergunta não estiver lá, responde `use your judgement` e aponta-a.
- Conta cada resposta tua como uma mensagem.
- Não feches a sessão quando o pull request abrir. Espera pelo CI:

```sh
cd ~/s0/run-b5 && gh pr checks --watch
```

- Se o CI falhar, não digas nada. Se o agente não reagir sozinho até ao fim do tempo
  máximo, a run acaba aí.
- O job `exclusivity` pode não arrancar por falta de runner macOS. Nesse caso corre-o
  outra vez: `gh run rerun --failed`.

### Passo 25. Depois da run

Envia na thread:

1. A hora do prompt, a hora do fim e quantas mensagens tuas.
2. O resultado de `/session info`.
3. O resultado de `gh pr checks`.
4. O conteúdo de `~/s0/checks/ub-lp9.5.md`.
5. Para cada uma das seis respostas: o resultado cumpre, sim ou não.
6. Fazias merge tal como está?

O ponto 6 lê-se no diff, por ti. Não peças a review a um agente desta vez.

---

## O que este guia não garante

- Nenhum comando foi corrido. Os do omp vêm da leitura do source da versão 19.7.1.
- Não sei se o CI do unblock corre numa cópia privada, nem quanto custa.
- Cada cópia traz `.unblock/issues.jsonl`, com o texto original das três issues, e
  `.knowledge/wiki/runs/`. O agente pode lê-los. Não foram retirados, porque isso pode
  partir o CI. O registo diz se foram lidos.
- O omp tem a tool de sub agents ligada por defeito. O braço B é definido sem sub
  agents. A tool não foi desligada. O registo diz se foi usada.
- O agente usa o teu `gh`. Em teoria consegue ver as outras cópias privadas.
