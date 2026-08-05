# Guia Git & GitHub do Zero (Windows)

Um curso prático de versionamento de código para quem está começando na área de TI.

Todo o material assume **Windows 10 ou 11** e o terminal **Git Bash**, que vem junto com a instalação do Git. Os comandos, caminhos e armadilhas descritos aqui são os do Windows.

Você não precisa saber programar para acompanhar. Todos os exemplos usam arquivos de texto simples, porque o Git não liga para o que tem dentro do arquivo: ele guarda o histórico de qualquer coisa que você colocar dentro dele.

## Por que este guia existe

Quase toda vaga de TI pede Git. Não porque é difícil, mas porque é o idioma comum de qualquer equipe que produz software. Sem ele, o trabalho de duas pessoas no mesmo arquivo vira uma negociação por mensagem: "não mexe nesse arquivo agora que eu tô editando". Com ele, as duas trabalham ao mesmo tempo e o Git junta o resultado.

O material segue a documentação oficial do Git (`git-scm.com/doc` e as páginas de manual, acessíveis com `git help <comando>`). Onde eu uso alguma convenção que é da comunidade e não do Git em si, está sinalizado no texto.

## Como estudar

Faça na ordem. Cada módulo depende do anterior e termina com um bloco **Mão na massa** que você precisa digitar no terminal. Ler sobre Git e não usar Git é como ler sobre natação: você entende os movimentos e afunda mesmo assim.

Uma sugestão de ritmo: um módulo por dia, entre 30 e 60 minutos cada. Em uma semana e meia você termina o laboratório final com um repositório real publicado no seu perfil do GitHub.

## Trilha

| # | Módulo | O que você sai sabendo |
|---|--------|------------------------|
| 00 | [Por que versionar](00-por-que-versionar.md) | O problema que o Git resolve e por que "trabalho_final_v3_AGORAVAI.docx" é um sintoma |
| 01 | [Instalação e configuração](01-instalacao-e-configuracao.md) | Git instalado no Windows, Git Bash, identidade, CRLF e caminhos longos |
| 02 | [Como o Git pensa](02-fundamentos-como-o-git-pensa.md) | Repositório, snapshot, as três áreas, HEAD, hash do commit |
| 03 | [O ciclo básico](03-ciclo-basico.md) | `init`, `status`, `add`, `commit`, `diff`, `.gitignore` |
| 04 | [Histórico e como desfazer](04-historico-e-desfazer.md) | `log`, `show`, `restore`, `revert`, `reset`, `stash`, `reflog` |
| 05 | [Branches e merge](05-branches-e-merge.md) | `branch`, `switch`, `merge`, resolução de conflito |
| 06 | [GitHub e repositórios remotos](06-github-e-remotos.md) | `clone`, `remote`, `push`, `pull`, `fetch`, Pull Request, SSH |
| 07 | [Boas práticas](07-boas-praticas.md) | Mensagens de commit, tamanho de commit, fluxos de trabalho, o que nunca versionar |
| 08 | [Laboratório final](08-laboratorio-final.md) | Projeto completo do zero até o Pull Request aprovado |

Material de apoio para consultar sempre que precisar:

- [Cola rápida](COLA-RAPIDA.md) - os comandos organizados por situação
- [Glossário](GLOSSARIO.md) - o vocabulário traduzido para português claro

## O que você precisa

- Windows 10 ou 11, com permissão para instalar programas
- O Git for Windows, que traz o Git Bash junto (instalamos no módulo 01)
- Uma conta gratuita no GitHub (criamos no módulo 06)
- Um editor de texto. VS Code é a escolha padrão da maioria das equipes e é gratuito
- Opcional, mas recomendado: o Windows Terminal, da Microsoft Store

## Convenções usadas aqui

Blocos que começam com `$` são comandos para digitar **no Git Bash**. O `$` representa o prompt do terminal e **não** faz parte do comando:

```bash
$ git status
```

Linhas sem `$` dentro de um bloco de código são a resposta do Git. Sempre que possível, colei a saída real do terminal em vez de escrever de memória. Se a sua saída for parecida mas não idêntica, tudo bem: versões diferentes do Git mudam pequenos detalhes de texto.

Nas poucas vezes em que um comando é do PowerShell, o bloco vem marcado como `powershell` e o prompt é `PS>`.

Textos entre `<` e `>` são espaços para você preencher. `git switch <nome-da-branch>` vira `git switch correcao-login` na prática, sem os sinais de maior e menor.

> **Nota** - comentários laterais, armadilhas comuns e coisas que quase todo iniciante erra.

## Uma promessa e um aviso

A promessa: no fim, você vai entender o que cada comando faz com o seu repositório, não só qual comando copiar do Stack Overflow.

O aviso: você vai errar. Vai commitar arquivo errado, vai escrever mensagem ruim, vai criar um conflito e entrar em pânico. Isso é parte do processo, e o módulo 04 existe justamente porque quase tudo no Git tem volta. A parte difícil não é aprender os comandos, é criar o hábito de commitar com frequência.
