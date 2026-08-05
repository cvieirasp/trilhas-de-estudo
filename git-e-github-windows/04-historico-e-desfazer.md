# Módulo 04 - Histórico e como desfazer

Metade do valor do Git está aqui. Ter histórico só compensa se você souber consultá-lo e voltar atrás quando precisar.

## Lendo o histórico

```bash
$ git log
commit bdd3935feb5838ce5d67580acd4322cd8d90f451
Author: John Doe <johndoe@exemplo.com>
Date:   Mon Aug 3 19:57:16 2026 +0000

    Adiciona tarefa de merge

commit 4b86e526f15e1c96f3aad8f08f35f76a740acb42
Author: John Doe <johndoe@exemplo.com>
Date:   Mon Aug 3 19:57:16 2026 +0000

    Adiciona secao de tarefas
```

Do mais recente para o mais antigo. Se a lista for longa, o Git abre um paginador dentro do Git Bash: navegue com as setas ou `Espaço` e **saia apertando `q`**. Muita gente trava aqui achando que o terminal congelou e fecha a janela no X.

Formatos mais úteis:

```bash
$ git log --oneline
bdd3935 Adiciona tarefa de merge
4b86e52 Adiciona secao de tarefas
3226fbd Cria README do projeto
```

```bash
$ git log --stat -1
commit bdd3935feb5838ce5d67580acd4322cd8d90f451
Author: John Doe <johndoe@exemplo.com>
Date:   Mon Aug 3 19:57:16 2026 +0000

    Adiciona tarefa de merge

 README.md | 2 ++
 1 file changed, 2 insertions(+)
```

O combo que vale como alias (você criou ele como `git hist` no módulo 01):

```bash
$ git log --oneline --graph --decorate --all
```

- `--graph` desenha as ramificações em ASCII
- `--decorate` mostra onde estão as branches e o HEAD
- `--all` inclui todas as branches, não só a atual

### Filtros

```bash
$ git log -5                          # os 5 últimos
$ git log --author="John"             # por autor
$ git log --since="2 weeks ago"       # por data
$ git log --grep="login"              # busca na mensagem
$ git log -S "senha"                  # commits que adicionaram ou removeram esse texto
$ git log -- src/app.js               # só os commits que tocaram nesse arquivo
$ git log -p -- src/app.js            # idem, mostrando as diferenças
```

O `-S` é subestimado. Ele responde "quando essa string entrou no código?", que é exatamente a pergunta de quem está caçando bug.

### Inspecionando um commit específico

```bash
$ git show bdd3935          # mensagem + diff completo
$ git show bdd3935 --stat   # só o resumo de arquivos
$ git show HEAD~2           # dois commits antes do atual
```

A notação de ancestralidade aparece o tempo todo:

| Notação | Significa |
|---------|-----------|
| `HEAD` | Commit atual |
| `HEAD~1` ou `HEAD~` | Pai do commit atual |
| `HEAD~3` | Três commits atrás, seguindo a primeira linha |
| `HEAD^` | Primeiro pai (relevante em commits de merge, que têm dois) |

### Quem escreveu esta linha

```bash
$ git blame README.md
```

Mostra, linha a linha, qual commit a introduziu e quem foi o autor. O nome soa acusatório, mas o uso real é arqueológico: você quer entender por que uma linha estranha existe, acha o commit e lê a mensagem.

## Desfazendo coisas

Aqui é onde as pessoas se enrolam, então vamos por situação, não por comando. Antes de qualquer coisa: **rode `git status`**. Ele frequentemente já sugere o comando certo.

### Situação 1: editei um arquivo e quero jogar a edição fora

```bash
$ git restore README.md
```

O arquivo volta a ser exatamente como está no último commit. Isso é destrutivo e sem volta: a edição não estava no histórico, então não há de onde recuperar. E não adianta procurar na Lixeira do Windows, porque o Git sobrescreve o arquivo em vez de apagá-lo. Confira com `git diff` antes.

### Situação 2: fiz `git add` sem querer

```bash
$ git restore --staged README.md
```

Tira do stage e mantém a edição no arquivo. Nada é perdido.

> Você vai encontrar `git checkout -- arquivo` e `git reset HEAD arquivo` nesses dois casos em tutoriais antigos. Funcionam igual. Desde a versão 2.23 o Git introduziu `restore` e `switch` justamente para separar responsabilidades que estavam todas amontoadas no `checkout`. Use os novos.

### Situação 3: a mensagem do commit ficou errada

```bash
$ git commit --amend -m "Mensagem corrigida"
```

Também serve para incluir um arquivo esquecido no último commit:

```bash
$ git add arquivo-esquecido.txt
$ git commit --amend --no-edit
```

