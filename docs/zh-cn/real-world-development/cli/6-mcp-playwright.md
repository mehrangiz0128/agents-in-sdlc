---
title: "第 6 课 - 使用 Playwright MCP 验证功能"
description: "在 Copilot CLI 中检查或配置 Playwright MCP，并使用浏览器探索筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

编写代码只是工作的一部分，还需要处理数据、外部服务和自动化。MCP 服务器可让 Copilot 超越 CLI 内置能力并使用外部工具。

## 场景

单元测试和端到端测试很重要，但验证用户界面更新需要实际操作界面。你将让 Copilot 通过浏览器验证筛选功能。

## 添加 Playwright MCP 服务器

如果尚未配置 Playwright MCP，请在 Copilot CLI 中输入：

```plaintext
/mcp add
```

1. 名称输入 `playwright`并按 <kbd>Tab</kbd>。
2. 确认服务器类型为 **STDIO**并按 <kbd>Enter</kbd>。
3. 在 **Command**中输入：

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

4. 按 <kbd>Control</kbd>+<kbd>S</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>S</kbd>（Windows/Linux）保存，再按 <kbd>Esc</kbd>退出。

> [!CAUTION]
> MCP 服务器应当作项目依赖处理。使用前应审查源代码、验证发布者并评估安全影响。

## 请 Copilot 使用 Playwright 检查功能

发送：

```plaintext
Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
```

Copilot 会启动应用、使用 Playwright 与页面交互、停止服务器并报告结果。

下一课将[创建并使用 QA 自定义智能体][next-lesson]。

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
