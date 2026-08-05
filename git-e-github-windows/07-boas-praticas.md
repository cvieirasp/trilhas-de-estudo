# Módulo 07 - Boas práticas

Comandos você aprende em uma semana. Hábitos levam mais tempo e são o que diferencia alguém que "usa Git" de alguém com quem dá gosto trabalhar.

## Mensagens de commit

A mensagem existe para responder, meses depois, **por que** a mudança foi feita. O código já mostra o que mudou; a mensagem precisa dar o contexto que o código não tem.

O formato recomendado pela documentação do Git:

```
Resumo curto no modo imperativo, até 50 caracteres

Corpo opcional, separado do título por uma linha em branco, com as linhas quebradas em torno de 72 colunas. Explique o problema que existia e por que esta solução foi escolhida. Detalhes de implementacao ficam no codigo; aqui vai o raciocinio.

Se houver, referencie a tarefa: Closes #42
```

Por que o **modo imperativo** ("Corrige", "Adiciona", "Remove" em vez de "Corrigido", "Adicionando")? Porque os próprios comandos do Git geram mensagens assim: `Merge branch...`, `Revert...`. Um teste que funciona: a mensagem deve completar a frase "Se aplicado, este commit vai...".

| Ruim | Por quê | Melhor |
|------|---------|--------|
| `alteracoes` | Não diz nada | `Corrige validacao de e-mail no cadastro` |
| `fix` | Idem | `Corrige calculo de frete para o Nordeste` |
| `asdfgh` | Sem comentários | `Ajusta espacamento do rodape` |
| `Corrige o bug do login e muda a cor do botao e atualiza a doc` | Três commits em um | Três commits separados |
| `Adicionado novo campo` | Passado, não imperativo | `Adiciona campo CPF no formulario` |

> **Sobre idioma** - escolha um e mantenha. Time brasileiro sem contato internacional pode escrever em português tranquilamente. Projeto open source, o padrão é inglês. O que não funciona é misturar.

### Conventional Commits

Uma convenção da comunidade (não faz parte do Git) que muitos times adotam porque permite gerar changelog automaticamente:

```
feat: adiciona filtro por categoria na busca
fix: corrige erro ao salvar tarefa sem titulo
docs: atualiza instrucoes de instalacao
style: ajusta indentacao do arquivo de rotas
refactor: extrai validacao para funcao separada
test: adiciona testes do servico de e-mail
chore: atualiza dependencias
```

Adote se o time adotar. Não é obrigatório, e uma mensagem clara sem prefixo continua valendo mais que `feat: coisas`.

## Tamanho e escopo do commit

Um commit deve fazer **uma coisa**. O critério é se você consegue descrevê-lo em uma frase sem usar "e".

Commits pequenos e coesos dão:

- histórico legível
- reversão cirúrgica (dá para desfazer só o que quebrou)
- revisão mais rápida, porque cada PR tem passos compreensíveis
- `git bisect` útil na caça a bugs

Commits gigantes ("trabalho da semana") jogam fora todos esses benefícios.

Frequência: commite sempre que atingir um estado coerente, mesmo que pequeno. Um commit por hora de trabalho é um ritmo razoável. Deixar para o fim do dia é como escrever o relatório inteiro sem salvar.

E não commite código quebrado na branch principal. Em branch pessoal, tudo bem: você pode reorganizar antes de abrir o PR.

## O que nunca versionar

Isso aqui é o item de segurança do módulo, e é o erro que gera incidente de verdade em empresa.

**Nunca commite:**

- Senhas, tokens, chaves de API, certificados, arquivos `.env`
- Dados pessoais de clientes
- Arquivos gerados por build (`dist/`, `build/`, `bin/`, `obj/`)
- Dependências instaladas (`node_modules/`, `packages/`, `vendor/`)
- Configuração pessoal de IDE (`.vs/`, `.idea/`, `.vscode/` na maioria dos casos)
- Executáveis e instaladores (`*.exe`, `*.msi`, `*.dll`)
- Lixo do Windows: `Thumbs.db`, `desktop.ini`, atalhos `*.lnk`
- Binários grandes: vídeos, imagens de disco, backups de banco

Para os segredos, o padrão é versionar um `.env.example` com as chaves e valores fictícios, e manter o `.env` real fora do Git.

> **Se você commitou um segredo**, considere-o comprometido, mesmo que apague no commit seguinte: ele continua no histórico e, se o repositório é público, já foi indexado por robôs que varrem o GitHub em minutos. A ordem correta é: **primeiro revogue e troque a credencial**, depois limpe o histórico com `git filter-repo` ou o BFG Repo-Cleaner. Limpar sem trocar é teatro.

## Fluxos de trabalho

### GitHub Flow

O mais simples e o mais comum em times pequenos e produtos web:

1. A `main` está sempre pronta para produção
2. Toda tarefa nasce em uma branch a partir da `main`
3. Commits e push frequentes na branch
4. Pull Request para revisão
5. Merge na `main` após aprovação, e deploy

