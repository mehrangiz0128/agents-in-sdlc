---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

云智能体虽然以异步方式自主运行，但监控任务仍然重要。GitHub 上的[智能体页面][agents-page]可集中查看所有带有开放拉取请求的智能体任务，并可引导进行中的会话。

在本课中，你将：

- 使用智能体页面监控云智能体任务；
- 引导进行中的会话，以请求附加功能。

## 场景

创建高对比度模式后，团队希望同时添加浅色模式。由于高对比度模式的工作已在进行中，最直接的做法是在进行中的会话中请求增加浅色模式。

## 查看云智能体任务

1. 打开 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 查看分配给 Copilot 的任务，例如：
   - 更新代码文档；
   - 生成用于修改游戏的 API；
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，查看 Copilot 已执行的步骤，例如检出代码、创建环境、设置 MCP 服务器或完成任务。

> [!NOTE]
> 根据 Copilot 的工作状态和采用的方案，实际步骤可能有所不同。

4. 查看右侧的拉取请求窗格，以监控变更。

## 引导云智能体

1. 选择与添加高对比度模式相关的会话。

   ![任务控制中心中的无障碍会话](../../../_images/ex6-accessibility-session.png)

2. 等待会话完成设置并开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中发送：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中的引导会话对话框](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd> 发送提示词。
5. 查看 Copilot 如何确认并纳入新请求。

## 总结与后续步骤

本课介绍了智能体页面，及如何监控任务、引导进行中的会话和调整范围。

接下来学习[迭代 Copilot 创建的拉取请求][next-lesson]。

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
