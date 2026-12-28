---
title: "练习 0：前置条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 VS Code 练习前，需要准备 Tailspin Toys 仓库副本、codespace，以及 Copilot Chat。

## 设置实验仓库

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 选择 **Use this template**，再选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 根据研讨会组织者的说明操作；否则在可访问 GitHub Copilot 的组织中创建仓库。
4. 记录仓库路径（**organization-or-user-name/repository-name**）。

> [!NOTE]
> 仓库模板会自动创建待办议题。研讨会全程使用这些议题，无需自行创建。

## 创建 codespace

[GitHub Codespaces][codespaces] 是基于云的开发环境，可直接在浏览器中编写、运行和调试代码。

1. 打开新仓库并选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

2. 选择 **Codespaces**选项卡，再选择 **+**创建 Codespace。

    ![创建 codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> 后续练习会使用此 codespace。

> [!NOTE]
> 本研讨会可在 codespace 或本地[开发容器][dev-containers]中运行。若使用本地运行，请在 VS Code 中打开克隆的仓库并选择 **Reopen in Container**。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 使用 GitHub Copilot Chat 和智能体模式

在 Codespace 中打开 Copilot Chat，并在侧栏输入 `Hello world`。

若尚未安装扩展，可从 [Visual Studio Code Marketplace][copilot-chat-extension]安装 **GitHub Copilot Chat**。未登录时按提示登录 GitHub。

## 总结与下一步

继续学习[练习 1 - 自定义指令][next-lesson]。

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
