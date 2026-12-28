---
title: "Exercício 1 - Instruções personalizadas (agente de nuvem)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Agente de nuvem do Copilot →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Se uma tarefa precisa ser realizada de uma maneira específica, ou se há informações de contexto que o Copilot deve conhecer, esse contexto precisa estar acessível. Os [arquivos de instruções][instruction-files] são a maneira de fornecer essa orientação, para que o Copilot compreenda não apenas *o que* você deseja, mas *como* deseja que seja feito.

Neste exercício, você irá:

- explorar como contexto específico do projeto, diretrizes de código e padrões de documentação chegam ao Copilot por meio de instruções personalizadas do repositório e arquivos de instruções por caminho;
- adicionar um novo padrão global em `.github/copilot-instructions.md`.

> [!NOTE]
> Diferentemente dos workshops de VS Code e CLI, você não executará um prompt de *antes/depois* aqui — o agente de nuvem do Copilot trabalha de forma assíncrona em issues do GitHub, portanto o impacto é mais difícil de demonstrar lado a lado em tempo real. Mais adiante neste workshop, você verá a influência do arquivo de instruções ao revisar as pull requests produzidas pelo agente de nuvem.

## Arquivos de instruções

### Cenário

Como em qualquer equipe de desenvolvimento responsável, a Tailspin Toys possui diretrizes e requisitos para suas práticas de desenvolvimento. Eles incluem:

- A camada de dados sempre precisa de testes de unidade.
- A interface deve usar tema escuro e uma aparência moderna.
- A documentação deve ser adicionada ao código na forma de comentários TSDoc.
- Um bloco de comentários deve ser adicionado ao início de cada arquivo, descrevendo sua finalidade.

Ao usar arquivos de instruções, você garante que o Copilot tenha as informações necessárias para executar as tarefas de acordo com essas práticas.

### Instruções personalizadas

As instruções personalizadas permitem fornecer contexto e preferências ao Copilot para que ele compreenda melhor seu estilo de código e seus requisitos. Esse recurso pode ajudar a orientar o Copilot a fornecer sugestões e trechos de código mais relevantes. Você pode definir convenções de código, bibliotecas e até os tipos de comentários que deseja incluir. É possível criar instruções para todo o repositório ou para tipos específicos de arquivos em tarefas.

Há dois tipos de arquivos de instruções:

- `.github/copilot-instructions.md`, um único arquivo enviado ao Copilot em **cada** solicitação para o repositório. Ele deve conter informações do projeto — contexto relevante para a maioria das solicitações feitas no chat ou CLI. Isso pode incluir a pilha tecnológica, uma visão geral do que está sendo criado, práticas recomendadas e outras orientações globais.
- Arquivos `.github/instructions/*.instructions.md`, criados para tarefas ou tipos de arquivos específicos. É possível usá-los para orientar linguagens como TypeScript ou Astro, ou tarefas como criar componentes de interface e novos conjuntos de testes de unidade.

> [!NOTE]
> No IDE, os arquivos de instruções são usados apenas para geração de código no Copilot Chat, não para conclusão de código ou sugestões de edição seguinte.
>
> O Copilot Chat, o Copilot CLI e o agente de nuvem do Copilot usam instruções do repositório e arquivos `*.instructions.md` com frontmatter `applyTo` ao gerar código.
>
> Por fim, o Copilot [suporta arquivos de instruções com outros padrões][custom-instructions-support], incluindo `AGENTS.md` e `CLAUDE.md`.

### Práticas recomendadas para gerenciar arquivos de instruções

Uma conversa completa sobre criação de arquivos de instruções está além do escopo deste workshop. Os exemplos do projeto demonstram uma abordagem representativa. Em linhas gerais:

- mantenha instruções em `copilot-instructions.md` voltadas à orientação do projeto, como descrição do que está sendo criado, estrutura do projeto e padrões globais;
- use arquivos `*.instructions.md` para instruções específicas de tipos de arquivo, como testes de unidade, componentes Astro ou a camada de dados, ou para tarefas específicas;
- use linguagem natural, mantenha as orientações claras e forneça exemplos de como o código deve e não deve ser.

Não há uma única maneira de criar arquivos de instruções, assim como não há uma única maneira de usar IA. Por meio de experimentações, você descobrirá o que funciona melhor para seu projeto.

