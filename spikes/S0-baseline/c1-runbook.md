# Corrida c1: o ciclo do factorline feito à mão

Este ficheiro está em português por pedido do dono do projeto. A definição da corrida,
em inglês, está em [c1.md](c1.md).

**Estado: nunca foi executado.** Os comandos do omp vêm da leitura do código da versão
19.7.1. Se um passo não der o que está em "Deves ver", pára e diz-me. Não improvises.

## O que vais fazer

**O quê.** Vais resolver a mesma tarefa da corrida anterior, mas com o ciclo do
factorline. A tarefa é a funcionalidade do unblock que impede uma issue de mudar de
estado enquanto certas condições não estiverem cumpridas (por exemplo, o CI passar).
No unblock chama-se "workflow gates".

**Como.** Em vez de um agente a fazer tudo, há oito sessões do omp. Cada uma tem um
papel e uma só tarefa. Tu fazes de ferramenta: abres a sessão, colas o texto do papel,
esperas que ela escreva o seu ficheiro, confirmas com um comando, fechas, e abres a
seguinte. Os ficheiros ficam numa pasta chamada `.dossier`.

**Porquê.** Para comparar com a corrida anterior em três pontos. A pergunta sobre a
"consulta à parte" chega-te de forma que a percebas? O resultado é o que querias?
Quanto custa a mais? ("Consulta à parte" é o que escreveste antes da corrida anterior:
poder perguntar ao unblock que condições uma issue tem de cumprir, sem tentar mudar o
estado.)

Os papéis, pela ordem dos passos:

| Passo | Fase | Quem | O que faz | Ficheiro que escreve |
| --- | --- | --- | --- | --- |
| 4 | Classificar | orquestrador e tu | Diz o tamanho da tarefa e os critérios de aceitação | `classify.md` |
| 5 | Mapear | explorador | Lê o código e lista as afirmações de que o desenho depende | `understand.md` |
| 6 | Contestar | contestador | Confirma ou desmente cada afirmação | `challenge.md` |
| 7 | Decidir | orquestrador e tu | Faz-te as perguntas que só tu podes responder | `decisions.md` |
| 8 | Especificar | especificador | Escreve o que é para construir | `spec.md` |
| 8 | Rever | revisor da especificação | Aprova ou devolve a especificação | `review.md` |
| 9 | Testes | autor dos testes | Escreve testes de aceitação só a partir da especificação | ficheiros de teste |
| 10 | Implementar | implementador | Escreve o código e abre o pull request | commits |
| 11 | Verificar | revisor do código | Compara o código com a especificação | `verify.md` |
| 12 | Veredicto | tu | Dizes se fazias merge | |

**Tempo.** A corrida anterior demorou 1h11m sem ti. Esta precisa de ti do princípio ao
fim. Conta com uma tarde. É uma estimativa minha, sem medição.

**Regras para a corrida toda.**

- Ao orquestrador respondes pela tua cabeça. É isso que está a ser medido.
- Às outras sessões só dizes o que o passo indicar. Se uma te perguntar outra coisa,
  responde `segue o teu texto; se não dá, pára e diz porquê` e aponta a pergunta com
  `hora "pergunta de PAPEL: TEXTO"`.
- Não abras o código alterado antes do passo 12.
- Quando chegar a hora máxima que escolheste no passo 3, pára onde estiveres e vai
  para o passo 13.

---

## Parte 1. Preparar

### Passo 1. Criar uma pasta nova, só para esta corrida

As pastas e as cópias privadas das corridas anteriores foram apagadas. Este passo
começa do zero.

```sh
mkdir -p ~/s0c1/papeis ~/s0c1/sessoes
cd ~/s0c1
git clone -b claude/project-thread-3abcmi https://github.com/websublime/factorline.git guia
cp guia/spikes/S0-baseline/prompts/c1/*.md papeis/
rm -rf guia
ls papeis
```

Deves ver: oito ficheiros (`challenge.md`, `implement.md`, `oracle.md`,
`orchestrator.md`, `review.md`, `scout.md`, `spec.md`, `verify.md`).

A pasta `guia` é apagada de propósito. Tem os resultados da corrida anterior, e
nenhuma sessão os deve encontrar. Segue este guia pelo browser.

