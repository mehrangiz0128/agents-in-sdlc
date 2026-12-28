---
slug: zh-cn/real-world-development/cloud
title: "GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** 可让 GitHub Copilot 在云端异步工作。你可以在 GitHub 上分配工作，云智能体会在后台进行代码库分析、修改代码并创建拉取请求。

通过这些练习，你将添加云智能体遵循的自定义指令，分配 GitHub 议题并让它实现功能；同时查看并使用自定义智能体塑造工作方式，在智能体仪表板中监控和引导会话，最后审查拉取请求并迭代结果。

## 练习

| 练习 | 主题 | 描述 |
|----------|-------|-------------|
| [0. 前置条件][ex0] | 设置 | 创建代码库和 codespace |
| [1. 自定义指令][ex1] | 上下文 | 添加云智能体遵循的自定义指令 |
| [2. 云智能体][ex2] | 异步智能体 | 将议题分配给 Copilot 云智能体 |
| [3. 自定义智能体][ex3] | 专用智能体 | 审查并使用自定义智能体 |
| [4. 管理智能体][ex4] | 监控 | 监控并引导智能体会话 |
| [5. 迭代][ex5] | 审查 | 审查拉取请求、迭代 Copilot 的工作并确定后续步骤 |

## 前置条件

参加本研讨会前，请确保：

- [ ] 已拥有 GitHub 帐户，并使用有效的 **Copilot Student、Pro、Pro+、Business 或 Enterprise** 计划
- [ ] 已为帐户或组织启用 Copilot 云智能体

> [!TIP]
> 没有付费计划？经验证的学生可通过 [GitHub Education][callout-student-plan-education] 免费使用 GitHub Copilot。**Copilot Student** 计划包含本研讨会使用的智能体、MCP、代码审查和 Copilot CLI 功能。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> 所有计划（Copilot Student、Pro、Pro+、Business 和 Enterprise）均可使用云智能体，只有 Copilot Free 不包含此功能。使用 Copilot Business 或 Enterprise 时，管理员必须为组织启用。

> [!NOTE]
> 本工作流不涉及 MCP。要使用 Copilot MCP 服务器，请参阅 [CLI 工作流](../cli/) 或 [VS Code 工作流](../vscode/)。

## 开始

**[从练习 0：前置条件开始 →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
