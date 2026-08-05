# Módulo 08 - Laboratório final

Aqui você constrói um repositório do zero até um Pull Request mesclado, usando tudo que viu nos módulos anteriores. Reserve entre uma e duas horas e faça de uma vez só, sem pular etapas.

O projeto é um "diário de estudos": um repositório com anotações do que você está aprendendo. É simples de propósito, porque o objetivo é praticar o Git, e no fim você fica com algo real no seu perfil.

Ao lado de cada etapa há uma pergunta de verificação. Se você não souber responder, volte ao módulo indicado antes de seguir.

---

## Parte 1 - Preparando o terreno

Abra o Git Bash dentro de `C:\Projetos` (botão direito na pasta > **Git Bash Here**):

```bash
$ mkdir diario-de-estudos
$ cd diario-de-estudos
$ git init
Initialized empty Git repository in C:/Projetos/diario-de-estudos/.git/
```

Crie os arquivos iniciais:

```bash
$ printf '# Diario de Estudos\n\nRegistro do que estou aprendendo em TI.\n' > README.md
$ mkdir anotacoes
$ echo "Anotacoes sobre Git virao aqui." > anotacoes/git.md
$ echo "SENHA_FALSA=123456" > .env
```

Crie o `.gitignore` com este conteúdo:

```gitignore
# Segredos
.env

# Windows
Thumbs.db
desktop.ini
*.lnk

# Editor
.vscode/
.vs/
```

Crie o arquivo com `touch .gitignore` no Git Bash e edite no VS Code. Se criar pelo Bloco de Notas, salve o nome entre aspas (`".gitignore"`) para o Windows não grudar um `.txt` no fim.

```bash
$ git status
```

**Verificação 1**: o `.env` aparece na saída do `git status`? (Se aparecer, algo está errado no `.gitignore`. Módulo 03.)

Primeiro commit:

```bash
$ git add README.md .gitignore anotacoes/
$ git status --short
$ git commit -m "Cria estrutura inicial do diario de estudos"
```

---

## Parte 2 - Construindo histórico

Faça três commits separados, um para cada mudança. Não junte tudo em um só; o ponto do exercício é praticar a separação.

**Commit A** - preencha o `anotacoes/git.md` com o que você aprendeu sobre as três áreas do Git. Escreva com suas palavras, mesmo que fique curto.

```bash
$ git add anotacoes/git.md
$ git commit -m "Adiciona anotacoes sobre as tres areas do Git"
```

**Commit B** - crie `anotacoes/terminal.md` com cinco comandos de terminal que você usa.

**Commit C** - adicione ao `README.md` uma seção "Como este diário é organizado".

```bash
$ git log --oneline
```

**Verificação 2**: você tem quatro commits, cada um com uma mensagem no modo imperativo que descreve uma única mudança? (Módulo 07.)

---

## Parte 3 - Praticando o desfazer

Provoque três situações e resolva cada uma:

1. Apague todo o conteúdo do `README.md` e salve. Recupere com `git restore README.md`.
2. Edite o `anotacoes/git.md`, rode `git add`, e tire do stage com `git restore --staged`. Confirme com `git status` que a edição continua no arquivo, apenas fora do stage. Depois commite normalmente.
3. Faça um commit com a mensagem `teste`. Corrija com `git commit --amend -m "..."` para algo descritivo.

```bash
$ git reflog
```

**Verificação 3**: você consegue apontar no reflog as operações que acabou de fazer? (Módulo 04.)

---

## Parte 4 - Branches e conflito

Crie uma branch e trabalhe nela:

```bash
$ git switch -c feature/metas
$ printf '# Metas\n\n- Terminar o guia de Git\n- Praticar todo dia\n' > metas.md
$ git add metas.md
$ git commit -m "Adiciona arquivo de metas de estudo"
```

Volte para a `main` e note que o `metas.md` não está lá:

```bash
$ git switch main
$ ls
```

(Se quiser conferir pelo Explorer, aperte `F5` na janela da pasta. O Windows às vezes demora para atualizar a listagem depois de uma troca de branch.)

**Verificação 4**: por que o arquivo sumiu, e onde ele está? (Módulo 05.)

Mescle:

```bash
$ git merge feature/metas
$ git log --oneline --graph --decorate --all
$ git branch -d feature/metas
```

Agora crie um conflito de propósito:

```bash
$ git switch -c feature/titulo
# altere a PRIMEIRA linha do README.md para "# Meu Diario de Estudos"
$ git commit -am "Renomeia titulo do diario"

$ git switch main
# altere a MESMA primeira linha para "# Diario de Aprendizado em TI"
$ git commit -am "Ajusta titulo do diario"

$ git merge feature/titulo
```

O Git vai recusar o merge automático. Abra o `README.md`, decida o título final, apague os marcadores `<<<<<<<`, `=======` e `>>>>>>>`, e finalize:

```bash
$ git add README.md
$ git commit
$ git branch -d feature/titulo
```

**Verificação 5**: o `README.md` está limpo, sem nenhum marcador de conflito sobrando? Abra o arquivo e confira linha por linha.

---

