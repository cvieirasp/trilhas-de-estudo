# Módulo 03 - O ciclo básico

O trabalho diário com Git é um loop curto: editar, conferir, preparar, confirmar. Este módulo percorre esse loop com um projeto de verdade que você vai criar agora e continuar usando até o fim do guia.

## Criando o repositório

Crie a pasta e inicialize:

Abra o Git Bash dentro de `C:\Projetos` (botão direito na pasta > **Git Bash Here**) e rode:

```bash
$ mkdir lista-de-tarefas
$ cd lista-de-tarefas
$ git init
Initialized empty Git repository in C:/Projetos/lista-de-tarefas/.git/
```

O Git Bash mostra o caminho do Windows com barras normais. É o mesmo `C:\Projetos\lista-de-tarefas` que você vê no Explorer.

O `git init` cria a pasta `.git`. Nada nos seus arquivos muda, e a partir de agora essa pasta é um repositório.

Confira que a pasta oculta está lá:

```bash
$ ls -a
.  ..  .git
```

> **Armadilha clássica** - nunca rode `git init` em `C:\Users\JohnDoe` nem na Área de Trabalho. O Git passaria a monitorar tudo: Downloads, Imagens, configurações de programas e, se a pasta estiver sincronizada, o OneDrive inteiro. Se acontecer, apague a `.git` recém-criada com `rm -rf .git` no Git Bash, de dentro da pasta errada.

## `git status`: o comando que você mais vai usar

Crie um arquivo:

```bash
$ echo "# Lista de Tarefas" > README.md
$ git status
On branch main

No commits yet

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	README.md

nothing added to commit but untracked files present (use "git add" to track)
```

Leia com calma, porque o Git está sendo bem didático aqui:

- `On branch main` - em que branch você está
- `No commits yet` - o repositório está vazio
- `Untracked files` - arquivos que o Git enxerga mas não acompanha
- A última linha, que sugere o próximo comando

Essa última parte é ótima para iniciantes: o `git status` quase sempre diz o que fazer em seguida. Antes de procurar no Google, leia a saída inteira.

> **Armadilha do PowerShell** - se você rodar `echo "texto" > arquivo.txt` no PowerShell em vez do Git Bash, o arquivo sai codificado em UTF-16 com um cabeçalho invisível. O Git enxerga isso como arquivo binário, o `git diff` para de mostrar as linhas e você perde a principal vantagem do versionamento. É mais um motivo para ficar no Git Bash enquanto estiver aprendendo.

## `git add`: preparando a mudança

```bash
$ git add README.md
$ git status --short
A  README.md
```

O `--short` (ou `-s`) dá uma visão compacta que fica melhor no dia a dia. A leitura é por coluna: a primeira posição é o estado no stage, a segunda é o estado no diretório de trabalho.

| Código | Significado |
|--------|-------------|
| `??` | Não rastreado |
| `A ` | Adicionado ao stage |
| ` M` | Modificado, mas ainda não preparado |
| `M ` | Modificado e preparado |
| `MM` | Preparado, e modificado de novo depois disso |
| `D ` | Apagado e preparado |

Formas de usar o `add`:

```bash
$ git add arquivo.txt          # um arquivo específico
$ git add src/                 # tudo dentro de uma pasta
$ git add *.md                 # por padrão de nome
$ git add .                    # tudo a partir da pasta atual
$ git add -p                   # escolhe pedaço por pedaço, interativamente
```

O `git add .` é o mais usado e o mais perigoso. Ele varre tudo, inclusive aquele arquivo de senha que você criou para testar. Antes de usar, rode `git status` e olhe a lista. O módulo 07 insiste nisso.

O `git add -p` merece atenção. Ele mostra cada trecho alterado e pergunta se entra ou não no commit. É a ferramenta de quem quer commits organizados quando fez três coisas ao mesmo tempo.

## `git commit`: gravando no histórico

```bash
$ git commit -m "Cria README do projeto"
[main (root-commit) 8629a28] Cria README do projeto
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
```

O que a saída diz: branch `main`, primeiro commit do repositório (`root-commit`), hash curto `8629a28`, um arquivo alterado com uma linha inserida.

O `-m` escreve a mensagem direto no comando. Se você omitir, o Git abre o editor configurado no módulo 01, e aí você pode escrever uma mensagem com título e corpo - que é o formato recomendado para mudanças que merecem explicação. O módulo 07 detalha como escrever essas mensagens.

Atalho útil, depois que você tem intimidade com o fluxo:

```bash
$ git commit -am "Corrige erro de digitação no título"
```

O `-a` prepara automaticamente todos os arquivos **já rastreados** que foram modificados. Ele ignora arquivos novos (untracked), então não substitui o `git add` em todos os casos.

## `git diff`: vendo exatamente o que mudou

Edite o README e crie um arquivo novo:

```bash
$ printf '# Lista de Tarefas\n\nProjeto de estudo de Git.\n\n## Tarefas\n\n- Estudar branches\n' > README.md
$ echo "rascunho" > notas.txt
$ git status
On branch main
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
	modified:   README.md

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	notas.txt

no changes added to commit (use "git add" and/or "git commit -a")
```

Agora veja o conteúdo da mudança:

```bash
$ git diff
diff --git a/README.md b/README.md
index d634dd7..03cd7ac 100644
--- a/README.md
+++ b/README.md
@@ -1,3 +1,7 @@
 # Lista de Tarefas
 
 Projeto de estudo de Git.
+
+## Tarefas
+
+- Estudar branches
```

Como ler:

