# Módulo 05 - Branches e merge

Branches são a razão de o Git ter vencido os concorrentes. Nos sistemas antigos, criar uma ramificação copiava o projeto inteiro e demorava minutos. No Git é um arquivo com 41 bytes e acontece instantaneamente. Isso mudou a forma de trabalhar: em vez de evitar ramificações, os times passaram a criar uma para cada tarefa.

## Recapitulando o modelo

Branch é um ponteiro para um commit. O HEAD é um ponteiro para a branch atual.

```
                     HEAD
                       |
                       v
                     main
                       |
                       v
  9004cf8  <----  2e650b5
```

Ao criar uma nova branch, você cria outro ponteiro para o mesmo commit:

```
                     HEAD
                       |
                       v
                     main   feature/login
                       \       /
                        v     v
  9004cf8  <----------- 2e650b5
```

Nada foi copiado. As duas branches são o mesmo código até alguém commitar.

## Comandos de branch

```bash
$ git branch                       # lista as branches locais; a atual tem *
$ git branch -v                    # lista com o último commit de cada uma
$ git branch feature/login         # cria, mas não muda para ela
$ git switch feature/login         # muda para uma branch existente
$ git switch -c feature/login      # cria e já muda (o mais usado)
$ git switch -                     # volta para a branch anterior
$ git branch -d feature/login      # apaga (só se já foi mesclada)
$ git branch -D feature/login      # apaga à força, mesmo sem merge
$ git branch -m nome-novo          # renomeia a branch atual
```

```bash
$ git branch -v
  feature/login ce2bb65 Adiciona tela de login
* main          edf944d Merge da branch feature/login
```

Você vai ver `git checkout -b` em material mais antigo. Faz o mesmo que `git switch -c`. O `switch` existe desde a versão 2.23 e é mais claro, porque o `checkout` acumulava funções demais.

> **Antes de trocar de branch** - o Git exige que o diretório de trabalho esteja limpo, ou que as mudanças não conflitem com a branch de destino. Se ele reclamar, ou você commita, ou usa `git stash`.

> **Trocar de branch com arquivos abertos** - no Windows, um arquivo aberto por outro programa pode ficar travado e o Git falha com `Permission denied` ou `Unlink of file failed`. Os suspeitos de sempre são o Excel com uma planilha aberta, um servidor de desenvolvimento rodando, e o antivírus varrendo a pasta. Feche o programa e repita o comando.

> **Cuidado com maiúsculas** - o sistema de arquivos do Windows não diferencia `Login.js` de `login.js`, mas o Git diferencia. Renomear um arquivo só trocando a caixa das letras confunde o Git e gera um estado estranho no repositório. Se precisar fazer isso, use `git mv Login.js login-temp.js` e depois `git mv login-temp.js login.js`, em dois commits.

## Como o Git resolve o merge

Você fez o trabalho na branch e quer trazer para a `main`. A direção importa: **você vai para a branch que recebe, e manda mesclar a que dá.**

```bash
$ git switch main
$ git merge feature/login
```

Existem dois cenários.

### Fast-forward

Se a `main` não recebeu nenhum commit novo desde que a branch nasceu, não há o que reconciliar. O Git só empurra o ponteiro da `main` para frente:

```
Antes:   A --- B --- C (main)
                       \
                        D --- E (feature)

Depois:  A --- B --- C --- D --- E (main, feature)
```

A saída diz `Fast-forward`. Não é criado commit de merge.

### Merge de três vias

Se as duas branches avançaram, o Git compara três pontos - o commit em comum mais recente (a base) e a ponta de cada branch - e cria um **commit de merge** com dois pais:

```bash
$ git merge feature/login
Merge made by the 'ort' strategy.
 login.txt | 1 +
 1 file changed, 1 insertion(+)
 create mode 100644 login.txt
```

```bash
$ git log --oneline --graph --decorate --all
*   edf944d (HEAD -> main) Merge da branch feature/login
|\  
| * ce2bb65 (feature/login) Adiciona tela de login
* | 2e650b5 Adiciona rodape
|/  
* 9004cf8 Cria estrutura inicial
```

Esse desenho é o histórico real de qualquer projeto com mais de uma pessoa. As duas linhas se separam e voltam a se juntar. (`ort` é o nome da estratégia de merge padrão desde a versão 2.34; você não precisa se preocupar com ela.)

Se quiser forçar um commit de merge mesmo quando um fast-forward seria possível, para deixar registrado que ali houve uma branch:

```bash
$ git merge --no-ff feature/login
```

Vários times adotam isso como padrão porque preserva o agrupamento das mudanças.

Depois do merge, a branch cumpriu seu papel:

```bash
$ git branch -d feature/login
Deleted branch feature/login (was ce2bb65).
```

Note que os **commits não são apagados**: eles agora fazem parte da `main`. O que sumiu foi o ponteiro.

## Conflitos

Um conflito acontece quando as duas branches alteraram **as mesmas linhas do mesmo arquivo**. O Git não chuta qual versão vale e transfere a decisão para você.

