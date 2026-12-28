---
title: "第 9 课 - GitHub Copilot CLI 斜杠命令"
description: "探索用于上下文、模型、会话共享和可选云委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Copilot CLI 提供多种斜杠命令，用于高级功能、后台信息和配置。

在本课中，你将：

- 使用 `/context`和 `/compact`管理对话上下文；
- 使用 `/model`选择模型；
- 使用 `/share`导出或共享会话；
- 了解并行工作、worktree 和云委派命令。

## 管理上下文

在大型任务中，对话可能接近模型上下文窗口上限。输入：

```plaintext
/context
```

查看模型、令牌用量以及系统指令、工具、消息和剩余空间如何划分。

使用：

```plaintext
/compact
```

压缩对话；之后再运行 `/context`比较结果。切换到不相关任务时可使用 `/clear`或 `/new`开始新对话。

## 选择模型

输入：

```plaintext
/model
```

查看可用模型和用量信息；保留当前模型、选择其他模型或按 <kbd>Esc</kbd>关闭列表。

## 共享会话

`/share`可以将会话导出为 Markdown 或 HTML、创建共享链接或发布 GitHub gist。

1. 输入 `/help`查看当前版本的分享选项。
2. 使用 `/share file`等适合需求的目标导出本地 Markdown。
3. 发布前审查导出内容；会话可能包含提示词、响应和项目细节。

不要发布团队无意共享的仓库或对话内容。

## 可选：扩展或委派

- `/fleet`将独立子任务分配给多个子智能体并行运行；
- `/worktree`为独立任务创建隔离的 Git worktree；
- `/delegate`将任务委派给异步工作的 Copilot 云智能体。

这些命令可能创建额外 worktree 或远程工作。先创建范围明确的新任务，再审查结果并遵循正常工作流。

下一课将[回顾已学内容][next-lesson]并查看后续学习建议。

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
