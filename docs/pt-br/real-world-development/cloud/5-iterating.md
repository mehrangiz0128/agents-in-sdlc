---
title: "Exercício 5: Iterar sobre o trabalho do GitHub Copilot"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

## Revisar o trabalho

Ao longo deste laboratório, você trabalhou com o GitHub Copilot em várias tarefas voltadas à melhoria da experiência do usuário e à adição de funcionalidades. Você pediu ao Copilot que adicionasse documentação ao código, criasse um recurso de jogos relacionados para a equipe de design iterar e implementasse recursos de acessibilidade, incluindo alternadores de modos de alto contraste e claro. Vamos explorar as alterações de código e, se necessário, fornecer feedback ao Copilot para melhorar o trabalho.

### Cenário

Como já foi destacado várias vezes, os fundamentos do design de software e de DevOps não mudam com a IA generativa. Sempre devemos revisar o código gerado e seguir nosso processo normal de DevOps. Com isso em mente, revise as sugestões do GitHub Copilot para criar a documentação, o recurso de jogos relacionados e os recursos de acessibilidade antes de liberar a revisão para o restante da equipe.

## Segurança e agente de nuvem do GitHub Copilot

Como o agente de nuvem do Copilot executa tarefas de forma assíncrona e sem supervisão, certas restrições de segurança foram implementadas para manter tudo seguro. Elas incluem:

- O Copilot tem somente leitura no repositório e acesso de escrita apenas à branch que usará para o código.
- O agente de nuvem é executado dentro do GitHub Actions, em um ambiente separado e temporário.
- Qualquer fluxo de trabalho do GitHub Actions exige aprovação de uma pessoa antes da execução.
- O [acesso a recursos externos é limitado por padrão][agent-firewall], inclusive para servidores MCP.

## Revisar a documentação gerada

Comece explorando a primeira pull request (PR) gerada pelo agente de nuvem do GitHub Copilot, que adiciona documentação ao código. Você realizará esta tarefa pela interface padrão de PR no GitHub.com.

> [!NOTE]
> Ao explorar a PR, você pode ver um aviso informando que o GitHub Copilot foi bloqueado por um firewall. Isso é esperado, pois o Copilot tem acesso limitado a recursos externos por padrão, inclusive a servidores MCP externos. Se quiser, você pode [personalizar ou desativar o firewall do agente de nuvem][agent-firewall].

1. Volte ao seu repositório no github.com.
2. Selecione **Pull Requests** para abrir a lista de pull requests.
3. Abra a pull request com título semelhante a **Add missing documentation** ou outro título mais completo.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando na tarefa, a pull request conterá a marca **[WIP]**. Nesse caso, aguarde a conclusão. Isso pode levar alguns minutos; use esse intervalo para refletir sobre o que aprendeu.

4. Quando a pull request estiver pronta, selecione a guia **Files changed** e revise as alterações.

   ![Guia Files changed](../../../_images/shared-pr-files-changed.png)

5. Explore o código atualizado, que inclui os novos comentários TSDoc e outras documentações. As alterações exatas podem variar.

   Ao examinar as alterações, procure comentários TSDoc, convenções de TypeScript e cabeçalhos de comentário. Eles vêm dos arquivos de instruções personalizados que você revisou no início do Exercício 2.

6. Depois de revisar as atualizações e confirmar que tudo está correto, volte à guia **Conversation** e role até o fim.
7. Você verá um indicador informando que alguns fluxos de trabalho aguardam aprovação.
8. Se houver fluxos aguardando aprovação, selecione **Approve and run workflows**.

   ![Aprovar e executar fluxos de trabalho](../../../_images/shared-approve-workflows.png)

9. Os fluxos serão colocados na fila na seção de verificações da pull request. Se tudo estiver correto, as verificações do projeto passarão para o aplicativo Astro único. Isso pode levar alguns minutos.

## Solicitar alterações ao GitHub Copilot

Trabalhar com o Copilot em uma pull request não é uma via de mão única. Você também pode mencionar o Copilot em comentários, como faria com outras pessoas da equipe, na PR ou em comentários embutidos no código. O Copilot verá esses comentários e iniciará outra sessão para tratá-los. Como os resultados não são determinísticos, não fornecemos um texto prescritivo do que solicitar. Alguns exemplos:

- Adicionar cabeçalhos de comentário no início de cada arquivo de código com uma breve descrição do conteúdo.
- Adicionar comentários TSDoc a arquivos TypeScript e Astro.
- Criar um README descrevendo a estrutura do aplicativo Astro.

1. Adicione um comentário solicitando uma alteração na documentação gerada e mencione **@copilot**, como faria com qualquer usuário. Use uma das ideias acima ou outra sugestão sobre a documentação desejada no código.
2. Selecione **View Session** para acompanhar o trabalho do Copilot. Observe que ele inicia uma nova sessão para fazer as atualizações.
3. Selecione **Back to pull request** para retornar à pull request.

   ![Voltar à pull request](../../../_images/ex7-back-to-pr.png)

