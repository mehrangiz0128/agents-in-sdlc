---
title: "练习 2 - 使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用更新通常涉及多个文件、测试和调试。Copilot 智能体模式可自主探索项目结构、协调修改、运行任务并修正发现的错误。

> [!NOTE]
> 智能体模式主要在 IDE 内工作，可快速反馈并交互；云智能体则异步处理议题和拉取请求。

## 场景

随着游戏数量增加，你希望用户能够按类别和发行商筛选。上一课已添加发行商辅助函数，本课将完成数据层、界面和测试。

## 启动 Tailspin Toys

1. 在 Codespace 中打开终端并切换到筛选分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

2. 启动应用：

   ```bash
   npm run dev
   ```

3. Codespace 报告端口 `4321`可用时，选择链接打开站点。

## 查看待办议题

在 Copilot Chat 中选择 **Agent**并发送：

```plaintext
Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
```

审查生成的议题列表以及 Copilot 的优先级建议。

## 实现筛选功能

筛选功能至少需要：

- 在数据层添加或完善筛选逻辑；
- 为筛选行为添加或更新测试；
- 更新游戏列表页以提供筛选界面。

在 Copilot Chat 中选择 UI 指令文件并发送：

```plaintext
Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
```

Copilot 会探索项目、修改数据层和界面、运行测试并迭代修正。审查每个差异并在文件修改就绪时选择 **Keep**或 **Undo**。

下一课将使用 [Playwright MCP][next-lesson]在浏览器中验证功能。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