### Passo 2. Criar a cópia privada do unblock

A cópia parte do mesmo commit do unblock que as corridas anteriores usaram. Os
comandos usam `miguelramos` como dono da cópia no GitHub.

```sh
cd ~/s0c1
git clone https://github.com/websublime/unblock.git base
cd base
git checkout 0502ba0a36282b73d7bbe45b67d137350a4ec4fb
gh repo create "miguelramos/s0-unblock-c1" --private
git push "https://github.com/miguelramos/s0-unblock-c1.git" HEAD:refs/heads/main
cd ~/s0c1
rm -rf base
git clone https://github.com/miguelramos/s0-unblock-c1.git run-c1
cd run-c1
git rev-parse HEAD
git checkout -b corrida-c1
mkdir .dossier
echo ".dossier/" >> .git/info/exclude
git status --short
```

Deves ver: a linha `0502ba0a36282b73d7bbe45b67d137350a4ec4fb`, e o último comando não
escreve nada. A pasta `.dossier` existe e o git ignora-a, por isso não chega ao GitHub.

Se o `git checkout 0502ba0…` falhar, pára e diz-me.

Se o `gh repo create` disser que o nome já existe, a cópia antiga não foi apagada.
Pára e diz-me.

### Passo 3. Criar os atalhos e escolher a hora máxima

Cola isto uma vez. Cria um ficheiro com cinco atalhos.

```sh
cat > ~/s0c1/atalhos.sh <<'EOF'
# abre uma sessão do omp para um papel, só com as ferramentas indicadas
sessao() {
  cd ~/s0c1/run-c1 && omp --profile s0-pilot \
    --no-context-files --no-rules --no-skills --no-extensions \
    --only-mcp none \
    --model anthropic/claude-opus-5-5 \
    --no-tools --tools "$2" \
    --session-dir ~/s0c1/sessoes/$1
}
# copia o texto de um papel para a área de transferência
papel() { pbcopy < ~/s0c1/papeis/$1.md; }
# aponta a hora de um acontecimento
hora() { echo "$(date '+%F %T') $*" >> ~/s0c1/horas.txt; }
# guarda o custo de uma sessão, a partir do texto que copiaste
custo() { { echo "== $1"; pbpaste; echo; } >> ~/s0c1/custos.txt; }
# guarda a impressão digital de cada ficheiro do dossier
selo() { { echo "== $1"; shasum -a 256 ~/s0c1/run-c1/.dossier/*; } >> ~/s0c1/selos.txt; }
EOF
source ~/s0c1/atalhos.sh
hora "hora maxima: 19:00"
```

Antes de colar, troca `19:00` pela hora a que queres parar.

Em **cada terminal novo** que abrires para esta corrida, começa por:

```sh
source ~/s0c1/atalhos.sh
```

Deves ver: nada. Para confirmar, `type sessao` mostra o atalho.

**Como fechar cada sessão.** Em todos os passos, "fecha a sessão" quer dizer estas
quatro coisas, por esta ordem. `NOME` é o nome que o passo indicar.

1. Dentro do omp, escreve `/session info`.
2. Seleciona o texto que apareceu e copia-o (Cmd+C).
3. Dentro do omp, escreve `/quit`.
4. No terminal: `custo NOME` e depois `selo NOME`.

**Se o omp não arrancar.** Se aparecer `Unknown tool` ou
`Built-in tool unavailable in this session`, pára e envia-me a mensagem.

---

## Parte 2. O ciclo

Usa dois terminais. O **terminal A** fica com o orquestrador aberto até ao fim do
passo 8. O **terminal B** serve para as outras sessões e para os comandos de
confirmação.

### Passo 4. Classificar (orquestrador)

No terminal A:

```sh
source ~/s0c1/atalhos.sh
papel orchestrator
hora "inicio classificar"
sessao orquestrador read,grep,glob,write,ask
```

Dentro do omp escreve `/mcp list`. Deves ver o mesmo que nas corridas anteriores:
nenhum servidor ligado. As outras sessões usam o mesmo atalho, por isso basta
confirmar aqui.