## Parte 5 - Publicando

Crie no GitHub um repositório chamado `diario-de-estudos`, **sem** README, e conecte:

```bash
$ git remote add origin git@github.com:SEU-USUARIO/diario-de-estudos.git
$ git remote -v
$ git push -u origin main
```

(Se estiver usando HTTPS em vez de SSH, a URL é `https://github.com/SEU-USUARIO/diario-de-estudos.git`.)

**Verificação 6**: abrindo o repositório no navegador, você vê o histórico completo na aba "commits" e o README renderizado na página inicial?

---

## Parte 6 - O ciclo de Pull Request

Este é o fluxo que você vai repetir todo dia no trabalho.

```bash
$ git switch -c docs/adiciona-secao-de-recursos
```

Adicione ao `README.md` uma seção "Recursos" com três links que te ajudaram a estudar. Commite e publique:

```bash
$ git add README.md
$ git commit -m "Adiciona secao de recursos no README"
$ git push -u origin docs/adiciona-secao-de-recursos
```

No GitHub:

1. Clique em "Compare & pull request"
2. Escreva um título claro
3. Na descrição, explique o que mudou e por quê
4. Abra o PR e leia a aba "Files changed" com atenção, como se estivesse revisando o trabalho de outra pessoa
5. Deixe um comentário em uma linha específica do diff, só para conhecer a ferramenta
6. Faça o merge e marque a opção de apagar a branch

Sincronize sua máquina:

```bash
$ git switch main
$ git pull
$ git branch -d docs/adiciona-secao-de-recursos
$ git fetch --prune
$ git log --oneline --graph --decorate --all
```

**Verificação 7**: sua `main` local tem o commit do PR, e a branch antiga não aparece mais nem em `git branch` nem em `git branch -a`.

---

## Parte 7 - Simulando o mundo real

Duas situações que acontecem toda semana em qualquer equipe.

### Alguém mudou algo enquanto você trabalhava

Edite o `README.md` **pela interface web do GitHub** e commite por lá. Isso simula um colega publicando enquanto você estava distraído. Agora, na sua máquina, faça uma edição local no mesmo arquivo e tente publicar:

```bash
$ git commit -am "Edicao local no README"
$ git push
```

O push será recusado. Resolva do jeito certo:

```bash
$ git pull
# resolva o conflito, se houver
$ git push
```

### Uma mudança publicada precisa ser desfeita

```bash
$ git log --oneline
$ git revert <hash-de-algum-commit>
$ git push
```

**Verificação 8**: o commit original e o commit de reversão estão os dois no histórico. Por que `revert` e não `reset` neste caso? (Módulo 04.)

---

## Parte 8 - Marcando a versão

```bash
$ git tag -a v1.0.0 -m "Primeira versao do diario de estudos"
$ git push origin v1.0.0
```

No GitHub, vá em Releases e crie uma release a partir dessa tag.

---

## Autoavaliação

Marque o que você consegue fazer **sem consultar**:

- [ ] Criar um repositório e fazer o primeiro commit
- [ ] Explicar o que são as três áreas e o que `add` e `commit` fazem entre elas
- [ ] Ler a saída de `git status` e `git diff` e saber o que fazer em seguida
- [ ] Escrever uma mensagem de commit no formato recomendado
- [ ] Criar, trocar, mesclar e apagar branches
- [ ] Resolver um conflito à mão, sem interface gráfica
- [ ] Explicar a diferença entre `fetch` e `pull`
- [ ] Publicar uma branch e abrir um Pull Request
- [ ] Escolher entre `restore`, `revert` e `reset` conforme a situação
- [ ] Dizer por que `push --force` em branch compartilhada é problema
- [ ] Usar `git reflog` para recuperar algo que parecia perdido
- [ ] Explicar por que `core.autocrlf` existe e o que ele faz no Windows

Se sobrou item desmarcado, o número do módulo correspondente está no [README](README.md).

## Para onde ir depois

Ordem sugerida de aprofundamento, conforme a necessidade aparecer no trabalho:

1. `git rebase -i` para reorganizar commits antes de abrir um PR
2. `git cherry-pick` para levar um commit específico de uma branch para outra
3. `git bisect` para achar por busca binária qual commit introduziu um bug
4. `git worktree` para ter duas branches abertas em pastas diferentes ao mesmo tempo
5. GitHub Actions para rodar testes automaticamente a cada push
6. Assinatura de commits com GPG ou SSH

Fontes que valem mais que qualquer curso: o livro **Pro Git**, de Scott Chacon e Ben Straub, que está completo e gratuito em [git-scm.com/book/pt-br](https://git-scm.com/book/pt-br), inclusive traduzido; e o manual instalado na sua máquina, sempre a um `git help <comando>` de distância.

O hábito importa mais que a teoria. Use Git em tudo que você escrever daqui para frente, mesmo nos projetos que ninguém vai ver. Em três meses os comandos saem sem você pensar.

---

Anterior: [Módulo 07](07-boas-praticas.md) · Consulte também: [Cola rápida](COLA-RAPIDA.md) · [Glossário](GLOSSARIO.md)