- `a/README.md` é a versão antiga, `b/README.md` é a nova
- `@@ -1,3 +1,7 @@` significa: antes eram 3 linhas a partir da linha 1, agora são 7
- Linhas com `+` foram adicionadas, com `-` foram removidas, sem sinal são contexto

A distinção que confunde todo mundo no começo:

```bash
$ git diff             # trabalho vs stage: o que ainda não foi preparado
$ git diff --staged    # stage vs último commit: o que vai entrar no commit
$ git diff HEAD        # trabalho vs último commit: tudo que mudou desde o commit
```

Se você rodar `git diff` logo depois de `git add` em tudo, a saída vem vazia. Não é bug: não há nada pendente entre o diretório de trabalho e o stage. O que você quer nesse momento é `git diff --staged`.

## `.gitignore`: o que não deve entrar

Todo projeto gera lixo que não pertence ao histórico: dependências instaladas, arquivos de build, configurações da sua IDE, logs, e principalmente **segredos**. Crie um arquivo chamado `.gitignore` na raiz do repositório:

```gitignore
# Comentários começam com cerquilha

# Arquivos e pastas específicos
notas.txt
node_modules/
dist/

# Padrões
*.log
*.tmp

# Segredos: isso aqui é o mais importante deste arquivo
.env
*.key
credenciais.json

# Lixo do Windows
Thumbs.db
ehthumbs.db
desktop.ini
$RECYCLE.BIN/
*.lnk

# Executáveis e instaladores
*.exe
*.msi
*.dll

# Exceção: ignore tudo .txt, menos este
*.txt
!importante.txt
```

O `desktop.ini` e o `Thumbs.db` são criados pelo próprio Windows dentro das pastas, sem avisar. Se não estiverem no `.gitignore`, um dia eles aparecem no seu Pull Request e alguém vai comentar.

Regras:

- `nome/` com barra no fim casa apenas com diretórios
- `*` casa qualquer coisa menos a barra
- `!` no início nega uma regra anterior
- `/nome` casa só na raiz do repositório
- Linhas em branco e `#` são ignoradas

O `.gitignore` em si **deve** ser versionado. Ele faz parte do projeto e vale para o time todo.

> **Criando o arquivo no Windows** - o Explorer não deixa criar um arquivo que começa com ponto e não tem nome antes dele. Contorne de três jeitos: crie pelo Git Bash com `touch .gitignore`, crie pelo VS Code (File > New File), ou, no Bloco de Notas, salve com o nome entre aspas: `".gitignore"`. Cuidado também com a extensão escondida: o Windows oculta extensões conhecidas por padrão, e é assim que nasce o famoso `.gitignore.txt`, que não funciona. Ative **Extensões de nomes de arquivos** na aba Exibir do Explorer.

> **A pegadinha do .gitignore** - ele só afeta arquivos não rastreados. Se você já commitou o arquivo uma vez, colocá-lo no `.gitignore` depois não faz efeito. É preciso tirar do rastreamento primeiro:
> ```bash
> $ git rm --cached .env
> ```
> Isso remove do Git mas mantém o arquivo no seu disco. E lembre: o arquivo continua no histórico antigo. Se era uma senha, considere ela vazada e troque.

O site [gitignore.io](https://www.toptal.com/developers/gitignore) gera arquivos prontos por linguagem e ferramenta. O GitHub também mantém uma coleção em [github.com/github/gitignore](https://github.com/github/gitignore).

## Movendo e removendo

```bash
$ git rm arquivo.txt          # apaga do disco e prepara a remoção
$ git rm --cached arquivo.txt # tira do Git, mantém no disco
$ git mv antigo.txt novo.txt  # renomeia e já prepara a mudança
```

O `git mv` é açúcar sintático: ele faz um `mv` do sistema, um `git rm` do nome antigo e um `git add` do novo. Se você renomear pelo explorador de arquivos, o `git add .` resolve igual e o Git detecta a renomeação sozinho ao comparar o conteúdo.

## O loop completo

```
   editar  →  git status  →  git add  →  git status  →  git commit
      ^                                                      |
      |______________________________________________________|
```

Com o tempo isso vira automático e você para de pensar nas etapas. Enquanto não vira, rode o `git status` entre cada passo.

## Mão na massa

Monte o projeto que vai acompanhar o resto do guia:

1. Dentro de `C:\Projetos`, crie a pasta `lista-de-tarefas`, entre nela pelo Git Bash e rode `git init`. Confirme com `ls -a` que a pasta `.git` existe.
2. Crie um `README.md` com o título do projeto. Faça o primeiro commit com a mensagem `Cria README do projeto`.
3. Crie `tarefas.md` com três itens de lista e commite separadamente.
4. Crie um arquivo `.env` com o conteúdo `SENHA=123456` e um `.gitignore` que ignore o `.env`. Rode `git status` e confirme que o Git não enxerga mais o `.env`.
5. Commite o `.gitignore`.
6. Edite o `README.md`, rode `git diff` e leia a saída até entender cada linha.
7. Rode `git add README.md`, depois `git diff` (vem vazio) e `git diff --staged` (mostra a mudança). Entender essa diferença agora economiza horas de confusão depois.
8. Commite. Rode `git log --oneline` e veja seus quatro commits.

**Checkpoint**: `git log --oneline` mostra pelo menos 4 commits e `git status` diz `nothing to commit, working tree clean`.

---

Anterior: [Módulo 02](02-fundamentos-como-o-git-pensa.md) · Próximo: [Módulo 04 - Histórico e como desfazer](04-historico-e-desfazer.md)
