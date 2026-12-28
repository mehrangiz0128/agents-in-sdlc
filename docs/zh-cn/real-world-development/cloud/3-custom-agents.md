---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[自定义智能体][custom-agents-concept]是为开发工作流中的特定任务或领域定制的 AI 助手。智能体在仓库的 `.github/agents` 目录中通过 Markdown 文件定义，可提供专注的指令、最佳实践、编码模式和领域知识。

自定义智能体文件由 YAML frontmatter（至少包含 `name` 和 `description`）和 Markdown 提示词组成。

### 自定义智能体与智能体技能的区别

[智能体技能][agent-skills-concept]主要也是由 Markdown 文件定义，用于告诉 AI 如何执行操作。可简单理解为：**自定义智能体是执行者**，**技能是工具**。

> [!NOTE]
> 自定义智能体没有唯一正确的编写方式。应在具体环境中测试并迭代，找到适合当前场景的方案。

## 场景

Tailspin Toys 致力于让所有用户都能访问平台。设计团队希望实现可切换的高对比度模式，并把无障碍要求交给专用智能体处理。

## 查看无障碍自定义智能体

仓库已包含无障碍自定义智能体。

1. 打开 `.github/agents/accessibility.md`。
2. 注意必需的 `name` 和 `description` 字段。
3. 查看智能体对以下内容的指导：
   - 创建无障碍网站时的核心职责。
   - 无障碍最佳实践。
   - HTML、CSS 和 JavaScript 示例。
   - 常见陷阱和错误。

> [!CAUTION]
> 自定义智能体的 frontmatter 中必须包含 `name` 和 `description`。

## 创建并分配议题

1. 打开仓库并选择 **Issues**，再选择 **New issue**。
2. 将 **Title** 设置为 `Add high contrast mode to website`。
3. 将 **Description** 设置为：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

4. 创建议题并选择右侧的 **Assign to Copilot**。
5. 从自定义智能体列表中选择 **Accessibility agent**。

    ![云智能体分配界面，突出显示自定义智能体和无障碍智能体](../../../_images/ex5-select-custom-agent.png)

6. 选择 **Assign**。Copilot 会在后台处理任务。

## 总结与后续步骤

本课介绍了 GitHub Copilot 中用于特定领域的自定义智能体。智能体可将团队专业知识和标准固化为可复用的指令。

接下来学习[监控并引导智能体会话][next-lesson]。

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