Comece por este. Ele resolve a maioria dos casos.

### Git Flow

Um modelo mais elaborado, com branches `main`, `develop`, `feature/*`, `release/*` e `hotfix/*`. Faz sentido para software com versões formais e várias versões em suporte ao mesmo tempo. Para entrega contínua, costuma ser cerimônia demais.

### Trunk Based Development

Todo mundo integra na `main` várias vezes ao dia, com branches que vivem horas. Depende de testes automatizados fortes. É o padrão em times maduros e com boa cobertura de testes.

## Nomes de branch

Use um padrão e mantenha:

```
feature/cadastro-de-usuario
fix/erro-calculo-frete
hotfix/queda-no-login
docs/atualiza-readme
```

Minúsculas, hífen no lugar de espaço, sem acento, descritivo. Se o time usa rastreamento de tarefas, incluir o número ajuda: `feature/123-cadastro-de-usuario`.

Nomes como `teste`, `nova`, `branch-do-joao` ou `final2` viram um problema quando são vinte na lista.

## Higiene do repositório

- Apague branches já mescladas, local e remotamente. `git branch --merged` lista as candidatas.
- Rode `git fetch --prune` de vez em quando para limpar referências a branches que sumiram do servidor.
- Mantenha o `README.md` atualizado: o que é o projeto, como instalar, como rodar, como contribuir.
- Revise o `.gitignore` quando adicionar uma ferramenta nova ao projeto.

## Antes de dar push, pergunte

1. Rodei `git status` e sei exatamente o que está indo?
2. Rodei `git diff --staged` e li o que estou commitando?
3. A mensagem explica o porquê para alguém que não é eu?
4. Tem alguma senha, token ou dado sensível aqui?
5. Estou na branch certa?

A pergunta 5 parece boba e é a que mais pega gente experiente.

## Erros comuns de quem está começando

| Erro | Consequência | Prevenção |
|------|--------------|-----------|
| `git add .` sem olhar | Segredo ou lixo no repositório | `git status` antes, `.gitignore` bem feito |
| Commitar direto na `main` em time | Atropela o processo de revisão | Sempre criar branch |
| `git push --force` em branch compartilhada | Apaga trabalho alheio | Nunca; se precisar, `--force-with-lease` e avise o time |
| Mensagens vazias | Histórico inútil | Modo imperativo, contexto no corpo |
| Deixar para commitar no fim do dia | Perde trabalho, commits enormes | Commits pequenos e frequentes |
| Clonar de novo quando dá conflito | Perde histórico local e não aprende | `git merge --abort` e resolver com calma |
| Ignorar a saída do terminal | Repete o erro | Ler a mensagem inteira, sempre |

Erros que só acontecem no Windows, e que valem uma linha cada:

| Erro | Sintoma | Correção |
|------|---------|----------|
| `core.autocrlf` não configurado | O diff mostra o arquivo inteiro alterado sem você ter mexido | `git config --global core.autocrlf true` e um `.gitattributes` no projeto |
| Repositório dentro do OneDrive | Conflitos fantasma, arquivos travados, `.git` corrompido | Mova para `C:\Projetos` |
| `Filename too long` | Falha em `clone` ou `checkout` de projeto com muitas subpastas | `git config --global core.longpaths true` |
| `.gitignore.txt` criado pelo Bloco de Notas | O ignore simplesmente não funciona | Ative a exibição de extensões no Explorer e renomeie |
| Renomear arquivo só trocando maiúsculas | O Git não percebe ou duplica a entrada | Renomeie em dois passos, com um nome intermediário |
| Arquivo aberto no Excel ou na IDE | `Permission denied` ao trocar de branch | Feche o programa e repita |
| Antivírus varrendo a pasta `.git` | Operações lentas e erros intermitentes | Adicione a pasta de projetos à lista de exclusões |

Esse último merece destaque. O Git é um dos programas mais falantes que existem: ele explica o que houve e sugere o comando seguinte. Ler a saída resolve boa parte dos problemas antes de virar busca no Google.

## Mão na massa

1. Abra o `git log` do seu repositório e reescreva mentalmente cada mensagem no formato recomendado. Quantas você trocaria?
2. Use `git commit --amend` para melhorar a mensagem do último commit (só faça isso se ele ainda não foi publicado).
3. Crie um `.gitignore` completo para uma linguagem que você quer aprender, usando o [github/gitignore](https://github.com/github/gitignore) como referência.
4. Crie um `.env` com um segredo falso e confirme que o `.gitignore` está bloqueando.
5. Escreva no seu `README.md` as seções: descrição, como instalar, como usar, licença.
6. Adote um padrão de nome de branch e use nos próximos exercícios.

---

Anterior: [Módulo 06](06-github-e-remotos.md) · Próximo: [Módulo 08 - Laboratório final](08-laboratorio-final.md)
