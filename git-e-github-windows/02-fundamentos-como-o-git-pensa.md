# Módulo 02 - Como o Git pensa

Este é o módulo mais importante do guia e o único que quase não tem comando. Quem decora comandos sem entender o modelo por trás trava no primeiro imprevisto. Quem entende o modelo deduz o comando.

## Snapshots, não diferenças

A maioria dos sistemas de versão antigos guardava, para cada arquivo, a lista de alterações ao longo do tempo: "na versão 3, a linha 12 virou isso". O Git faz diferente. A cada commit, ele tira uma **fotografia do projeto inteiro** e guarda uma referência para esse estado.

Se um arquivo não mudou desde o commit anterior, o Git não copia de novo: ele aponta para o arquivo idêntico que já está armazenado. Isso deixa o repositório pequeno mesmo com milhares de commits, e é o motivo de operações como trocar de branch serem instantâneas. O Git não recalcula
nada, só troca os ponteiros.

Guarde a imagem: **o histórico do Git é uma sequência de fotografias do projeto, não uma pilha de remendos.**

## Quase tudo é local

Praticamente toda operação usa só arquivos do seu disco. Ver o histórico de três anos atrás, comparar duas versões, criar uma branch, commitar: nada disso precisa de rede. Você percebe a diferença assim que trabalha num repositório grande e vê o `git log` responder instantaneamente.

As únicas operações que exigem internet são as que falam com outro repositório: `clone`, `fetch`, `pull` e `push`. Todas aparecem no módulo 06.

## O repositório e a pasta `.git`

Quando você transforma uma pasta comum em repositório (com `git init`), o Git cria dentro dela uma subpasta oculta chamada `.git`. Ali mora o histórico inteiro: objetos, referências, configuração local, tudo.

No Explorer do Windows a `.git` fica invisível por padrão. Para vê-la, abra a aba **Exibir** e marque **Itens ocultos**. No Git Bash ela sempre aparece com `ls -a`.

Duas consequências práticas:

- Copiar a pasta do projeto (incluindo a `.git`) copia o histórico junto. Se você copiar pelo Explorer com os itens ocultos desmarcados, a `.git` vai junto mesmo assim, porque o Windows copia a pasta inteira.
- Apagar a `.git` apaga o histórico e deixa só os arquivos na versão atual. É irreversível, e a Lixeira do Windows não ajuda se o apagar foi por linha de comando.

O resto da pasta - os arquivos que você abre e edita - se chama **diretório de trabalho** (*working tree*).

## As três áreas

Este é o conceito que separa quem sofre com Git de quem não sofre.

```
  DIRETÓRIO DE TRABALHO        ÁREA DE STAGE            REPOSITÓRIO (.git)
  (você edita aqui)            (a próxima foto)         (histórico permanente)

     arquivo.txt   --------->     arquivo.txt   -------->    commit a1b2c3d
                    git add                      git commit

        <--------------------------------------------------
                          git checkout / git switch
```

**Diretório de trabalho** é a pasta que você vê no explorador de arquivos. Uma versão do projeto, extraída do histórico, com as suas edições em andamento por cima.

**Área de stage** (também chamada de *index* ou *staging area*) é uma sala de espera. Você diz quais mudanças vão entrar na próxima fotografia. Nem sempre você quer commitar tudo que editou: talvez você tenha corrigido um bug e, de quebra, mexido em um arquivo de teste que ainda está pela metade. O stage permite separar.

**Repositório** é onde as fotografias ficam guardadas para sempre.

Esse desenho explica por que existem dois passos (`add` e depois `commit`) em vez de um. É a diferença entre "essas mudanças estão prontas" e "grava isso no histórico".

## Os três estados de um arquivo

Todo arquivo rastreado pelo Git está em um destes estados:

| Estado | Significado | Como sair dele |
|--------|-------------|----------------|
| **Modificado** (*modified*) | Você mudou o arquivo, mas não avisou o Git | `git add` para preparar |
| **Preparado** (*staged*) | A mudança está marcada para entrar no próximo commit | `git commit` para gravar |
| **Confirmado** (*committed*) | A mudança está salva com segurança no `.git` | (fim do ciclo) |

Existe ainda um quarto caso, para arquivos que o Git nunca viu: **não rastreado** (*untracked*). Um arquivo novo que você acabou de criar é untracked até o primeiro `git add`.

O `git status` é o comando que responde "em que estado está cada coisa aqui". Rode ele o tempo todo. Não existe rodar `git status` demais.

## O commit e seu hash

Cada commit guarda:

- a fotografia completa do projeto naquele instante
- autor, e-mail e data de quando o trabalho foi feito
- quem aplicou o commit e quando (normalmente a mesma pessoa)
- a mensagem que você escreveu
- o ponteiro para o commit **pai**, ou seja, o commit anterior

Esse ponteiro para o pai é o que forma a linha do tempo:

```
  a1b2c3d  <----  e4f5g6h  <----  i7j8k9l
  (mais antigo)                   (mais recente)
```

Cada commit é identificado por um **hash**: uma sequência de 40 caracteres hexadecimais calculada a partir do próprio conteúdo do commit (por padrão com SHA-1; versões recentes do Git suportam SHA-256 experimentalmente). Um hash real:

```
8629a2814b7a3fc1e4d0a92e1b5c60f5a7e5f9c1
```

Na prática ninguém digita isso inteiro. Os primeiros 7 caracteres já são suficientes para identificar o commit em quase qualquer repositório, e é o que o `git log --oneline` mostra:

```
8629a28 Cria README do projeto
```

O hash depender do conteúdo tem uma consequência forte: se um único byte do histórico mudasse, todos os hashes a partir dali mudariam. É por isso que se diz que o histórico do Git é verificável. Você não altera o passado sem que apareça.

## HEAD, branch e o resto

**Branch** é um ponteiro que aponta para um commit. Só isso. Não é uma cópia da pasta, não é um diretório: é um arquivinho com um hash dentro. Criar uma branch custa alguns bytes, e é por isso que times criam e descartam branches o dia inteiro sem pensar duas vezes.

**HEAD** é um ponteiro para a branch em que você está agora. Ele responde a pergunta "onde eu estou?".

```
                            HEAD
                              |
                              v
                            main
                              |
                              v
  a1b2c3d  <----  e4f5g6h  <----  i7j8k9l
```

Quando você faz um commit, o novo commit é criado, a branch avança para ele e o HEAD vem junto, porque aponta para a branch. Quando você troca de branch, o HEAD passa a apontar para outra e o Git reescreve os arquivos do diretório de trabalho para bater com aquele commit.

Tudo no módulo 05 é uma aplicação direta desse desenho.

## Mão na massa

Nenhum comando novo, mas dois exercícios de compreensão. Responda em voz alta:

1. Você editou três arquivos e rodou `git add` em apenas um. Em que estado está cada um dos três?
2. Qual a diferença entre "salvar o arquivo no editor" e "fazer um commit"? Por que existem os dois?
3. Se branch é só um ponteiro para um commit, o que você acha que acontece com os commits de uma branch quando ela é apagada? (Guarde sua resposta, o módulo 05 confirma.)
4. Desenhe no papel as três áreas e as setas entre elas. Sério, no papel. Leva dois minutos e vale mais que reler o módulo.

---

Anterior: [Módulo 01](01-instalacao-e-configuracao.md) · Próximo: [Módulo 03 - O ciclo básico](03-ciclo-basico.md)
