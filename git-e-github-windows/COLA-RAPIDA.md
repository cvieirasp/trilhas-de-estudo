# Cola rápida (Windows / Git Bash)

Organizada por situação, não por comando. Quando bater a dúvida, procure pelo problema.

## Configuração inicial no Windows

```bash
git config --global user.name "Seu Nome"
git config --global user.email "voce@exemplo.com"
git config --global init.defaultBranch main
git config --global core.editor "code --wait"
git config --global core.autocrlf true      # fim de linha CRLF/LF
git config --global core.longpaths true     # caminhos acima de 260 caracteres
git config --global core.quotepath false    # acentos legíveis na saída
git config --global credential.helper manager
git config --list --show-origin             # tudo que está configurado e de onde vem
git config --global --edit                  # abre o .gitconfig no editor
git help <comando>                          # manual completo, abre no navegador
git <comando> -h                            # resumo rápido
```

Arquivo global: `C:\Users\JohnDoe\.gitconfig`

## Navegação no Git Bash

```bash
pwd                        # onde estou (mostra /c/Projetos)
ls                         # lista arquivos
ls -a                      # inclui ocultos, como a pasta .git
cd /c/Projetos             # caminho absoluto no estilo Unix
cd ~                       # vai para C:\Users\JohnDoe
cd ..                      # sobe um nível
mkdir <pasta>              # cria pasta
touch .gitignore           # cria arquivo vazio (inclusive com ponto no início)
clip < arquivo.txt         # copia o conteúdo para a área de transferência
code .                     # abre a pasta atual no VS Code
clear                      # limpa a tela
```

Atalhos: `Tab` completa nomes, `Shift + Insert` cola, `q` sai do paginador do `git log`.

## Começando

```bash
git init                               # cria repositório na pasta atual
git clone <url>                        # copia um repositório existente
git clone <url> <pasta>                # copia com outro nome de pasta
```

## O dia a dia

```bash
git status                             # o estado de tudo
git status -s                          # versão compacta
git add <arquivo>                      # prepara um arquivo
git add .                              # prepara tudo (confira o status antes)
git add -p                             # escolhe trecho por trecho
git commit -m "mensagem"               # grava no histórico
git commit                             # abre o editor para mensagem longa
git commit -am "mensagem"              # add + commit (só arquivos já rastreados)
git diff                               # trabalho vs stage
git diff --staged                      # stage vs último commit
git diff HEAD                          # trabalho vs último commit
git rm <arquivo>                       # remove do disco e do Git
git rm --cached <arquivo>              # remove só do Git, mantém no disco
git mv <antigo> <novo>                 # renomeia
```

## Histórico

```bash
git log                                # completo
git log --oneline                      # uma linha por commit
git log --oneline --graph --decorate --all   # a árvore inteira
git log -5                             # os 5 últimos
git log --author="Ana"
git log --since="2 weeks ago"
git log --grep="login"                 # busca na mensagem
git log -S "senha"                     # busca no conteúdo alterado
git log -- <arquivo>                   # commits que tocaram o arquivo
git show <hash>                        # detalhes de um commit
git blame <arquivo>                    # quem escreveu cada linha
git reflog                             # tudo por onde o HEAD passou
```

## Desfazendo

| Quero... | Comando |
|----------|---------|
| Descartar edição não preparada | `git restore <arquivo>` |
| Tirar do stage, mantendo a edição | `git restore --staged <arquivo>` |
| Corrigir a mensagem do último commit | `git commit --amend -m "nova"` |
| Incluir arquivo esquecido no último commit | `git add <arq>` e `git commit --amend --no-edit` |
| Desfazer commit já publicado | `git revert <hash>` |
| Apagar commit local, guardando as mudanças no stage | `git reset --soft HEAD~1` |
| Apagar commit local, guardando os arquivos | `git reset --mixed HEAD~1` |
| Apagar commit local e as mudanças | `git reset --hard HEAD~1` (destrutivo) |
| Recuperar algo que sumiu | `git reflog` e `git reset --hard <hash>` |
| Guardar trabalho pela metade | `git stash` / `git stash pop` |

> `--amend`, `reset` e `rebase` reescrevem histórico. Só em commits que ainda não saíram da sua
> máquina.

## Branches

