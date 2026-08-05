# Módulo 01 - Instalação e configuração no Windows

## Qual terminal usar

O Windows tem quatro janelas pretas que fazem coisas parecidas, e escolher a errada custa horas de confusão. Para este guia:

**Use o Git Bash.** Ele vem junto com a instalação do Git e traz um ambiente de linha de comando no estilo Unix. É o terminal em que praticamente toda documentação e todo tutorial de Git que você vai encontrar foi escrito, incluindo este.

Os outros três, para você saber o que são:

- **PowerShell** - o terminal moderno do Windows. O Git funciona nele, mas alguns comandos deste guia (`ls -a`, `cat`, `printf`) se comportam de outro jeito ou nem existem. Tem uma armadilha séria com redirecionamento de arquivos, explicada mais abaixo.
- **Prompt de Comando (CMD)** - o terminal antigo. Funciona, mas é o mais limitado. Evite.
- **WSL** - um Linux completo rodando dentro do Windows. Excelente ferramenta, mas é outro sistema de arquivos e outra instalação do Git. Deixe para depois de dominar o básico.

Um detalhe útil: instale também o **Windows Terminal** (grátis, na Microsoft Store). Ele é uma janela que hospeda qualquer um desses terminais em abas, com Git Bash incluído no menu suspenso.

## Instalação

### Opção 1: winget (mais rápido)

Se você tem Windows 10 ou 11 atualizado, abra o PowerShell e rode:

```powershell
winget install --id Git.Git -e --source winget
```

Isso instala com as opções padrão, que servem bem. Feche e abra o terminal depois.

### Opção 2: instalador gráfico

