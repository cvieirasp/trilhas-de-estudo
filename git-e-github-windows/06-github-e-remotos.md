# Módulo 06 - GitHub e repositórios remotos

Até aqui tudo aconteceu na sua máquina. Agora entra a parte de colaboração: sincronizar seu repositório com uma cópia hospedada em outro lugar.

## O que é um remote

Um **remote** é um apelido para o endereço de outro repositório. O nome convencional do principal é `origin`, mas é só convenção: poderia ser `servidor`, `github` ou `casa`.

```bash
$ git remote -v
origin  https://github.com/ana/lista-de-tarefas.git (fetch)
origin  https://github.com/ana/lista-de-tarefas.git (push)
```

Aparece duas vezes porque o Git permite endereços diferentes para baixar e para enviar. Na prática são iguais.

```bash
$ git remote add origin <url>      # associa um remote
$ git remote remove origin         # remove a associação
$ git remote rename origin upstream
$ git remote show origin           # detalhes: branches, sincronia
```

## Criando a conta e o repositório

1. Crie a conta em [github.com](https://github.com). Pense no nome de usuário com carinho: ele vira parte da URL do seu portfólio e trocar depois dá trabalho.
2. Ative a autenticação em dois fatores. Hoje o GitHub exige para quem contribui com código.
3. No canto superior direito, **New repository**.
4. Preencha o nome (`lista-de-tarefas`), uma descrição curta, escolha **Public** ou **Private**.
5. **Não marque** "Add a README file" se você vai enviar um repositório que já existe na sua máquina. Marcar cria um commit inicial no servidor que não existe localmente, e o primeiro push vai reclamar de históricos não relacionados.

## Autenticação no Windows

O GitHub não aceita mais a senha da conta na linha de comando desde agosto de 2021. No Windows você tem dois caminhos, e o primeiro é bem mais simples.

### Caminho 1: HTTPS com o Git Credential Manager (recomendado para começar)

O Git for Windows já instala o **Git Credential Manager (GCM)**, e ele resolve tudo sozinho. Na primeira vez que você fizer `git push` para um repositório do GitHub, abre uma janela do Windows com a opção de entrar pelo navegador. Você faz login, autoriza, e pronto.

A credencial fica guardada no **Gerenciador de Credenciais do Windows** (Painel de Controle > Contas de Usuário > Gerenciador de Credenciais > Credenciais do Windows). Se um dia você precisar trocar de conta ou o login parar de funcionar, é ali que você apaga a entrada `git:https://github.com` e recomeça.

Confirme que o GCM está configurado:

```bash
$ git config --global credential.helper
manager
```

Se quiser gerar um token manualmente em vez de usar o navegador (útil em máquina corporativa que bloqueia o pop-up), vá em Settings > Developer settings > Personal access tokens no GitHub, escolha o escopo `repo` e defina uma validade. Quando o Git pedir a senha no terminal, **cole o token no lugar dela**. O token aparece uma única vez; se perder, revogue e gere outro.

> Ao colar no Git Bash, use `Shift + Insert` ou o botão direito do mouse. O `Ctrl + V` costuma não funcionar. E não se assuste: a senha não aparece enquanto você digita, nem em asteriscos.

### Caminho 2: SSH com chave

Mais confortável depois que está montado, e obrigatório em alguns ambientes corporativos. Você gera um par de chaves, entrega a pública ao GitHub e a privada nunca sai da sua máquina.

No Git Bash:

```bash
$ ssh-keygen -t ed25519 -C "johndoe@exemplo.com"
```

Aceite o caminho padrão, que no Windows é `C:\Users\JohnDoe\.ssh\id_ed25519`, e defina uma senha para a chave. Depois copie a chave **pública** direto para a área de transferência:

```bash
$ clip < ~/.ssh/id_ed25519.pub
```

O `clip` é um utilitário do próprio Windows e evita erro de cópia manual. Se preferir ver o conteúdo na tela, use `cat ~/.ssh/id_ed25519.pub`.

No GitHub: Settings > SSH and GPG keys > New SSH key, cole e salve. Teste:

```bash
$ ssh -T git@github.com
Hi John! You've successfully authenticated, but GitHub does not provide shell access.
```

Para não digitar a senha da chave a cada operação, o Windows tem um serviço de agente SSH. No PowerShell **como administrador**:

```powershell
PS> Set-Service ssh-agent -StartupType Automatic
PS> Start-Service ssh-agent
```

Depois, no Git Bash:

```bash
$ ssh-add ~/.ssh/id_ed25519
```

> Nunca compartilhe o arquivo sem `.pub` (a chave privada). É o equivalente à sua senha. E não guarde a pasta `.ssh` no OneDrive.

## Enviando o projeto pela primeira vez

Com o repositório vazio criado no GitHub:

```bash
$ git remote add origin https://github.com/johndoe/lista-de-tarefas.git
$ git branch -M main
$ git push -u origin main
```

O que cada linha faz:

- `remote add origin <url>` - registra o endereço
- `branch -M main` - garante que a branch se chama `main` (renomeia se estiver como `master`)
- `push -u origin main` - envia e **estabelece o rastreamento** entre a sua `main` local e a
  `origin/main` remota

O `-u` (ou `--set-upstream`) só é necessário na primeira vez. Depois disso, `git push` e `git pull` sem argumentos já sabem para onde ir.

Atualize a página do GitHub. Seu projeto está lá, com o histórico completo.

## Clonando um repositório existente

```bash
$ git clone https://github.com/johndoe/lista-de-tarefas.git
$ cd lista-de-tarefas
```

O `clone` cria a pasta, baixa o histórico inteiro, configura o `origin` e já deixa você na branch padrão. Não precisa de `git init` depois.

```bash
$ git clone <url> nome-da-pasta   # clona em uma pasta com outro nome
```

## Fetch, pull e push

Este trio é a fonte de metade da confusão de iniciante, então vale devagar.

**`git fetch`** baixa as novidades do servidor e **não altera** seus arquivos nem sua branch. Depois do fetch, você tem localmente uma referência chamada `origin/main` que representa o estado do servidor. Sua `main` continua onde estava.

```bash
$ git fetch origin
$ git log --oneline main..origin/main    # o que existe lá e não aqui
$ git diff main origin/main              # a diferença em conteúdo
```

**`git pull`** é `fetch` seguido de `merge`. Baixa e já integra na sua branch atual.

```bash
$ git pull origin main
$ git pull                 # se o rastreamento já está configurado
```

**`git push`** envia seus commits locais para o servidor.

```bash
$ git push
$ git push origin feature/login    # publica uma branch nova
```

A recomendação prática: quando estiver em dúvida, use `fetch` primeiro e olhe o que chegou antes de integrar. `pull` às cegas em um repositório com muita gente às vezes traz um merge que você não esperava.

### Quando o push é recusado

```
! [rejected]        main -> main (fetch first)
error: failed to push some refs
```

Isso quer dizer que alguém publicou commits que você não tem. A correção:

```bash
$ git pull            # traz e integra (pode gerar conflito, resolva)
$ git push            # agora vai
```

**Não** resolva isso com `git push --force`. O force sobrescreve o histórico do servidor e apaga o trabalho dos outros. Existe uma versão menos agressiva, `--force-with-lease`, que falha se alguém publicou algo desde a sua última sincronização, mas ainda assim é ferramenta para quem sabe o que está fazendo, em branches pessoais.

## Branches remotas

```bash
$ git branch -a           # locais e remotas
* main
  remotes/origin/main
  remotes/origin/feature/login
```

`origin/main` é a sua fotografia local de onde a `main` do servidor estava na última vez que você sincronizou. Ela só se atualiza com `fetch`, `pull` ou `push`. Se você acha que o servidor mudou, dê `git fetch` antes de tirar conclusões.

Para trabalhar em uma branch que existe no servidor mas não na sua máquina:

```bash
$ git switch feature/login
```

O Git detecta que existe uma `origin/feature/login` e cria a branch local rastreando ela.

## Tags e releases

Tags marcam pontos importantes, geralmente versões:

```bash
$ git tag -a v1.0.0 -m "Primeira versão estável"
$ git tag                       # lista
$ git show v1.0.0
$ git push origin v1.0.0        # tags não vão no push normal
$ git push origin --tags        # envia todas
```

No GitHub, uma tag pode virar uma **Release** com notas e arquivos anexados.

## O fluxo de contribuição: fork e Pull Request

Isso é do GitHub, não do Git. É como você contribui com um projeto no qual não tem permissão de escrita, e também como a maioria dos times revisa código internamente.

**Fork** é uma cópia do repositório de outra pessoa dentro da sua conta. Botão "Fork" no canto superior direito.

**Pull Request (PR)** é o pedido: "revisem estas mudanças e, se concordarem, incorporem". No GitLab o mesmo conceito se chama Merge Request.

O ciclo completo:

```bash
# 1. Fork pelo site, depois clone o SEU fork
$ git clone https://github.com/johndoe/projeto-alheio.git
$ cd projeto-alheio

# 2. Aponte para o repositório original, para conseguir atualizações
$ git remote add upstream https://github.com/dono-original/projeto-alheio.git

# 3. Branch para a sua contribuição
$ git switch -c corrige-erro-no-readme

# 4. Trabalhe e commite
$ git add .
$ git commit -m "Corrige link quebrado na documentacao"

# 5. Publique no seu fork
$ git push -u origin corrige-erro-no-readme
```

Ao abrir o GitHub depois do push, aparece um botão "Compare & pull request". Clique, escreva um título claro e uma descrição explicando **o que** mudou e **por quê**. Se o projeto tiver um `CONTRIBUTING.md`, leia antes.

Para manter seu fork atualizado com o original:

```bash
$ git fetch upstream
$ git switch main
$ git merge upstream/main
$ git push origin main
```

### O que acontece na revisão

Outras pessoas comentam linhas específicas, pedem mudanças ou aprovam. Se pedirem ajustes, você commita na mesma branch e dá push: o PR se atualiza sozinho. Quando aprovado, alguém clica em "Merge pull request".

Encare comentários de revisão como técnicos, não pessoais. Todo mundo, inclusive gente com vinte anos de estrada, recebe pedidos de mudança.

## Um aviso sobre o GitHub Desktop

Existe um aplicativo oficial, o GitHub Desktop, que é bom e roda bem no Windows. Ele é ótimo para visualizar diffs e resolver merge com o mouse. Instale se quiser, mas continue fazendo os exercícios pelo terminal: quando um push for recusado ou um rebase travar no meio, é o terminal que vai te dar a mensagem de erro completa e o comando para sair da situação.

## Outros recursos do GitHub que vale conhecer

- **Issues** - lista de bugs e tarefas, com discussão. Escrever `Closes #42` na mensagem de um commit fecha automaticamente a issue 42 quando o PR é mesclado.
- **README.md** - o cartão de visitas. O GitHub renderiza na página inicial do repositório.
- **LICENSE** - sem licença, tecnicamente ninguém tem permissão de usar seu código. MIT é a escolha permissiva mais comum.
- **Actions** - automação. Roda testes a cada push, publica versões, e por aí vai.
- **Projects** - quadro estilo kanban ligado às issues.

## Mão na massa

1. Crie sua conta no GitHub, ative o 2FA e faça o primeiro push deixando o Git Credential Manager cuidar do login. Depois, abra o Gerenciador de Credenciais do Windows e localize a entrada que foi criada.
2. Crie o repositório `lista-de-tarefas` no GitHub, sem README.
3. Conecte o seu repositório local e publique com `git push -u origin main`.
4. Edite o README **pela interface web** do GitHub e commite por lá. Depois rode `git pull` na sua máquina e veja a mudança chegar.
5. Crie uma branch local `feature/sobre`, adicione um arquivo, commite e publique com `git push -u origin feature/sobre`.
6. Abra um Pull Request da `feature/sobre` para a `main` no seu próprio repositório. Leia a aba "Files changed". Aprove e faça o merge.
7. Na sua máquina: `git switch main`, `git pull`, `git branch -d feature/sobre`.
8. Rode `git log --oneline --graph --all` e observe o merge do PR no histórico.
9. Releia a frase que você escreveu no módulo 00 sobre a diferença entre Git e GitHub. Mudaria alguma coisa agora?

**Checkpoint**: existe um repositório público no seu perfil, com histórico de commits e pelo menos um PR mesclado.

---

Anterior: [Módulo 05](05-branches-e-merge.md) · Próximo: [Módulo 07 - Boas práticas](07-boas-praticas.md)