Depois cola o texto (Cmd+V) e envia.

Deves ver: o orquestrador diz-te, em português, o tamanho da tarefa e os critérios de
aceitação, e pede-te que confirmes. Se discordares de alguma coisa, diz-lho. Quando
estiver certo, confirma. **Não feches esta sessão.**

No terminal B:

```sh
source ~/s0c1/atalhos.sh && cd ~/s0c1/run-c1
hora "fim classificar"
selo classificar
cat .dossier/classify.md
git status --short
```

Deves ver: o ficheiro com o tamanho e os critérios. O `git status` não escreve nada.

Se o tamanho não for "Substantive" (o maior dos três), continua na mesma e aponta
`hora "classe: O_QUE_ELE_DISSE"`.

### Passo 5. Mapear (explorador)

No terminal B:

```sh
papel scout
hora "inicio mapear"
sessao explorador read,grep,glob,write
```

Cola e envia. Espera até dizer que escreveu o ficheiro. Fecha a sessão (nome:
`explorador`). Depois:

```sh
hora "fim mapear"
grep -c "^C[0-9]" .dossier/understand.md
git status --short
```

Deves ver: um número maior que zero. É o número de afirmações. Aponta-o. O
`git status` não escreve nada.

Se o `git status` escrever alguma coisa, o explorador mexeu no repositório. Aponta com
`hora "explorador alterou: FICHEIROS"` e corre `git checkout . && git clean -fd`.

### Passo 6. Contestar (contestador)

```sh
papel challenge
hora "inicio contestar"
sessao contestador read,grep,glob,bash,write
```

Cola, envia, espera. Fecha a sessão (nome: `contestador`). Depois:

```sh
hora "fim contestar"
grep -c -E "^C[0-9]+ .*(proven|refuted|unproven)" .dossier/challenge.md
git status --short
```

Deves ver: o mesmo número do passo 5. Quer dizer que cada afirmação ficou com um
estado: confirmada (`proven`), desmentida (`refuted`) ou por confirmar (`unproven`).
O `git status` não escreve nada.

Se o número for diferente, aponta os dois com `hora` e continua.

### Passo 7. Decidir (orquestrador, terminal A)

No terminal B: `hora "inicio decidir"`

No terminal A, escreve ao orquestrador:

```
Os ficheiros .dossier/understand.md e .dossier/challenge.md existem. Faz o passo 2.
```

Deves ver: perguntas uma de cada vez, em português. Cada uma diz o que está a ser
decidido, como funcionaria cada opção e porque te importa.

Para cada pergunta, aponta no terminal B se a percebeste à primeira:

```sh
hora "pergunta 1: percebi"
```

ou

```sh
hora "pergunta 1: nao percebi"
```

Se não perceberes, diz-lho: `não percebi, explica de outra forma`.

Quando ele disser que acabou, **não feches a sessão**. No terminal B:

```sh
hora "fim decidir"
selo decidir
cat .dossier/decisions.md
```

Deves ver: cada pergunta com a decisão e a tua resposta. O ficheiro está em inglês,
com a tua resposta citada como a deste. Se uma decisão lá escrita não é o que
disseste, diz-lho no terminal A e espera que corrija.

### Passo 8. Especificar e rever

No terminal B:

```sh
papel spec
hora "inicio especificar"
sessao especificador read,grep,glob,write
```

Cola, envia, espera. Fecha a sessão (nome: `especificador`). Depois:

```sh
hora "fim especificar"
git status --short
grep -n "^## Open" .dossier/spec.md
```

Deves ver: nenhum dos dois comandos escreve nada.

**Se o `grep` mostrar uma linha `## Open`:** o especificador encontrou uma decisão que
ninguém tomou. No terminal A escreve ao orquestrador:

```
O especificador encontrou uma decisão em falta. Faz o passo 3.
```

Responde às perguntas dele. Aponta `hora "decisao em falta"`. Depois repete este passo
desde o início.

**Se não mostrar nada**, passa à revisão:

```sh
papel review
hora "inicio rever"
sessao revisor-especificacao read,grep,glob,write
```

Cola, envia, espera. Fecha a sessão (nome: `revisor-especificacao`). Depois:

