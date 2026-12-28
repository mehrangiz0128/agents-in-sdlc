---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

智能体模式会自主探索代码库、提出修改、编辑文件并运行命令。Copilot Chat 会实时显示工具调用和文件差异，你可以逐项接受或拒绝修改，并通过后续提示词引导会话。

在本课中，你将：

- 实时监控无障碍智能体的工作；
- 审查并接受或拒绝文件修改；
- 在会话进行中添加浅色模式切换。

## 监控进度

1. 返回练习 4 的 Copilot Chat。
2. 随着智能体工作，查看文件读取、编辑和终端命令。
3. 对每个差异选择 **Keep**接受或 **Undo**撤销。
4. 查看顶部的 **Files changed**了解完整修改集。

> [!NOTE]
> 若工具调用需要权限，智能体会暂停并显示 **Allow**提示。仅批准你确认安全的命令。

## 添加浅色模式

在同一对话中发送：

```plaintext
Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
```

审查智能体新提出的修改，并在必要时使用后续提示词纠正方向。

## 审查修改集

提交前：

1. 打开 VS Code 的 **Source Control**。
2. 审查全部修改文件。
3. 检查 ARIA 属性、键盘导航、语义化 HTML 和 local storage 持久化。
4. 确认无误后暂存并提交。

下一课将发布无障碍工作并审查拉取请求。

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
