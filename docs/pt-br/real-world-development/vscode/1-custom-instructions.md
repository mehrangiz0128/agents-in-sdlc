---
title: "Exercício 1 - Instruções personalizadas (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Pré-requisitos][previous-lesson] · [Próxima lição: Modo agente →][next-lesson]

O contexto é essencial ao trabalhar com IA generativa. Quando uma tarefa precisa ser realizada de uma forma específica ou há informações que o Copilot deve conhecer, esse contexto precisa estar acessível. A principal forma de compartilhá-lo são os [arquivos de instruções][instruction-files], usados para orientar a geração de código.

Neste exercício, você irá:

- explorar como contexto do projeto, diretrizes de código e padrões de documentação chegam ao Copilot por meio de instruções personalizadas e arquivos por caminho;
- gerar a primeira fatia de dados para filtragem;
- adicionar um novo padrão global em `.github/copilot-instructions.md`;
- repetir o mesmo prompt e observar a mudança no código gerado;
- confirmar as atualizações em `main`.

> [!CAUTION]
> O código gerado pode divergir dos padrões. Como o Copilot é não determinístico, o objetivo é observar a tendência após atualizar as instruções, não reproduzir exatamente o resultado.

## Arquivos de instruções

### Cenário

A Tailspin Toys possui diretrizes de desenvolvimento que incluem:

- a camada de dados sempre requer testes de unidade;
- a interface deve ter tema escuro e aparência moderna;
- o código deve incluir comentários TSDoc;
- cada arquivo deve começar com um bloco de comentário que descreva sua finalidade.

Os arquivos de instruções garantem que o Copilot tenha essas informações ao executar as tarefas.

### Instruções personalizadas

Elas permitem fornecer contexto, preferências e convenções ao Copilot. É possível criar instruções para todo o repositório ou para tipos específicos de arquivos.

Há dois tipos principais:

- `.github/copilot-instructions.md`, enviado ao Copilot em todas as solicitações ao repositório;
- `.github/instructions/*.instructions.md`, que orientam linguagens, tipos de arquivos ou tarefas específicas.

> [!NOTE]
> No IDE, instruções são usadas na geração pelo Copilot Chat, não em sugestões de conclusão.

## Explorar os arquivos de instruções

1. Abra `.github/copilot-instructions.md`.
2. Observe a descrição do projeto e seções como **Agent notes**, **Code standards**, **Scripts** e **Repository Structure**.
3. Abra `.github/instructions` e revise os arquivos de Astro, Drizzle, testes e outros.
4. Abra `.github/instructions/unit-tests.instructions.md` e observe o campo `applyTo`.
5. Abra `.github/instructions/drizzle.instructions.md` e observe os links para instruções e exemplos reutilizáveis.

> [!NOTE]
> A seção **Code formatting requirements** ainda não exige documentação no código. Nas próximas etapas, você adicionará comentários TSDoc e cabeçalhos de arquivo.

## Criar uma branch

1. Volte ao codespace.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie e selecione uma branch:

   ```bash
   git checkout -b custom-instructions
   ```

## Usar o Copilot Chat antes de atualizar as instruções

> [!TIP]
> **Abrir o Copilot Chat**
>
> Abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

1. Feche guias abertas para limitar o contexto.
2. Abra `src/lib/publishers.ts`.
3. Selecione **Agent** no Chat.

   ![Captura de tela do seletor de modo no Chat](../../../_images/shared-chat-mode-selector.png)

4. Envie o prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Revise o código gerado. É provável que o helper seja tipado e use o cliente `db`, mas não tenha comentários TSDoc ou cabeçalho no arquivo.

> [!CAUTION]
> O Copilot pode adicionar documentação mesmo sem a regra adicional. Nesse caso, o objetivo continua sendo observar a consistência após a atualização das instruções.

## Adicionar um novo padrão ao repositório

1. Reabra `.github/copilot-instructions.md`.
2. Localize **Code formatting requirements**.
3. Adicione estas linhas:

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. Salve o arquivo.

> [!TIP]
> Os arquivos no nível do repositório são adequados para padrões globais. Os arquivos `*.instructions.md` são adequados para linguagens, tipos de arquivo ou tarefas específicas.

## Reexecutar o prompt e observar a mudança

1. Selecione **New Chat** para limpar o contexto.
2. Abra novamente `src/lib/publishers.ts`.
3. Envie o mesmo prompt:

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. Observe se o arquivo começa com um bloco de comentário semelhante a:

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. Confirme se o helper inclui um comentário TSDoc semelhante a:

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Você orientou o Copilot a seguir um novo padrão do projeto e aplicou essa orientação ao código que será usado no exercício seguinte.

## Confirmar as instruções e enviar a branch

1. Abra um novo terminal.
2. Confira as alterações:

   ```bash
   git status
   ```

3. Prepare e confirme:

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. Envie a branch:

   ```bash
   git push -u origin custom-instructions
   ```

## Criar e mesclar uma pull request

Crie uma pull request que feche a issue relacionada às instruções.

1. Abra o Copilot Chat no Codespace.
2. Selecione **Agent**.
3. Peça ao Copilot que encontre a issue, crie uma PR e a associe à issue:

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Autorize as ações do GitHub solicitadas.
5. Depois de criada, peça ao Copilot que mescle a PR e retorne à branch `main`:

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

## Próximos passos

Continue no [Exercício 2 - Adicionar funcionalidades com o modo agente do Copilot][next-lesson].

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