> [!TIP]
> Todo projeto que usa GitHub Copilot deve ter uma coleção robusta de arquivos de instruções. Ao explorar os arquivos deste projeto, você pode encontrar instruções para tarefas como [atualizações de interface][ui-instructions] e [Astro][astro-instructions].
>
> O Copilot também pode ajudar a gerar arquivos de instruções. Cada ambiente oferece recursos diferentes, como **Configure Chat → Generate Agent Instructions** no VS Code ou `/init` no Copilot CLI.
>
> Procura modelos ou um ponto de partida? Explore o [awesome-copilot][awesome-copilot], um repositório com arquivos de instruções, agentes personalizados e outros recursos.

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## Explorar os arquivos de instruções deste projeto

Tire um momento para ler os arquivos de instruções incluídos neste repositório: há um `copilot-instructions.md` principal e uma coleção de arquivos `*.instructions.md` para diferentes tarefas. Abra-os no editor ou na interface web do GitHub.

1. Abra `.github/copilot-instructions.md`.
2. Explore o arquivo, observe a descrição breve do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**. Em **Code standards**, observe a orientação aninhada para **GitHub Actions Workflows**.
3. Abra a pasta `.github/instructions` e explore os arquivos. Observe instruções para arquivos Astro, a camada de dados Drizzle, testes e muito mais.
4. Abra `.github/instructions/unit-tests.instructions.md`. Observe o campo `applyTo` no início — ele define um glob que determina quais arquivos recebem essas instruções.
5. Observe as instruções específicas para criar testes de unidade neste projeto.
6. Por fim, abra `.github/instructions/drizzle.instructions.md` e role até o fim. Observe os links para outros arquivos de instruções e arquivos existentes no projeto.

> [!NOTE]
> A seção **Code formatting requirements** em `copilot-instructions.md` documenta os padrões de código do projeto, mas ainda não exige documentação no código. Nas próximas etapas, você adicionará regras para comentários TSDoc e cabeçalhos de comentário nos arquivos.

## Adicionar um novo padrão ao repositório

A próxima etapa é a única edição deste exercício: adicione uma regra global que exige documentação no código por meio de comentários TSDoc e um cabeçalho de comentário no nível do arquivo. O agente de nuvem pegará essa orientação ao trabalhar nas issues atribuídas a ele neste workshop.

Antes de editar, crie uma branch:

1. No terminal do Codespace, crie e selecione uma branch:

   ```bash
   git checkout -b custom-instructions-cloud
   ```

Como destacado anteriormente, `.github/copilot-instructions.md` fornece informações do projeto ao Copilot. Vamos garantir que os padrões de código do repositório estejam documentados.

1. Reabra `.github/copilot-instructions.md`.
2. Localize a seção **Code formatting requirements**, próxima da linha 27.
3. Adicione estas linhas em Markdown abaixo dos padrões existentes:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve `copilot-instructions.md`.

## Confirmar, enviar e mesclar a atualização

O agente de nuvem lê os arquivos de instruções da branch definida pela issue. Quando atribuir uma issue ao Copilot no próximo exercício, ele criará uma branch a partir da `main`, portanto a alteração deve estar na `main`.

1. Prepare e confirme:

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. Envie a branch:

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. Abra uma pull request de `custom-instructions-cloud` para `main` no github.com e mescle-a.

> [!TIP]
> Se preferir trabalhar diretamente na `main`, você pode pular a branch e confirmar diretamente nela.

## Resumo e próximos passos

Você explorou como o Copilot obtém contexto dos arquivos de instruções e adicionou um novo padrão global em `.github/copilot-instructions.md`. Você verá esse padrão nas pull requests geradas pelo agente de nuvem ao longo deste workshop.

Em seguida, você [atribuirá sua primeira issue ao agente de nuvem do Copilot][next-lesson].

## Recursos

- [Arquivos de instruções para personalização do GitHub Copilot][instruction-files]
- [Práticas recomendadas para criar instruções personalizadas][instructions-best-practices]
- [5 dicas para escrever melhores instruções personalizadas para o Copilot][copilot-instructions-five-tips]
- [Awesome Copilot — coleção de arquivos de instruções e outros recursos][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