Baixe em [git-scm.com/download/win](https://git-scm.com/download/win) e execute. São muitas telas de opções e o padrão funciona, mas quatro delas merecem atenção:

**"Select Components"** - mantenha marcado `Windows Explorer integration` (`Git Bash Here` e `Git GUI Here`). Isso adiciona ao menu do botão direito do mouse a opção de abrir o Git Bash já dentro da pasta em que você clicou. Você vai usar isso todo dia.

**"Choosing the default editor used by Git"** - escolha **Visual Studio Code** se já tiver instalado, ou **Nano**. O padrão é o Vim, e sair do Vim sem saber como já virou piada de internet. (Se cair nele por acidente: `Esc`, depois digite `:q!` e `Enter`.)

**"Adjusting your PATH environment"** - mantenha a opção recomendada do meio, *Git from the command line and also from 3rd-party software*. Ela deixa o comando `git` disponível também no PowerShell e no VS Code.

**"Configuring the line ending conversions"** - mantenha *Checkout Windows-style, commit Unix-style line endings*. O porquê está explicado na seção sobre CRLF, mais adiante.

### Conferindo

Abra o Git Bash (menu Iniciar > Git Bash) e rode:

```bash
$ git --version
```

O sufixo `.windows.1` confirma que é a build para Windows. Qualquer versão 2.x recente serve.

Se aparecer `command not found`, feche e abra o terminal. Se persistir, a opção de PATH não foi marcada na instalação: rode o instalador de novo e escolha a opção do meio.

## Como o Git Bash enxerga o disco

O Git Bash traduz os caminhos do Windows para o estilo Unix. O `C:\Users\JohnDoe\Documentos` vira `/c/Users/JohnDoe/Documentos`. As duas formas funcionam nos comandos, mas as barras invertidas do Windows precisam de cuidado, então prefira as barras normais.

Comandos de navegação que você vai usar:

```bash
$ pwd                      # mostra onde você está
/c/Users/JohnDoe

$ ls                       # lista os arquivos
$ ls -a                    # lista incluindo os ocultos, como a pasta .git

$ cd Documentos            # entra numa pasta
$ cd ..                    # sobe um nível
$ cd ~                     # vai para C:\Users\JohnDoe
$ cd /c/Projetos           # caminho absoluto

$ mkdir meu-projeto        # cria pasta
$ clear                    # limpa a tela
```

Dica que economiza digitação: escreva as primeiras letras do nome da pasta e aperte `Tab`. O terminal completa sozinho.

Outra que evita erro: se o caminho tiver espaço no nome, coloque entre aspas. `cd "/c/Users/JohnDoe/Meus Documentos"`.

> **Onde guardar seus repositórios** - crie uma pasta simples e curta, tipo `C:\Projetos` ou `C:\dev`. Evite três lugares: a pasta do OneDrive (a sincronização briga com o Git e corrompe repositório), a Área de Trabalho dentro do OneDrive (que é o padrão em muitas máquinas, sem avisar) e caminhos muito longos com acento e espaço.

## Configurando sua identidade

Todo commit carrega um nome e um e-mail. O Git não valida esses dados, mas eles ficam gravados no histórico para sempre. Configure antes do primeiro commit:

```bash
$ git config --global user.name "John Doe"
$ git config --global user.email "johndoe@exemplo.com"
```

Use o mesmo e-mail da sua conta no GitHub, senão os commits aparecem lá como se fossem de um estranho.

> **Privacidade** - esse e-mail fica visível para qualquer pessoa que clone um repositório público. Se preferir não expor o pessoal, o GitHub oferece um endereço de encaminhamento no formato `12345678+usuario@users.noreply.github.com`, disponível em Settings > Emails. Use ele no `user.email`.

## Os três níveis de configuração

O `--global` é um dos três escopos possíveis. Os caminhos abaixo são os do Windows:

| Escopo | Flag | Onde fica | Vale para |
|--------|------|-----------|-----------|
| Sistema | `--system` | `C:\Program Files\Git\etc\gitconfig` | Todos os usuários da máquina |
| Global | `--global` | `C:\Users\JohnDoe\.gitconfig` | Todos os seus repositórios |
| Local | `--local` (padrão) | `.git\config` dentro do repositório | Só aquele repositório |

O mais específico vence. Se o global diz que você é "John Doe" e o local de um projeto diz "johndoe@exemplo.com", o local ganha ali. Isso serve para separar identidade pessoal e de trabalho na mesma máquina.

Para ver tudo e de onde cada valor veio:

```bash
$ git config --list --show-origin
```

Para abrir o arquivo global no editor:

```bash
$ git config --global --edit
```

## Ajustes obrigatórios no Windows

### Fim de linha: CRLF x LF

Esta é **a** particularidade do Windows no Git e a causa do problema mais comum em times mistos.

O Windows termina cada linha de arquivo de texto com dois caracteres invisíveis (CR + LF). Linux e macOS usam apenas um (LF). Sem tratamento, um projeto compartilhado entre sistemas mostra o arquivo inteiro como modificado toda vez que troca de máquina, e os diffs viram lixo.

A configuração correta no Windows:

```bash
$ git config --global core.autocrlf true
```

O que ela faz: converte para LF na hora de commitar e para CRLF na hora de trazer o arquivo para o disco. O histórico fica padronizado em LF, e você continua editando com CRLF no Bloco de Notas sem perceber nada.

Se em algum momento aparecer este aviso, ele é informativo e não é erro:

```
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it
```

Em projetos de time, o combinado é criar um arquivo `.gitattributes` na raiz do repositório para travar o comportamento para todo mundo, independente do sistema de cada um:

```gitattributes
* text=auto
*.bat text eol=crlf
*.ps1 text eol=crlf
*.sh text eol=lf
```

### Caminhos longos

O Windows tem um limite histórico de 260 caracteres para caminho de arquivo. Projetos com pastas aninhadas (`node_modules` é o campeão) estouram isso e o Git falha com `Filename too long`. Habilite o suporte:

```bash
$ git config --global core.longpaths true
```

### Nome da branch inicial

Historicamente a primeira branch se chamava `master`. Desde a versão 2.28 dá para escolher, e a convenção da indústria (e o padrão do GitHub) é `main`:

```bash
$ git config --global init.defaultBranch main
```

### Editor de texto

Se você não escolheu na instalação:

```bash
# VS Code (o --wait é obrigatório: faz o Git esperar você fechar a aba)
$ git config --global core.editor "code --wait"

# Nano, que mostra os atalhos na própria tela
$ git config --global core.editor "nano"
```

### Gerenciador de credenciais

O Git for Windows já instala o **Git Credential Manager**, que guarda seu token do GitHub no Gerenciador de Credenciais do Windows e abre uma janela de login na primeira vez. Confirme que está ativo:

```bash
$ git config --global credential.helper
manager
```

Se a saída vier vazia:

```bash
$ git config --global credential.helper manager
```

## Um alerta sobre acentos e cedilha

O terminal do Windows e o Git nem sempre concordam sobre codificação de caracteres. Nomes de arquivo e mensagens de commit com acento podem aparecer como `M\303\247` na saída de alguns comandos. Dois ajustes ajudam:

```bash
$ git config --global core.quotepath false
$ git config --global i18n.logOutputEncoding utf-8
```

Ainda assim, a recomendação prática é **evitar acento, cedilha e espaço em nomes de arquivo e de branch**. Não é frescura de purista: é o que evita dor de cabeça quando o projeto for para um servidor Linux, que é onde quase todo software roda.

## Atalhos (aliases)

Comandos que você digita cinquenta vezes por dia merecem apelido:

```bash
$ git config --global alias.st status
$ git config --global alias.br branch
$ git config --global alias.hist "log --oneline --graph --decorate --all"
```

Depois disso `git st` faz o mesmo que `git status`, e `git hist` desenha a árvore do projeto. Não crie apelidos demais no começo: você precisa dos comandos completos na memória antes de encurtar.

## Como pedir ajuda ao próprio Git

Toda a documentação oficial está instalada na sua máquina:

```bash
$ git help commit        # abre o manual completo no navegador
$ git commit -h          # resumo curto, direto no terminal
```

No Windows o `git help` abre uma página HTML no navegador padrão, o que é bem mais confortável de ler do que o manual em texto. O `-h` é o que você mais vai usar no dia a dia.

## Mão na massa

1. Instale o Git e confirme com `git --version` no Git Bash.
2. Crie a pasta `C:\Projetos` (pelo Explorer ou com `mkdir /c/Projetos`) e entre nela pelo terminal.
3. Clique com o botão direito dentro dessa pasta no Explorer e confirme que a opção **Git Bash Here** aparece.
4. Configure `user.name`, `user.email`, `core.autocrlf`, `core.longpaths` e `init.defaultBranch`.
5. Rode `git config --list --show-origin` e ache no meio da saída o caminho do seu `.gitconfig`.
6. Crie o alias `git hist`. Você vai usar bastante a partir do módulo 05.
7. Rode `git help config`, procure a seção sobre precedência dos arquivos e leia. Não precisa entender tudo; o objetivo é você se acostumar a abrir o manual.

**Checkpoint**: `git config user.name` devolve o seu nome e você sabe abrir o Git Bash dentro de qualquer pasta pelo botão direito.

---

Anterior: [Módulo 00](00-por-que-versionar.md) · Próximo: [Módulo 02 - Como o Git pensa](02-fundamentos-como-o-git-pensa.md)