```bash
git branch                             # lista as locais
git branch -a                          # locais e remotas
git branch -v                          # com o último commit de cada
git switch -c <nome>                   # cria e muda
git switch <nome>                      # muda
git switch -                           # volta para a anterior
git branch -d <nome>                   # apaga (já mesclada)
git branch -D <nome>                   # apaga à força
git branch -m <novo-nome>              # renomeia a atual
git branch --merged                    # quais já foram mescladas
```

## Merge e conflitos

```bash
git merge <branch>                     # traz a branch para a atual
git merge --no-ff <branch>             # força commit de merge
git merge --abort                      # cancela e volta atrás
git status                             # lista os arquivos em conflito
git checkout --ours <arquivo>          # fica com a versão da branch atual
git checkout --theirs <arquivo>        # fica com a versão que chega
git add <arquivo>                      # marca como resolvido
git commit                             # conclui o merge
```

Marcadores no arquivo em conflito:

```
<<<<<<< HEAD
versão da branch atual
=======
versão da branch que chega
>>>>>>> nome-da-branch
```

Sempre apague as três linhas de marcação antes de commitar.

## Remotos

```bash
git remote -v                          # lista os remotos
git remote add origin <url>
git remote show origin                 # detalhes e estado de sincronia
git push -u origin main                # primeira publicação da branch
git push                               # publica (após o -u)
git push origin --tags                 # envia as tags
git fetch                              # baixa sem integrar
git fetch --prune                      # baixa e limpa referências mortas
git pull                               # fetch + merge
git pull --rebase                      # fetch + rebase
```

## Tags

```bash
git tag                                # lista
git tag -a v1.0.0 -m "descrição"       # cria tag anotada
git show v1.0.0
git push origin v1.0.0
```

## Notação de commits

| Escrita | Significado |
|---------|-------------|
| `HEAD` | commit atual |
| `HEAD~1`, `HEAD~` | o pai |
| `HEAD~3` | três commits atrás |
| `HEAD^` | primeiro pai |
| `main..origin/main` | o que existe em `origin/main` e não em `main` |
| `abc1234` | hash curto de um commit |

## Códigos do `git status -s`

| Código | Significado |
|--------|-------------|
| `??` | não rastreado |
| `A ` | novo, preparado |
| ` M` | modificado, não preparado |
| `M ` | modificado e preparado |
| `MM` | preparado e modificado de novo |
| `D ` | apagado e preparado |
| `R ` | renomeado |
| `UU` | conflito nos dois lados |

## Emergências

**"Fiz merge errado e ainda não commitei"**
`git merge --abort`

**"Dei reset --hard e perdi commits"**
`git reflog`, ache o hash, `git reset --hard <hash>`

**"Meu push foi recusado"**
`git pull`, resolva o que vier, `git push`. Nunca `--force` em branch compartilhada.

**"Estou na branch errada e já editei"**
`git stash`, `git switch <branch-certa>`, `git stash pop`

**"Commitei uma senha"**
Revogue e troque a credencial primeiro. Só depois limpe o histórico com `git filter-repo` ou BFG.

**"Não sei o que está acontecendo"**
`git status` e leia a saída inteira. Ela quase sempre sugere o comando certo.

## Emergências específicas do Windows

**"O diff mostra o arquivo inteiro alterado e eu não mexi nele"**
Fim de linha. `git config --global core.autocrlf true` e combine um `.gitattributes` com o time.

**"Filename too long"**
`git config --global core.longpaths true`

**"Permission denied / Unlink of file failed ao trocar de branch"**
Algum programa está com o arquivo aberto. Feche o Excel, a IDE ou o servidor de desenvolvimento e repita o comando.

**"O login do GitHub parou de funcionar"**
Painel de Controle > Gerenciador de Credenciais > Credenciais do Windows. Apague a entrada `git:https://github.com` e faça um `git push` para logar de novo.

**"Meu .gitignore não funciona"**
Provavelmente ele se chama `.gitignore.txt`. Ative **Extensões de nomes de arquivos** na aba Exibir do Explorer e renomeie.

**"O repositório está lento ou dando erro estranho"**
Ele está no OneDrive ou o antivírus está varrendo a pasta `.git`. Mova para `C:\Projetos` e adicione a exclusão no Windows Defender.
