---
title: "Exercício 2 - Adicionar funcionalidades com o modo agente do Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Até mesmo pequenas atualizações em um aplicativo podem exigir alterações em vários arquivos e a execução de testes. Como pessoa desenvolvedora, seu fluxo normalmente inclui localizar os arquivos necessários, realizar alterações, executar testes, corrigir falhas e identificar algum arquivo esquecido. O modo agente do Copilot entra nesse cenário para coordenar o trabalho.

O modo agente foi criado para atuar com maior autonomia no IDE. Ele explora a estrutura do projeto, realiza alterações coordenadas, executa tarefas como testes e corrige erros encontrados.

> [!NOTE]
> Embora os nomes sejam semelhantes, o modo agente e o agente de nuvem têm experiências diferentes. O modo agente atua no IDE, permitindo ciclos rápidos de feedback e interação. O agente de nuvem trabalha de forma assíncrona, como um membro da equipe, por issues e pull requests.

Neste exercício, você aprenderá:

- como o modo agente explora o projeto e identifica arquivos relevantes;
- como ele implementa recursos na interface e na camada de dados;
- como revisar alterações e testes antes do merge.

## Cenário

À medida que a lista de jogos cresce, você quer permitir a filtragem por categoria e editora. Já adicionou um helper de editoras no exercício anterior e agora concluirá o trabalho na camada de dados, na interface e nos testes.

## Executar o site da Tailspin Toys

Antes das alterações, explore o aplicativo atual:

1. Volte ao codespace e confirme que está na branch `main`.
2. Abra um terminal com <kbd>Control</kbd>+<kbd>\`</kbd> (Mac) ou <kbd>Ctrl</kbd>+<kbd>\`</kbd> (Windows/Linux).
3. Crie uma branch:

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. Inicie o site:

   ```bash
   npm run dev
   ```

5. Abra `http://localhost:4321` no navegador ou pelo link mostrado no terminal.

## Explorar o backlog com o Copilot

> [!TIP]
> **Abrir o Copilot Chat**
>
> Abra o painel do Copilot Chat e selecione **New Chat** para iniciar uma conversa limpa.

1. Selecione **Agent** no seletor de agentes.
2. Selecione um modelo disponível.
3. Peça ao Copilot que liste e priorize o backlog:

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. Selecione **Continue** para executar o comando.
5. Revise a lista gerada.

## Revisar os arquivos de instruções

Revise os arquivos de instruções usados pelo Copilot, especialmente a orientação de interface em `.github/instructions/ui.instructions.md`.

Ela contém contexto sobre arquitetura, design de componentes, testabilidade e acessibilidade, além de links para instruções específicas de Astro, Tailwind CSS e Drizzle.

## Implementar a filtragem

O recurso exige pelo menos três tipos de atualização:

- concluir a lógica de filtragem na camada de dados;
- adicionar ou atualizar testes;
- atualizar a página de jogos com controles de filtragem.

No Copilot Chat:

1. Selecione **Add Context** e depois **Instructions** e a instrução `ui`.
2. Confirme que **Agent** está selecionado.
3. Envie este prompt:

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

4. Observe o Copilot localizar arquivos, alterar o código e executar testes.
5. Se solicitado, selecione **Continue** para autorizar a execução dos testes.
6. Revise o código gerado.
7. Confirme o recurso no navegador e selecione **Keep** no Copilot Chat.

> [!CAUTION]
> O código gerado por IA sempre deve ser revisado antes do merge.

## Resumo e próximos passos

Você usou o modo agente para implementar alterações coordenadas na interface, na camada de dados e nos testes.

Em seguida, [teste o recurso com o servidor Playwright MCP][next-lesson] e abra uma pull request.

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
