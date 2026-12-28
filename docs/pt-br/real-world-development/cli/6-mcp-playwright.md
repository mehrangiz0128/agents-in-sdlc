---
title: "Lição 6 - Validar funcionalidades com Playwright MCP"
description: "Inspecione ou configure o Playwright MCP no Copilot CLI e use-o para explorar o recurso de filtragem em um navegador."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Como já destacamos, escrever código envolve mais do que apenas escrever código. Precisamos trabalhar com dados, serviços externos e disponibilizar outras automações ao Copilot. É aqui que entram os servidores MCP. Os servidores MCP permitem que o Copilot vá além do que é integrado ao CLI e tenha acesso a ainda mais ferramentas e serviços.

Nesta lição, você irá:

- entender o que é o Model Context Protocol (MCP) e como o Copilot CLI o utiliza.
- adicionar o servidor Playwright MCP caso ele ainda não esteja disponível.
- pedir ao agente que controle um navegador e explore seu recurso de filtragem.

## Cenário

Embora testes de unidade e testes ponta a ponta sejam importantes, a validação de atualizações na interface exige interação real com ela. Você pode permitir que o Copilot use o site como um usuário faria, automatizando ainda mais a forma como as mudanças são avaliadas e aumentando a confiança de que as atualizações funcionam como esperado.

## O que é Model Context Protocol (MCP)?

O [Model Context Protocol (MCP)][mcp-blog-post] oferece aos agentes de IA uma maneira de se comunicar com ferramentas e serviços externos. Ao usar o MCP, agentes de IA podem se comunicar com esses recursos em tempo real. Isso permite acessar informações atualizadas e executar ações em seu nome.

Essas ferramentas e recursos são acessados por meio de um servidor MCP, que atua como ponte entre o agente de IA e as ferramentas e serviços externos. Cada servidor MCP representa um conjunto diferente de recursos que o agente pode acessar.

Alguns servidores MCP populares são:

- **[GitHub MCP Server][github-mcp]**: fornece acesso a APIs para gerenciar repositórios, issues e pull requests do GitHub.
- **[Playwright MCP Server][playwright-mcp-server]**: fornece recursos de automação de navegador usando Playwright.

Há muitos outros servidores MCP disponíveis. O GitHub mantém um [registro de MCP][mcp-registry] para facilitar a descoberta e as contribuições ao ecossistema.

> [!CAUTION]
> Trate servidores MCP como qualquer outra dependência do projeto. Antes de usar um deles, revise o código-fonte, confira o publicador e considere as implicações de segurança.

## Adicionar o servidor Playwright MCP

Se o servidor Playwright MCP ainda não estiver disponível, adicione-o para que o Copilot possa interagir com o site como um usuário.

> [!NOTE]
> Se o Playwright MCP já estiver configurado no Copilot CLI, pule estas etapas de configuração e continue na próxima seção.

1. Volte ao seu Codespace.
2. Abra o diálogo para adicionar um servidor MCP informando o seguinte comando no Copilot CLI:

   ```plaintext
   /mcp add
   ```

3. Em name, informe `playwright` e pressione <kbd>Tab</kbd>.
4. Confirme o tipo de servidor **STDIO** pressionando <kbd>Enter</kbd> e, depois, <kbd>Tab</kbd>.
5. Cole o seguinte no diálogo **Command**:

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Pressione <kbd>Control</kbd>+<kbd>S</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>S</kbd> (Windows/Linux) para salvar o novo servidor MCP.
7. Pressione <kbd>Esc</kbd> para sair do diálogo do MCP.

## Peça ao Copilot que explore o recurso por meio do Playwright

Antes, você confirmou manualmente que a funcionalidade se comporta como esperado. Agora vamos usar o servidor Playwright MCP disponível no Copilot para fazer a mesma coisa.

1. Use o prompt a seguir para instruir o Copilot a usar o servidor Playwright MCP e validar a funcionalidade:

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> Você não precisa dizer ao Copilot para usar o servidor MCP, pois normalmente ele descobrirá isso sozinho. Porém, como você sabe qual ferramenta deve ser usada, ajudar o agente a seguir a direção correta não é uma má ideia. Isso torna os resultados mais consistentes e economiza alguns tokens.

2. Observe enquanto o Copilot lista as etapas executadas no navegador para confirmar o funcionamento da funcionalidade.
3. Leia o relatório e confirme que tudo se comporta como esperado.

O Copilot iniciará o servidor, usará o Playwright para interagir com o site, interromperá o servidor e fornecerá um relatório.

## Resumo e próximos passos

Parabéns, você usou o servidor Playwright MCP para explorar o recurso em um navegador real pelo Copilot CLI. Resumindo, você:

- aprendeu o que é o Model Context Protocol (MCP) e como o Copilot CLI o utiliza.
- adicionou o servidor Playwright MCP caso ele ainda não estivesse disponível.
- pediu ao agente que controlasse um navegador e explorasse o recurso de filtragem.

Em seguida, você [criará um agente personalizado de QA][next-lesson] que reúne a habilidade e as ferramentas do navegador em uma função especializada.

## Recursos

- [O que é MCP e por que todos estão falando sobre isso?][mcp-blog-post]
- [Servidor Microsoft Playwright MCP][playwright-mcp-server]
- [Adicionar servidores MCP ao Copilot CLI][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