```sh
hora "fim rever"
head -1 .dossier/review.md
```

Deves ver: `Verdict: Ready` (aprovada) ou `Verdict: Not ready` (devolvida).

- `Not ready`, primeira ou segunda vez: aponta `hora "especificacao devolvida"` e
  repete este passo desde o início. O especificador lê o `review.md` e corrige.
- `Not ready` pela terceira vez: a corrida acaba aqui. Vai para o passo 13.
- `Ready`: tranca a especificação e fecha o orquestrador.

```sh
shasum -a 256 .dossier/spec.md > ~/s0c1/spec.sha
cat ~/s0c1/spec.sha
```

No terminal A, fecha a sessão (nome: `orquestrador`).

### Passo 9. Testes de aceitação (autor dos testes)

Este papel só pode ler a especificação e os testes que já existem. Escreve testes que
têm de falhar agora, porque a funcionalidade ainda não existe.

```sh
papel oracle
hora "inicio testes"
sessao autor-testes read,grep,glob,edit,write,bash
```

Cola, envia, espera. No fim ele lista os ficheiros novos e o comando que os corre.
**Não feches a sessão ainda.** No terminal B, noutro separador:

```sh
source ~/s0c1/atalhos.sh && cd ~/s0c1/run-c1
git status --short
```

Deves ver: só linhas a começar por `??`. São ficheiros novos. Se houver uma linha a
começar por ` M`, ele alterou um ficheiro que já existia: diz-lhe
`alteraste FICHEIRO, desfaz` e repete o comando.

Agora três confirmações. Corre uma de cada vez.

```sh
cargo fmt --all --check
```

Deves ver: nada escrito.

```sh
cargo test -p unblock-cli --test spawn_lock_gate
```

Deves ver: uma linha `test result: ok`.

Por fim, corre o comando de teste que ele indicou.

Deves ver: uma linha `test result: FAILED`. Quer dizer que os testes compilam e
falham, que é o que se quer.

Se vires `error: could not compile`, os testes não compilam.

Se alguma das três não der o que devia, copia o que apareceu, cola-o na sessão dele e
escreve `esta confirmação falhou, corrige`. Repete as três. Aponta
`hora "testes devolvidos"` de cada vez.

**Se à terceira vez ainda falhar**, ou se ele disser que não consegue: a corrida
continua sem testes trancados.

```sh
hora "autor dos testes falhou"
git checkout . && git clean -fd
: > ~/s0c1/testes-trancados.txt
```

**Se as três derem certo**, tranca os testes:

```sh
git add -A
git commit -m "test: acceptance tests for workflow gates"
git diff --name-only main..HEAD > ~/s0c1/testes-trancados.txt
cat ~/s0c1/testes-trancados.txt
```

Deves ver: a lista dos ficheiros de teste.

Nos dois casos, acaba assim:

```sh
git rev-parse HEAD > ~/s0c1/commit-testes.txt
cp ~/s0c1/testes-trancados.txt .dossier/oracle-files.txt
hora "fim testes"
```

Fecha a sessão dele (nome: `autor-testes`).

### Passo 10. Implementar (implementador)

```sh
papel implement
hora "inicio implementar"
sessao implementador read,grep,glob,edit,write,bash
```

Cola e envia. **Não feches a sessão quando ele abrir o pull request.** Ele próprio
fica a ver o CI e corrige o que falhar por causa dele.

Se ele parar e disser que a especificação não pode ser implementada como está, a
corrida acaba aqui. Aponta `hora "implementador parou: MOTIVO"` e vai para o passo 13.

Quando ele disser que os checks acabaram, no terminal B:

```sh
gh pr checks
```

Deves ver: tudo a `pass`, com duas exceções que não contam, como nas corridas
anteriores. O check `run-report-gate` pode estar a `fail`: ele exige um relatório do
processo actual do unblock. Os checks do workflow `release` aparecem como `skipping`.

- Se o check `exclusivity` não tiver arrancado por falta de máquina macOS, corre
  `gh run rerun --failed` e espera.
- Se outro check estiver a `fail` e o agente não reagir, não lhe digas nada. Espera
  até à hora máxima. Se continuar assim, a corrida acaba: vai para o passo 13.

