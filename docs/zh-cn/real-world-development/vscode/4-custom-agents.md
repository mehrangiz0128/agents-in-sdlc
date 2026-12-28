---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[自定义智能体][custom-agents-concept]是为特定任务或领域定制的 AI 助手。智能体在仓库的 `.github/agents`目录中通过 Markdown 文件定义，可提供专门指令、最佳实践、编码模式和领域知识。

自定义智能体文件至少包含 `name`和 `description`的 YAML frontmatter，后面是定义行为和指令的 Markdown 提示词。

> [!NOTE]
> 自定义智能体没有唯一正确的编写方式，应在环境中测试并迭代。

## 场景

设计团队希望实现可切换的高对比度模式。无障碍至关重要，因此你将使用无障碍自定义智能体生成功能。

在本练习中，你将：

- 审查现有的无障碍自定义智能体；
- 在 Copilot Chat 中使用该智能体实现高对比度模式。

## 查看无障碍智能体

1. 从 `main`创建新分支：

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. 打开 `.github/agents/accessibility.md`并查看 `name`和 `description`。

> [!CAUTION]
> 自定义智能体的 frontmatter 中必须包含 `name`和 `description`。

3. 查看智能体对无障碍网站、最佳实践、HTML/CSS/JavaScript 示例以及常见错误的指导。

## 在 Copilot Chat 中使用智能体

1. 在 Copilot Chat 中选择 **Agent**。
2. 在智能体下拉列表中选择 **Accessibility agent**。
3. 发送：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

4. 审查每个文件差异并在就绪时选择 **Keep**或 **Undo**。

下一课将[监控并引导智能体工作][next-lesson]。

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
