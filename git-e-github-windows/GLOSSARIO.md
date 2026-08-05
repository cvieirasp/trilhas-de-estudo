# Glossário

O vocabulário que aparece em reunião, code review e documentação, traduzido para português claro. A maioria dos termos não se traduz na prática: em time brasileiro se diz "fazer o merge", "subir a branch", "abrir um PR".

**Blame** - comando que mostra qual commit introduziu cada linha de um arquivo. Serve para entender a origem de um trecho, não para caçar culpado.

**Branch (ramo)** - um ponteiro para um commit, usado para desenvolver algo em paralelo sem afetar o resto. Criar uma custa poucos bytes.

**Checkout** - comando antigo que servia para trocar de branch e para restaurar arquivos. Hoje essas funções estão separadas em `switch` e `restore`.

**Cherry-pick** - copiar um commit específico de uma branch para outra.

**Clone** - cópia local completa de um repositório, com todo o histórico.

**Commit** - uma fotografia do projeto num instante, com autor, data, mensagem e ponteiro para o commit anterior. Usado também como verbo: "commitar".

**CRLF / LF** - os caracteres invisíveis que marcam o fim de cada linha de um arquivo de texto. O Windows usa CRLF (dois caracteres), Linux e macOS usam LF (um). A configuração `core.autocrlf true` faz a conversão automática no Windows.

**Conflito** - situação em que duas branches alteraram as mesmas linhas e o Git não consegue decidir sozinho qual versão vale. Precisa de intervenção humana.

**Diretório de trabalho (working tree)** - os arquivos do projeto como estão na sua pasta, que você abre e edita.

**Fast-forward** - merge em que basta avançar o ponteiro da branch, porque não houve divergência. Não gera commit de merge.

**Fetch** - baixar as novidades do servidor sem mexer nos seus arquivos nem na sua branch.

**Fork** - cópia de um repositório de outra pessoa para a sua conta no GitHub. Conceito do GitHub, não do Git.

**HEAD** - ponteiro que indica onde você está agora, normalmente apontando para a branch atual.

**Git Bash** - terminal em estilo Unix que vem junto com o Git for Windows. É onde os comandos deste guia devem ser digitados.

**Git Credential Manager (GCM)** - programa instalado junto com o Git for Windows que guarda seu login do GitHub no Gerenciador de Credenciais do Windows.

**Hash (SHA)** - identificador de 40 caracteres calculado a partir do conteúdo do commit. Os 7 primeiros já bastam no uso diário.

**Index** - outro nome para a área de stage.

**Issue** - registro de bug, tarefa ou ideia no GitHub, com espaço para discussão.

**Merge** - juntar o trabalho de duas branches.

**Merge commit** - commit especial com dois pais, criado quando duas linhas de desenvolvimento divergentes se reencontram.

**Origin** - nome convencional do repositório remoto principal. É só um apelido, poderia ser qualquer outro.

**Pull** - baixar as novidades do servidor e já integrar na sua branch. Equivale a `fetch` mais `merge`.

**Pull Request (PR)** - pedido para que alguém revise e incorpore suas mudanças. No GitLab se chama Merge Request.

**Push** - enviar seus commits locais para o repositório remoto.

**Rebase** - reaplicar seus commits em cima de outra base, criando um histórico linear. Reescreve histórico, então não deve ser usado em commits já publicados e compartilhados.

**Reflog** - registro local de todas as posições por onde o HEAD passou, mesmo as que não estão mais em nenhuma branch. É como se recupera trabalho aparentemente perdido.

**Remote (remoto)** - apelido para o endereço de outro repositório, geralmente hospedado num servidor.

**Repositório** - o projeto mais todo o seu histórico. Fica na pasta `.git`.

**Reset** - mover o ponteiro da branch para outro commit. Nos modos `--soft`, `--mixed` ou `--hard`, que diferem no que acontece com o stage e com os seus arquivos.

**Restore** - descartar edições no diretório de trabalho ou tirar arquivos do stage.

**Revert** - criar um novo commit que desfaz o efeito de um commit anterior, sem apagar nada do histórico. É a forma segura em branch compartilhada.

**Snapshot (fotografia)** - o estado completo do projeto guardado em um commit.

**Stage (área de preparação)** - sala de espera onde você separa o que vai entrar no próximo commit.

**Stash** - guardar temporariamente mudanças não commitadas para limpar o diretório de trabalho.

**Tag** - marcador fixo em um commit, geralmente usado para versões (`v1.0.0`).

**Tracked / untracked (rastreado / não rastreado)** - se o Git já conhece ou não aquele arquivo. Arquivo novo é untracked até o primeiro `git add`.

**Upstream** - a branch remota que a sua branch local acompanha. Também é o nome convencional do remote que aponta para o repositório original de um fork.

**Working tree** - ver Diretório de trabalho.
