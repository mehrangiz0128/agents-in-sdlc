---
title: "练习 0：前置条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云智能体练习前，需要准备实验环境。你将创建 Tailspin Toys 仓库的副本，并启动可用于编辑指令文件、审查云智能体工作成果的 [codespace][codespaces]。

## 设置实验仓库

要为要创建的代码创建仓库副本，请基于[模板][template-repository]创建实例。新实例包含实验所需的全部文件。

1. 在新浏览器窗口中打开 [Tailspin Toys 模板][tailspin-template]。
2. 在实验仓库页面选择 **Use this template** 按钮，然后选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果研讨会由 GitHub 或 Microsoft 主办，请遵循导师提供的说明。否则，请在可访问 GitHub Copilot 的组织中创建新仓库。

    ![仓库模板设置](../../../_images/ex0-repository-settings.png)

4. 记录创建的仓库路径（**organization-or-user-name/repository-name**），后续练习会使用它。

## 创建 codespace

[GitHub Codespaces][codespaces] 是基于云的开发环境，可直接在浏览器中编写、运行和调试代码。

1. 打开新创建的仓库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 选项卡，再选择 **+** 按钮创建新的 Codespace。

    ![创建新的 codespace](../../../_images/ex0-create-codespace.png)

> [!CAUTION]
> 后续练习会使用此 codespace。现在请将它保留在浏览器标签页中。

> [!NOTE]
> 本研讨会可在 codespace 或本地[开发容器][dev-containers]中运行。两者都能确保环境具备必要的前置工具。若使用本地运行，请在 VS Code 中打开克隆的仓库，并在提示时选择 **Reopen in Container**。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

你已创建实验仓库副本，并开始创建后续使用的 codespace。

## 下一步

继续添加云智能体遵循的自定义指令：[练习 1 - 自定义指令][next-lesson]。

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[next-lesson]: ../1-custom-instructions/