4. Quando o Copilot concluir as alterações, uma nova confirmação aparecerá na pull request.
5. Selecione **Files changed** para revisar as alterações.

Continue iterando até ficar satisfeito. Quando estiver pronto, converta a PR de rascunho em pronta para revisão e faça o merge na branch main.

![Converter a PR para pronta](../../../_images/ex7-ready-for-review.png)

## Revisar o recurso de jogos relacionados

Retorne à PR que o Copilot criou para resolver a issue sobre a exibição de jogos relacionados na página de detalhes.

1. Volte ao seu repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Selecione a PR cujo título seja semelhante a **Show related games on the game details page**.
4. Selecione **Files changed** para revisar o código gerado.
5. Depois de revisar as atualizações e confirmar que tudo está correto, volte à guia **Conversation**.
6. Se alguns fluxos de trabalho estiverem aguardando aprovação, selecione **Approve and run workflows**.
7. Aguarde as verificações da aplicação Astro única serem concluídas.
8. **Opcional:** alterne para essa branch no Codespace para testar manualmente o recurso de jogos relacionados. No terminal, execute:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

O Copilot criou o recurso de jogos relacionados. Você pode continuar trabalhando iterativamente com o agente de nuvem para solicitar atualizações, como alterar a quantidade de jogos exibidos ou garantir a adição de cabeçalhos e comentários TSDoc.

## Revisar os recursos de acessibilidade

Por fim, revise os recursos de acessibilidade implementados pelo agente personalizado de acessibilidade. Esta PR deve incluir o modo de alto contraste atribuído no Exercício 3 e o modo claro solicitado no Exercício 4.

1. Volte ao repositório no GitHub.com.
2. Selecione a guia **Pull Requests**.
3. Abra a PR com título semelhante a **Add high contrast mode to website**.

> [!NOTE]
> Se o Copilot ainda estiver trabalhando, a PR conterá a marca **[WIP]**. Aguarde a conclusão.

4. Selecione **Files changed** e revise o código gerado.
5. Examine a implementação, com atenção especial a:
   - componentes da interface de alternância entre modos;
   - uso de local storage para manter preferências;
   - alterações de CSS ou estilo nos modos de alto contraste e claro;
   - atributos de acessibilidade, como rótulos ARIA e navegação pelo teclado;
   - código JavaScript/TypeScript que gerencia a troca de modos.

6. Depois da revisão, volte à guia **Conversation** e aprovações de fluxos pendentes.
7. Aguarde as verificações do projeto serem concluídas.
8. **Opcional:** alterne para a branch no Codespace e teste manualmente os modos de alto contraste e claro no navegador.

Observe como o agente personalizado de acessibilidade orientou o Copilot a implementar os recursos seguindo boas práticas de acessibilidade. Se encontrar alguma preocupação, mencione **@copilot** em um comentário para solicitar atualizações.

## Exercício opcional — continue delegando

O agente de nuvem funciona melhor quando você pode entregar itens reais do backlog e dedicar-se a outras tarefas. Cadastre mais issues no repositório e atribua-as ao Copilot. Algumas ideias:

- Criar um formulário de interesse de apoiador na página de detalhes do jogo.
- Implementar paginação na página da lista de jogos.
- Adicionar validação de entrada e tratamento de erros aos helpers de acesso a dados.

## Resumo

Você concluiu o workshop do agente de nuvem. Ao longo destas lições, você:

- **inspecionou os arquivos de instruções personalizados** fornecidos pelo repositório e viu seus efeitos na saída do agente;
- **atribuiu issues ao agente de nuvem** e acompanhou a configuração do ambiente, o planejamento e a execução assíncrona;
- **criou e usou um agente personalizado** de acessibilidade para adicionar alternadores de modos claro e de alto contraste;
- **usou a página de agentes do Copilot como centro de controle** para monitorar e orientar a sessão de acessibilidade;
- **revisou e iterou nas pull requests do agente de nuvem**, mencionando `@copilot` e aprovando fluxos de trabalho.

## Revisão e próximos passos

Você concluiu o workshop do agente de nuvem. Se quiser continuar explorando, os outros workshops complementam o que você praticou aqui:

- 🖥️ **[Workshop de VS Code](../../vscode/)** — explore o modo agente do Copilot Chat e a integração MCP diretamente no IDE.
- 💻 **[Workshop de CLI](../../cli/)** — implemente duas alterações revisadas pelo terminal com os modos Plan e Autopilot, habilidades de agentes, um agente personalizado de QA, Playwright MCP e o Agent Merge.

## Recursos

- [GitHub Copilot][github-copilot]
- [Sobre agentes do Copilot][copilot-agents]
- [Atribuir issues do GitHub ao Copilot][assign-issue]
- [Práticas recomendadas para configurar o agente de nuvem][cloud-agent-best-practices]
- [Configurar o firewall do agente de nuvem][agent-firewall]

---

| [← Lição anterior: Gerenciar agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
