---
title: "练习 3 - 使用 Playwright MCP 测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：智能体模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

用智能体模式构建筛选功能后，需要在浏览器中确认它确实可用。本课使用 **Playwright MCP 服务器**让 Copilot 驱动真实浏览器测试功能，并创建拉取请求。

## 什么是 MCP？

[Model Context Protocol (MCP)](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)让 Copilot 与外部工具和服务通信。

常用 MCP 服务器包括：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：管理仓库、议题和拉取请求；
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 自动化浏览器。

> [!CAUTION]
> 应像对待其他依赖一样审查 MCP 服务器的源代码、发布者和安全影响。

## 添加 Playwright MCP

在 `.vscode/mcp.json`中将 `playwright`与 `github`配置在一起：

```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    },
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest", "--headless"]
    }
  }
}
```

保存文件并选择 **Start**启动服务器。若 VS Code 请求确认，请审查配置后选择信任。

## 测试筛选功能

使用以下提示词：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

根据验收标准审查报告；若行为异常，请让 Copilot 修正后再创建拉取请求。

## 发布分支并创建拉取请求

1. 在 **Source Control**中审查并暂存 Copilot 的修改。
2. 使用 **Sparkle**生成提交消息并选择 **Publish**。
3. 在 Copilot Chat 中新建会话并发送：

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 审查生成的拉取请求链接，但暂不合并。

下一课将[创建自定义智能体][next-lesson]来处理无障碍审查。

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
