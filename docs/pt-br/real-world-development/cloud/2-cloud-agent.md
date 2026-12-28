---
title: "Exercício 2 - Agente de nuvem do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Instruções personalizadas][previous-lesson] |
|:--|

Poucas organizações, se alguma, não enfrentam problemas de dívida técnica. Isso pode incluir vulnerabilidades de segurança não resolvidas, código legado que precisa ser atualizado ou solicitações de recursos que ficaram no backlog por falta de tempo para implementá-las. O agente de nuvem do GitHub Copilot foi criado para realizar tarefas como atualizar código e adicionar funcionalidades de forma autônoma. Quando o agente conclui o trabalho, ele gera uma PR em rascunho pronta para revisão por uma pessoa desenvolvedora. Isso permite delegar tarefas repetitivas e acelerar o desenvolvimento, deixando desenvolvedores disponíveis para trabalhar em iniciativas de maior impacto.

Neste exercício, você explorará com o agente de nuvem do Copilot:

- a personalização do ambiente de geração de código;
- a execução segura das operações;
- a importância de issues claramente definidas;
- a atribuição de issues ao Copilot.

## Cenários

A Tailspin Toys deseja resolver parte de sua dívida técnica. Os contratados que criaram a primeira versão do site deixaram a documentação em estado inadequado — na prática, ela é praticamente inexistente. Como primeiro passo, desejam adicionar comentários TSDoc a todas as funções exportadas do aplicativo.

Além disso, a equipe de design quer melhorar a descoberta de jogos. Eles desejam que a página de detalhes de cada jogo mostre jogos relacionados, ou seja, outros títulos da mesma categoria, para que as pessoas possam continuar navegando. Não precisam de uma implementação finalizada neste momento, apenas de algo utilizável para testes de aceitação da experiência. Essa tarefa é um bloqueio, mas há outros issues com prioridade maior no momento.

Ambos são exemplos de tarefas que podem ser rebaixadas no backlog e são boas candidatas para o agente de nuvem do Copilot. Ele poderá trabalhar nelas de forma assíncrona, permitindo que a pessoa desenvolvedora se concentre em outras atividades e retorne para revisar o trabalho.

## Introduzir o agente de nuvem do GitHub Copilot

O [agente de nuvem do GitHub Copilot][cloud-agent-overview] pode executar tarefas em segundo plano, da mesma forma que uma pessoa desenvolvedora. Assim como no trabalho com uma pessoa, isso pode ser feito de várias maneiras, inclusive [atribuindo uma issue do GitHub ao Copilot][assign-issue]. Após a atribuição, o Copilot cria uma pull request em rascunho para acompanhar o progresso, configura um ambiente e começa a trabalhar. Você pode acompanhar a sessão do Copilot durante a execução ou depois da conclusão. Quando estiver pronto para revisar a solução proposta, o Copilot marcará você na pull request.

## A importância de instruções bem definidas

Não existe mágica no GitHub Copilot: você não pode deixar de pensar. Até operações aparentemente simples têm complexidade. Portanto, [tenha cuidado ao definir tarefas para o agente de nuvem][cloud-agent-best-practices]. Trate-o como um parceiro de programação por IA: trabalhe em etapas, aprenda, faça experimentos e adapte-se. Os fundamentos do desenvolvimento de software não mudam com a IA generativa.

## Instruções personalizadas neste repositório

Exercícios anteriores apresentaram instruções personalizadas e como elas orientam o Copilot. Se você já trabalhou com instruções personalizadas, viu `.github/copilot-instructions.md` em ação; caso contrário, este é um bom momento para conferir. Antes de atribuir trabalho ao agente de nuvem, faça uma leitura dos arquivos de instruções já incluídos no repositório.

Abra os arquivos seguintes na interface web do GitHub ou em um codespace:

- `.github/copilot-instructions.md` - revise a seção **Code standards**, especialmente as expectativas para convenções de TypeScript e comentários TSDoc.
- `.github/instructions/unit-tests.instructions.md` - observe o frontmatter `applyTo`, que limita essas instruções aos arquivos correspondentes a `**/*.test.ts`.

Quando atribuir a issue `Code lacks documentation` na próxima seção, observe a pull request em busca de comentários TSDoc, convenções de TypeScript e cabeçalhos de comentário.

## Configurar o ambiente de desenvolvimento do agente de nuvem