Isso não é um erro seu, não quebrou nada, e não é motivo para apagar o repositório e clonar de novo (sim, gente faz isso).

```bash
$ git merge feature/lista
Auto-merging README.md
CONFLICT (content): Merge conflict in README.md
Automatic merge failed; fix conflicts and then commit the result.
```

```bash
$ git status --short
UU README.md
```

`UU` significa "unmerged" dos dois lados. Abra o arquivo:

```
# Lista de Tarefas

<<<<<<< HEAD
- Pagar conta de luz
=======
- Comprar pao
>>>>>>> feature/lista
```

A leitura dos marcadores:

- Entre `<<<<<<< HEAD` e `=======` está a versão da **branch atual** (onde você está)
- Entre `=======` e `>>>>>>> feature/lista` está a versão da **branch que chega**

### Resolvendo

1. Abra o arquivo e edite até ele ficar como deve ficar. Você pode ficar com um lado, com o outro, com os dois ou escrever algo novo.
2. **Apague as linhas de marcação** `<<<<<<<`, `=======` e `>>>>>>>`. Esquecer isso e commitar é o erro número um de iniciante, e o arquivo vai quebrado para o repositório.
3. Marque como resolvido e finalize:

```bash
$ git add README.md
$ git commit
```

O Git já sugere uma mensagem de merge pronta; pode aceitar.

No exemplo acima, o resultado provavelmente seria manter os dois itens:

```
# Lista de Tarefas

- Pagar conta de luz
- Comprar pao
```

### Ferramentas e escapatórias

```bash
$ git diff                      # durante o conflito, mostra os dois lados
$ git merge --abort             # cancela o merge e volta ao estado anterior
$ git checkout --ours arq.txt   # fica com a versão da branch atual
$ git checkout --theirs arq.txt # fica com a versão da branch que chega
```

O `git merge --abort` é o botão de pânico. Se o conflito for grande demais e você quiser respirar antes, use sem culpa.

O VS Code mostra conflitos com botões ("Accept Current Change", "Accept Incoming Change", "Accept Both Changes"). É a forma mais confortável de resolver no Windows e o VS Code já vem integrado ao Git. Ainda assim, entenda os marcadores primeiro: um dia você vai resolver conflito num servidor por SSH, sem interface gráfica.

Para abrir o arquivo em conflito direto do terminal, se o VS Code estiver no PATH:

```bash
$ code README.md
```

Não resolva conflito no Bloco de Notas. Ele bagunça as quebras de linha de arquivos que vieram com LF e você troca um problema por outro.

### Como ter menos conflitos

- Branches curtas. Uma branch que vive duas semanas acumula divergência.
- Atualize sua branch com frequência a partir da `main`.
- Commits pequenos e focados.
- Combine com o time quem mexe em quê nos arquivos mais disputados.

## Uma palavra sobre rebase

Existe outra forma de integrar branches:

```bash
$ git switch feature/login
$ git rebase main
```

Em vez de criar um commit de merge, o `rebase` pega os seus commits e os reaplica em cima da ponta da `main`, produzindo um histórico em linha reta. Fica mais bonito de ler.

O custo: reaplicar significa **criar commits novos, com hashes novos**. É reescrita de histórico. Daí a regra que a documentação do Git repete e que vale a pena decorar:

> **Nunca faça rebase de commits que já foram publicados e que outras pessoas possam ter baixado.**

Em branch pessoal, antes do push, rebase é seguro e útil. Em branch compartilhada, você transforma o histórico dos colegas num quebra-cabeças. Se você está começando, use `merge`. O rebase pode esperar até você estar confortável com o resto.

## Mão na massa

No repositório `lista-de-tarefas`:

1. Crie a branch `feature/prioridades` com `git switch -c`. Confirme com `git branch`.
2. Adicione um arquivo `prioridades.md` e faça dois commits nessa branch.
3. Volte para a `main` (`git switch main`) e note que o `prioridades.md` sumiu da pasta. Ele não foi apagado: ele não existe nesta branch. Isso costuma assustar na primeira vez.
4. Ainda na `main`, edite o `README.md` e commite.
5. Mescle com `git merge feature/prioridades`. Veja o grafo com `git hist`.
6. Apague a branch com `git branch -d`.
7. **Crie um conflito de propósito**: crie a branch `feature/titulo`, mude a primeira linha do `README.md` e commite. Volte para a `main`, mude a mesma linha de outro jeito e commite. Rode o merge.
8. Resolva o conflito à mão, apague os marcadores, `git add`, `git commit`. Confira o grafo.
9. Repita o passo 7 e, dessa vez, use `git merge --abort` só para ver o estado voltar ao normal.

**Checkpoint**: você provocou um conflito, resolveu e sobreviveu. Isso é mais experiência prática de Git do que muita gente tem no primeiro emprego.

---

Anterior: [Módulo 04](04-historico-e-desfazer.md) · Próximo: [Módulo 06 - GitHub e repositórios remotos](06-github-e-remotos.md)
