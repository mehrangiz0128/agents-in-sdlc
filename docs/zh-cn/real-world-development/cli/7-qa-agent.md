---
title: "第 7 课 - 创建并使用 QA 智能体"
description: "创建可整合议题需求、quality-checks 技能和 Playwright MCP 的 QA 自定义智能体。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

你已使用 `quality-checks`技能运行自动检查，并使用 Playwright MCP 在浏览器中验证筛选体验。本课将把这些能力整合到具有明确 QA 流程的自定义智能体中。

在本课中，你将：

- 了解自定义智能体如何结合指令、技能和 MCP 工具；
- 创建并检查可复用的质量保障配置；
- 选择 QA 智能体并根据筛选议题审查结果。

## 创建 QA 配置

在打开功能拉取请求前，请 Copilot 创建可复用的 QA 配置：

```plaintext
Create a custom agent named QA in .github/agents/qa.agent.md. It should check features against their issues and agreed requirements, follow the repository instructions, run the quality-checks skill, use Playwright MCP to verify behavior, and add tests when coverage is missing.

Have it report each requirement as pass, fail, or blocked with supporting evidence. It must ask before changing implementation code, and it must not commit changes or open pull requests.

Just create the profile for now so I can review it.
```

## 棡查配置

1. 输入 `/diff`并打开 `.github/agents/qa.agent.md`。
2. 检查 `name`和必需的 `description`。
3. 确认 QA 从需求开始、遵循仓库指令、运行 `quality-checks`技能并使用 Playwright MCP。
4. 确认 QA 会提供证据、修改实现代码前询问、且不提交或创建拉取请求。
5. 若配置缺少职责或边界，请让默认智能体修改。

## 针对议题运行 QA

创建配置后，恢复筛选对话并激活 QA：

```plaintext
/agent QA
```

然后询问：

```plaintext
Review the filtering feature against the issue and the decisions in our plan. Is it ready for a PR?
```

审查 QA 报告是否包含支持证据以及每项需求的 pass、fail 或 blocked 状态。

下一课将[创建功能拉取请求并使用 Agent Merge][next-lesson]。

[previous-lesson]: ../6-mcp-playwright/
[next-lesson]: ../8-create-pull-request/