A criação de código normalmente exige um ambiente específico e scripts de configuração para garantir que tudo esteja pronto. O mesmo vale ao atribuir tarefas ao Copilot, que as realiza de maneira semelhante à de uma pessoa engenheira de software.

O agente de nuvem usa o [GitHub Actions][github-actions] como ambiente. Você pode personalizá-lo criando um [fluxo de trabalho de configuração especial][setup-workflow] em `.github/workflows/copilot-setup-steps.yml`, executado antes do trabalho:

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Set up the database
        run: npm run db:setup
```

O arquivo parece outro fluxo de trabalho do GitHub Actions, mas contém alguns pontos importantes:

- Ele possui um único job chamado `copilot-setup-steps`, executado no GitHub Actions antes o Copilot começar a trabalhar.
- O gatilho `workflow_dispatch` permite executar o fluxo manualmente pela guia **Actions** do repositório.

## Adicionar documentação

Embora todos reconheçam a importância da documentação, muitos projetos têm informações desatualizadas ou não têm documentação. Esse tipo de dívida técnica costuma ficar sem solução, reduzindo a produtividade e dificultando a manutenção e a entrada de novas pessoas desenvolvedoras. Felizmente, o Copilot é eficaz na criação de documentação, e esta é uma issue perfeita para o agente de nuvem.

1. Em uma nova guia, acesse o repositório no github.com.
2. Selecione a guia **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o título como `Code lacks documentation`.
6. Defina a descrição como:

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.

   ![Atribuir o Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

   ![Detalhes da atribuição ao Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecione **Pull Requests**.
11. Abra a PR gerada, cujo título será semelhante a `[WIP]: Code lacks documentation`.
12. Depois de alguns minutos, o Copilot deverá criar uma lista de tarefas.

> [!NOTE]
> Pode levar alguns minutos para a lista de tarefas aparecer. Nesse intervalo, o Copilot cria o ambiente, analisa o projeto e determina o melhor caminho.

13. Revise a lista e as tarefas.
14. Acompanhe a linha do tempo até ver uma atualização indicando que o Copilot começou a trabalhar.
15. Selecione **View session**.

   ![Visualização da sessão do Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Pode ser necessário atualizar a janela para ver o indicador atualizado.

16. Percorra a sessão ao vivo para acompanhar como o Copilot resolve o problema.

Essa execução pode levar vários minutos. Uma das principais vantagens do agente de nuvem é permitir trabalho assíncrono. Vamos aproveitar esse recurso atribuindo outra tarefa ao Copilot e deixando que ela avance enquanto continuamos.

## Adicionar uma seção de jogos relacionados

Uma vantagem importante do agente de nuvem é dividir o trabalho: você pode se concentrar em um conjunto de tarefas enquanto ele trabalha em outro. Vamos atribuir à equipe de design uma seção de jogos relacionados à página de detalhes.

1. Volte ao repositório no github.com.
2. Selecione **Issues**.
3. Selecione **New issue**.
4. Selecione **Blank issue**.
5. Defina o título como `Show related games on the game details page`.
6. Defina a descrição como:

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

7. Selecione **Create**.
8. À direita, selecione **Assign to Copilot**.

   ![Atribuir o Copilot a uma issue](../../../_images/shared-assign-copilot.png)

9. Selecione **Assign**.

Em seguida, você verá um conjunto de 👀 no primeiro comentário da issue, indicando que o Copilot está trabalhando.

![O Copilot usa o emoji de olhos para indicar trabalho em andamento](../../../_images/ex4-issue-eyes-emoji.png)

O Copilot agora trabalha em sua segunda solicitação. Agora você pode voltar a atenção para criar e usar agentes personalizados.

## Resumo e próximos passos

Esta lição apresentou o [agente de nuvem do GitHub Copilot][copilot-agents]. Com ele, você pode atribuir issues e executar trabalho de forma assíncrona para resolver dívidas técnicas, criar recursos ou migrar código entre frameworks.

Você explorou:

- personalização do ambiente de geração de código;
- operações seguras;
- a importância de issues bem definidas;
- atribuição de issues ao Copilot.

Com o agente trabalhando em segundo plano, vamos criar e usar agentes personalizados. [O agente de nuvem também pode usar servidores MCP][cloud-agent-mcp] e possui instruções personalizadas disponíveis.

## Recursos

- [Sobre o agente de nuvem do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas do fluxo de configuração do agente de nuvem][cloud-agent-best-practices]

| [Próxima lição: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
