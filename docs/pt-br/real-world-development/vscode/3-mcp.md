---
title: "Exercício 3 - Testar seu recurso com o servidor Playwright MCP"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← Lição anterior: Modo agente][previous-lesson] · [Próxima lição: Agentes personalizados →][next-lesson]

Você criou o recurso de filtragem no modo agente. Antes de abrir uma pull request, confirme que ele funciona no navegador. Em vez de navegar pelo aplicativo manualmente, você conectará o **servidor Playwright MCP** e permitirá que o Copilot controle um navegador real para testar o recurso e publicar sua branch.

Neste exercício, você irá:

- aprender o que é o Model Context Protocol (MCP) e como servidores MCP ampliam o Copilot;
- adicionar o servidor Playwright MCP ao workspace;
- pedir ao Copilot que o use para testar manualmente a filtragem em um navegador;
- publicar a branch e abrir uma pull request.

## O que é Model Context Protocol (MCP)?

O modo agente se torna muito mais poderoso quando pode alcançar recursos além do editor. O Model Context Protocol (MCP) é o padrão usado pelo Copilot para se comunicar com ferramentas e serviços externos.

![Diagrama mostrando o funcionamento interno do modo agente e como ele interage com contexto, LLM e ferramentas, inclusive MCP e extensões do VS Code](../../../_images/ex1-mcp-diagram.png)

O [Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) permite que agentes de IA se comuniquem com ferramentas e serviços externos em tempo real. Assim, eles podem acessar informações atualizadas e executar ações em seu nome.

Essas ferramentas e recursos são acessados por meio de um servidor MCP, que atua como ponte entre o agente e o ambiente externo. Cada servidor MCP representa um conjunto diferente de recursos que o agente pode usar.

Alguns servidores MCP populares são:

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**: fornece acesso a APIs para gerenciar repositórios, issues e pull requests do GitHub.
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**: fornece automação de navegador usando Playwright.

O GitHub mantém um [registro de MCP](https://github.com/mcp) para facilitar a descoberta e a contribuição com o ecossistema.

> [!CAUTION]
> Trate servidores MCP como dependências do projeto. Antes de usar um deles, revise o código-fonte, confira o publicador e considere as implicações de segurança. Use apenas servidores confiáveis e tenha cuidado ao conceder acesso a recursos ou operações sensíveis.

## Revisar a configuração do MCP

O arquivo `.vscode/mcp.json` configura os servidores MCP disponíveis neste workspace do VS Code.

1. Abra `.vscode/mcp.json` no Codespace.
2. Você verá um servidor `github` já configurado:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

Essa entrada já vem no modelo do projeto, permitindo que o Copilot leia o backlog de issues no exercício anterior. Ela usa o [servidor remoto de MCP do GitHub][remote-github-mcp-server].

## Adicionar o servidor Playwright MCP

1. Em `.vscode/mcp.json`, adicione a entrada `playwright` ao lado de `github`:

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. Salve o arquivo.

Ao contrário do servidor remoto `github`, o `playwright` é local. O VS Code o inicia executando `npx @playwright/mcp@latest`. A opção `--headless` executa o navegador sem uma janela visível, necessária em um Codespace.

> [!NOTE]
> O projeto Tailspin Toys já usa o Playwright em testes ponta a ponta. Se o navegador estiver ausente, peça ao Copilot para executar `npx playwright install chromium`.

## Iniciar e confiar no servidor

O VS Code inicia servidores MCP sob demanda. Na primeira vez que o Copilot precisar das ferramentas de um servidor, o VS Code o iniciará e solicitará sua confirmação.

1. Em `.vscode/mcp.json`, selecione a ação **Start** acima da entrada `playwright`.
2. Se o VS Code solicitar que você confie no servidor, revise a configuração e confirme.

## Testar o recurso de filtragem

O [servidor Playwright MCP][playwright-mcp-server] fornece ao Copilot um navegador real. O agente poderá abrir páginas, navegar, aplicar filtros e informar os resultados.

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

O Copilot iniciará o navegador por meio do Playwright MCP, percorrerá os passos e apresentará o que encontrou. Compare o relatório com os critérios da issue e peça correções antes de abrir a PR.

> [!NOTE]
> O aplicativo precisa estar disponível em `http://localhost:4321`. Se o servidor de desenvolvimento estiver parado, inicie-o novamente.

## Publicar a branch e criar uma pull request

1. Abra o painel **Source Control** no Codespace e revise as alterações feitas pelo Copilot.
2. Prepare as alterações selecionando o ícone **+**.
3. Gere uma mensagem de commit com o botão **Sparkle**.

   ![Painel Source Control mostrando as alterações](../../../_images/ex3-source-control-changes.png)

4. Selecione **Publish** para enviar a branch ao repositório.

## Criar a pull request

1. Abra o painel Copilot Chat e selecione **New Chat**.
2. Selecione **Agent** no seletor de agentes.
3. Peça ao Copilot que crie a PR:

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. Se necessário, selecione **Continue** para permitir que o Copilot use as ferramentas do GitHub.
5. O Copilot encontrará a issue, criará a PR e fornecerá um link.
6. Abra o link para revisar a pull request, mas não faça o merge ainda.

## Resumo e próximos passos

Neste exercício, você:

- aprendeu o que é Model Context Protocol (MCP);
- adicionou o servidor Playwright MCP;
- testou a filtragem em um navegador;
- publicou a branch e abriu uma pull request.

Em seguida, [crie um agente personalizado][next-lesson] para tarefas específicas, como revisões de acessibilidade.

## Recursos

- [O que é MCP e por que todos estão falando sobre isso?][mcp-blog-post]
- [Servidor Microsoft Playwright MCP][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [Registro de MCP do GitHub][mcp-registry]
- [Servidores MCP no VS Code][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
