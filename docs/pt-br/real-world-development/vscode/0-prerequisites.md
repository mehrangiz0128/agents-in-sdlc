---
title: "Exercício 0: Pré-requisitos"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Antes de iniciar os exercícios de VS Code, prepare todo o ambiente. Você criará sua própria cópia do repositório Tailspin Toys, iniciará um [codespace][codespaces] e confirmará que o Copilot Chat está disponível no editor.

## Configurar o repositório do laboratório

1. Em uma nova janela do navegador, acesse o [modelo Tailspin Toys][tailspin-template].
2. Selecione **Use this template** e depois **Create a new repository**.

   ![Botão Use this template](../../../_images/ex0-use-template.png)

3. Se estiver participando de um evento organizado pelo GitHub ou pela Microsoft, siga as instruções das pessoas mentoras. Caso contrário, use uma organização em que você tenha acesso ao GitHub Copilot.

   ![Configurações do modelo de repositório](../../../_images/ex0-repository-settings.png)

4. Anote o caminho criado (**organization-or-user-name/repository-name**).

> [!NOTE]
> **Seu backlog está pronto**
>
> Ao criar o repositório a partir do modelo, um backlog de issues do GitHub é criado automaticamente. Você trabalhará com essas issues durante todo o workshop.

## Criar um codespace

O [GitHub Codespaces][codespaces] é um ambiente de desenvolvimento baseado em nuvem que permite escrever, executar e depurar código no navegador.

1. Acesse o repositório criado.
2. Selecione o botão verde **Code**.
3. Na guia **Codespaces**, selecione **+** para criar um codespace.

   ![Criar um codespace](../../../_images/ex0-create-codespace.png)

A criação pode levar vários minutos. Quando estiver pronto, mantenha-o aberto para os próximos exercícios.

> [!NOTE]
> Este workshop pode ser executado em um codespace ou em um [dev container][dev-containers] local. Ambos fornecem os pré-requisitos necessários.

## Usar o GitHub Copilot Chat e o modo agente

Para acessar o modo agente do Copilot Chat, a extensão GitHub Copilot Chat precisa estar instalada no IDE.

> [!TIP]
> Se não estiver instalada, você pode [instalá-la no Marketplace do Visual Studio Code][copilot-chat-extension]. Em seguida, abra a visão de extensões, procure **GitHub Copilot Chat** e selecione **Install**.

1. Volte ao codespace.
2. Abra o Copilot Chat pela barra superior do editor.
3. Digite `Hello world` e pressione Enter.
4. Se solicitado, autentique-se com sua conta do GitHub.
5. Confirme que a janela do Copilot Chat apareceu.

## Resumo

Você criou uma cópia do repositório e um codespace pronto para o workshop.

## Próxima etapa

Continue no [Exercício 1 - Instruções personalizadas][next-lesson].

## Recursos

- [Visão geral do GitHub Codespaces][codespaces]
- [Criar um repositório a partir de um modelo][template-repository]
- [Introdução aos Codespaces][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
