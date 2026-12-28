---
title: "第 8 课 - 创建并合并功能拉取请求"
description: "一起审查筛选、指令、技能更新、QA 配置和测试，然后创建拉取请求并使用 Agent Merge。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

筛选实现、指令更新、技能更新、QA 配置和测试都保存在同一分支上。现在将一起审查并创建拉取请求。本课使用 **Agent Merge** 自动处理合并生命周期。

> [!NOTE]
> 实际项目通常会拆分为多个拉取请求。为简化研讨会，本次将筛选和质量工作流集中在一个分支和拉取请求中。

## Agent Merge简介

**Agent Merge**会处理修复 CI、响应审查评论、必要时变基等剩余工作，并在仓库允许时启用 GitHub 自动合并。

## 使用 Agent Merge

1. 返回 Codespace并输入 `/agent`。
2. 选择 **Default**。
3. 输入 `/pr create`创建拉取请求。
4. 输入 `/pr agentmerge`激活 Agent Merge。
5. Copilot 会监控拉取请求上的 CI。全部成功后会执行合并。

> [!IMPORTANT]
> Agent Merge 不会绕过必需批准、分支保护、合并队列、仓库设置或权限限制。若被阻止，请阅读报告原因，并在仓库允许时手动完成审查合并。

下一课将探索更多 Copilot CLI 斜杠命令：[第 9 课][next-lesson]。

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