O `--no-edit` mantém a mensagem que já estava lá.

> **Regra de ouro** - o `--amend` não edita o commit, ele cria um commit novo no lugar do antigo, com hash diferente. Se o commit original já foi enviado para o servidor e outras pessoas baixaram, você acabou de criar uma divergência no histórico delas. **Só use `--amend` em commits que ainda não saíram da sua máquina**. Vale para qualquer comando que reescreve histórico.

### Situação 4: quero desfazer um commit que já está publicado

```bash
$ git revert bdd3935
```

O `revert` não apaga nada. Ele cria um **novo commit** que aplica o inverso do commit indicado. O histórico continua contando a verdade: "isso foi feito, e depois foi desfeito". É a forma segura e a única aceitável em branches compartilhadas.

### Situação 5: quero apagar commits locais que ainda não publiquei

```bash
$ git reset --soft HEAD~1    # desfaz o commit, mantém tudo no stage
$ git reset --mixed HEAD~1   # desfaz o commit e o stage, mantém os arquivos (padrão)
$ git reset --hard HEAD~1    # desfaz tudo, inclusive suas edições
```

A diferença entre os três, na prática:

| Modo | Histórico | Stage | Seus arquivos |
|------|-----------|-------|---------------|
| `--soft` | volta | preservado | preservados |
| `--mixed` | volta | limpo | preservados |
| `--hard` | volta | limpo | **sobrescritos** |

O `--soft` é ótimo para reagrupar: você fez três commits bagunçados, desfaz os três e refaz como um só, bem escrito.

O `--hard` é a única forma comum de perder trabalho no Git de verdade. Ele não pergunta nada, não mostra caixa de diálogo de confirmação e não manda nada para a Lixeira. Antes de digitar, pare e confirme se você não quer só um `restore` em um arquivo específico.

### Situação 6: preciso pausar o que estou fazendo agora

Chegou um chamado urgente e seu trabalho está pela metade, sem condições de virar commit:

```bash
$ git stash                  # guarda as mudanças e limpa o diretório de trabalho
$ git stash list             # lista o que está guardado
stash@{0}: WIP on main: bdd3935 Adiciona tarefa de merge
$ git stash pop              # devolve as mudanças e remove da pilha
$ git stash apply            # devolve mas mantém na pilha
$ git stash drop             # descarta
```

Por padrão o stash ignora arquivos não rastreados. Para incluir, use `git stash -u`.

Use o stash como bolso, não como gaveta. Stash com trinta itens de dois meses atrás é trabalho esquecido que ninguém vai recuperar.

## `git reflog`: o botão de emergência

Este comando salva carreiras. O Git mantém um registro de todos os lugares por onde o HEAD passou nos últimos 90 dias (padrão), inclusive posições que não existem mais em nenhuma branch.

```bash
$ git reflog
bdd3935 HEAD@{0}: reset: moving to HEAD~1
4b86e52 HEAD@{1}: commit: Adiciona secao de tarefas
3226fbd HEAD@{2}: commit: Cria README do projeto
```

Fez um `reset --hard` e perdeu três commits? Ache o hash anterior no reflog e volte:

```bash
$ git reset --hard 4b86e52
```

O commit "apagado" continuava lá o tempo todo. O que sumiu foi a referência para ele. Isso vale como regra geral: **depois que algo virou commit, é muito difícil perder de vez**. O que não virou commit, o Git não tem como salvar. É mais um argumento para commitar com frequência.

## Mão na massa

Use o repositório `lista-de-tarefas` do módulo anterior. O objetivo aqui é errar de propósito e consertar:

1. Rode `git log --oneline --graph --decorate --all` e depois `git show HEAD --stat`.
2. Edite o `README.md`, confira com `git diff` e descarte com `git restore`. Confirme que voltou.
3. Edite de novo, dê `git add`, mude de ideia e tire do stage com `git restore --staged`. Confirme que a edição continua no arquivo.
4. Faça um commit com a mensagem propositalmente errada `commit teste`. Corrija com `git commit --amend`.
5. Faça dois commits pequenos. Junte os dois em um só com `git reset --soft HEAD~2` seguido de um novo commit com mensagem decente.
6. Crie um commit qualquer, reverta com `git revert` e observe no log que agora existem os dois commits: o original e o de reversão.
7. Rode `git reflog` e leia a trilha das suas próprias operações. Guarde este comando; um dia você vai precisar dele às onze da noite.

**Checkpoint**: você consegue explicar sem olhar a diferença entre `revert` e `reset`, e entre `--soft` e `--hard`.

---

Anterior: [Módulo 03](03-ciclo-basico.md) · Próximo: [Módulo 05 - Branches e merge](05-branches-e-merge.md)