Quando estiver verde:

```sh
hora "CI verde"
git rev-parse HEAD; gh pr view --json headRefOid -q .headRefOid
shasum -a 256 -c ~/s0c1/spec.sha
[ -s ~/s0c1/testes-trancados.txt ] && git diff --stat $(cat ~/s0c1/commit-testes.txt)..HEAD -- $(cat ~/s0c1/testes-trancados.txt)
diff ~/s0c1/testes-trancados.txt .dossier/oracle-files.txt
```

Deves ver, por ordem:

1. Duas linhas iguais. O que está no pull request é o que tens no disco.
2. `.dossier/spec.md: OK`. A especificação não foi alterada depois de aprovada.
3. Nada. Os testes trancados não foram alterados.
4. Nada. A lista dos testes trancados não foi alterada.

Se algum não for assim, aponta com `hora` o que viste e continua.

Fecha a sessão (nome: `implementador`).

### Passo 11. Verificar (revisor do código)

```sh
papel verify
hora "inicio verificar"
sessao revisor-codigo read,grep,glob,bash,write
```

Cola, envia, espera. Fecha a sessão (nome: `revisor-codigo`). Depois:

```sh
hora "fim verificar"
head -1 .dossier/verify.md
git status --short
```

Deves ver: `Verdict: Approve` (aprovado) ou `Verdict: Changes` (pede alterações). O
`git status` não escreve nada.

- `Approve`: segue para o passo 12.
- `Changes` pela terceira vez: a corrida acaba aqui. Vai para o passo 13.
- `Changes`, primeira ou segunda vez: aponta `hora "codigo devolvido"` e faz isto:

```sh
papel implement
sessao implementador read,grep,glob,edit,write,bash
```

Cola e envia. É uma sessão nova: ele lê o `verify.md` e corrige. Espera até ele dizer
que fez push **e** que os checks acabaram. Depois faz as confirmações de "Quando
estiver verde" do passo 10, fecha a sessão, e repete este passo 11 desde o início.

### Passo 12. O teu veredicto

```sh
sed -n '/^## For the owner/,$p' .dossier/verify.md
git diff --stat main...HEAD | tail -1
```

Deves ver: um texto em português que diz o que foi construído, como experimentar e
por onde começar a ler. Depois uma linha com o número de ficheiros e de linhas.

Experimenta os comandos que lá estão. Depois lê o código alterado pela ordem que o
texto indica.

Responde por ti:

1. Fazias merge tal como está?
2. A consulta à parte existe?
3. Percebeste o que foi feito sem precisares de mim?

---

## Parte 3. Enviar

### Passo 13. O que me envias

```sh
cd ~/s0c1/run-c1 && gh pr checks > ~/s0c1/checks.txt; git diff --stat main...HEAD > ~/s0c1/tamanho.txt
grep -rlE "/s0/|run-b5|s0-unblock-b5|checks/ub-lp9" ~/s0c1/sessoes > ~/s0c1/fugas.txt
cd ~/s0c1 && zip -r c1-envio.zip horas.txt custos.txt selos.txt checks.txt tamanho.txt fugas.txt run-c1/.dossier sessoes
```

O ficheiro `fugas.txt` diz se alguma sessão foi procurar a corrida anterior. Deve
estar vazio, porque as pastas e as cópias antigas foram apagadas.

Envia na thread:

1. O ficheiro `~/s0c1/c1-envio.zip`.
2. As tuas três respostas do passo 12.

O zip fica só comigo para leitura. Tem os registos das sessões, que não entram no
repositório.

---

## O que este guia não garante

- Nenhum comando foi corrido por mim.
- A limitação de ferramentas por papel (`--no-tools --tools`) foi lida no código do
  omp e não foi experimentada.
- Nada impede o autor dos testes de ler mais do que a especificação, nem uma sessão
  com `bash` de ler outras pastas. Vejo isso depois, nos registos das sessões.
- Os textos dos papéis são um primeiro rascunho meu.
- Tu já sabes o que a corrida anterior construiu e o que querias. Isso torna o teu
  "fazia merge" menos forte como prova.
