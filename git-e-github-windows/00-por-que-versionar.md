# Módulo 00 - Por que versionar

## O problema, antes da solução

Você já viu uma pasta assim:

```
relatorio.docx
relatorio_v2.docx
relatorio_v2_revisado.docx
relatorio_v2_revisado_FINAL.docx
relatorio_FINAL_agora_vai.docx
relatorio_FINAL_agora_vai (1).docx
```

Isso é controle de versão. Feito à mão, mal, e sem responder as perguntas que importam:

- O que exatamente mudou entre a `v2` e a `v2_revisado`?
- Quem fez essa mudança e por quê?
- O parágrafo que estava na `v2` e sumiu na `FINAL`, dá para recuperar?
- Se três pessoas editarem ao mesmo tempo, como junta?

Um sistema de controle de versão responde as quatro. O Git responde as quatro em milissegundos, de graça, e funciona offline.

## O que é o Git

O Git é um sistema de controle de versão distribuído. Ele registra o estado completo do seu projeto em pontos no tempo que você escolhe, e guarda esses pontos numa linha do tempo que você pode navegar, ramificar e comparar.

"Distribuído" é a parte que mais importa e a que menos se explica. Nos sistemas antigos (CVS, Subversion), o histórico morava num servidor central; se o servidor caísse, ninguém trabalhava. No Git, cada pessoa tem uma cópia integral do histórico na própria máquina. Você consegue criar branches, ver o log de dois anos atrás e commitar dentro de um avião sem internet. O servidor (GitHub, GitLab, Bitbucket) serve para sincronizar, não para existir.

Isso também significa que um repositório clonado por dez pessoas é, na prática, dez backup completos do projeto.

## O que você ganha na prática

**Histórico com contexto.** Cada mudança vem com autor, data e uma mensagem explicando a intenção. Seis meses depois, quando alguém perguntar "por que essa linha está aqui?", o Git responde com `git log` e `git blame`.

**Rede de segurança.** Apagou o arquivo errado? Quebrou o que funcionava? Com o histórico salvo, voltar ao último estado bom leva um comando. Isso muda o seu comportamento: quem tem backup experimenta mais, e quem experimenta mais aprende mais rápido.

**Trabalho paralelo de verdade.** Duas pessoas mexem no mesmo arquivo ao mesmo tempo e o Git junta as duas versões. Quando ele não consegue decidir sozinho, ele para e pede a sua ajuda (isso é o famoso conflito, e o módulo 05 mostra que não é bicho de sete cabeças).

**Experimentos isolados.** Quer testar uma ideia arriscada sem estragar o que funciona? Cria uma branch, testa, e ou incorpora ou joga fora. O código principal nunca soube que o experimento existiu.

**Empregabilidade.** Seu perfil no GitHub é o portfólio que recrutador de TI abre antes do currículo. Um histórico de commits limpo diz sobre você coisas que nenhuma linha de "sou proativo e comunicativo" diz.

## Git e GitHub não são a mesma coisa

Essa confusão é tão comum que vale um parágrafo próprio.

**Git** é o programa que roda no seu computador e cuida do histórico. Foi criado em 2005 por Linus Torvalds, o mesmo do Linux, e é software livre.  Funciona sozinho, sem internet e sem conta em lugar nenhum.

**GitHub** é um site que hospeda repositórios Git e adiciona coisas em volta: interface web, controle de acesso, revisão de código (Pull Requests), rastreamento de tarefas (Issues), automação (Actions). É um produto de uma empresa (hoje, da Microsoft). Concorrentes diretos: GitLab, Bitbucket, Azure DevOps, Codeberg.

Analogia que costuma funcionar: o Git é o Word, o GitHub é o OneDrive. Você escreve com um e compartilha com o outro. Dá para usar o Word sem o OneDrive a vida inteira.

No Windows, o Git chega pelo instalador **Git for Windows**, que além do programa em si traz o terminal Git Bash e a integração com o Explorer. É esse pacote que o módulo 01 instala.

## Uma nota sobre o "código" em controle de versão de código

O Git foi feito para código-fonte e é ótimo nisso, mas serve para qualquer arquivo de texto: configurações de servidor, documentação, arquivos de infraestrutura, contratos em Markdown, roteiros, teses. Este guia inteiro é um monte de arquivos `.md` que fariam sentido dentro de um repositório Git.

Onde ele é ruim: arquivos binários grandes (vídeo, PSD, executáveis). O Git guarda cada versão inteira desses arquivos, então o repositório incha rápido. Existe uma extensão chamada Git LFS para esse caso, mas isso é assunto para depois.

---

Anterior: [README](README.md) · Próximo: [Módulo 01 - Instalação e configuração](01-instalacao-e-configuracao.md)
