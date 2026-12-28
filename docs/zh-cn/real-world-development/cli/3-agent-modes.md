---
title: "第 3 课 - 智能体模式：Plan 和 Autopilot"
description: "使用 Plan 达成方案共识，使用 Autopilot 根据议题实现筛选功能，并在交互模式中审查结果。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

较大的改动需要更稳健的流程。GitHub Copilot CLI 可融入组织现有流程，确保实现合适的功能并经过充分验证。本课将从 GitHub 议题开始，依次使用 Plan、Autopilot 和交互模式完成筛选功能。

在本课中，你将：

- 根据 GitHub 议题开始新的 Copilot 对话；
- 在 Plan 模式中明确需求；
- 在 Autopilot 模式中实现功能；
- 审查代码并在转发的浏览器中验证。

## 场景

Tailspin Toys 的目录不断扩大，用户需要按类别和发行商筛选游戏。议题描述了功能，但类别组合等细节需要先达成共识再编码。你将使用 Plan 模式明确方案，再使用 Autopilot 有范围地实现。

## 对话模式

**对话模式**控制智能体的自主程度。按 <kbd>Shift</kbd>+<kbd>Tab</kbd>切换：

- **Interactive**：与智能体协作，继续前会等待输入；
- **Plan**：先创建计划，不允许编辑项目文件；
- **Autopilot**：自主编写代码、运行测试并迭代，直至任务完成。

## 从议题开始

1. 返回 Codespace并更新仓库。
2. 确认星级评分拉取请求已合并。
3. 更新 `main`并创建筛选功能分支：

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

4. 启动 Copilot CLI：

   ```bash
   copilot --yolo
   ```

5. 按 <kbd>Tab</kbd>两次打开 **Issues**，按 <kbd>A</kbd>查看所有议题。
6. 选择标题为 **Allow users to filter games by category and publisher** 的议题，按 <kbd>C</kbd>将议题加入提示词。

提示词会引用 `#7`或类似编号，`#`可将 GitHub 议题或拉取请求加入上下文。

## 规划筛选功能

1. 按 <kbd>Shift</kbd>+<kbd>Tab</kbd>进入 Plan 模式。
2. 输入：

   ```plaintext
   Create a plan for implementing this feature.
   ```

3. 回答 Copilot 关于筛选行为的问题。
4. 按 <kbd>Control</kbd>+<kbd>E</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>E</kbd>（Windows/Linux）展开计划并审查。
5. 若任何部分不符合你的决定，请让 Copilot 修改。

## 批准 Autopilot

审查并确认计划后，选择 **Accept plan and build on autopilot (recommended)**。确认模式显示 **Autopilot**，然后观察 Copilot 生成代码、运行测试并迭代。

> [!NOTE]
> 批准可能立即开始实现，因此先完成计划审查。若遇到依赖缺失或端口冲突，应先解决环境问题。

## 审查并验证实现

1. 返回 Interactive 模式。
2. 输入 `/diff`并检查筛选实现及测试。
3. 将结果与议题和规划决策对照。
4. 棉查通过后退出差异视图，并让 Copilot 修复失败检查。

## 浏览器中探索功能

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. 端口 `4321`可用时选择 **Open in Browser**。
3. 测试类别筛选、发行商筛选及组合筛选，并确认重置和空结果行为符合议题。

## 总结与后续步骤

你已使用不同对话模式实现并审查功能。下一课将通过[自定义指令][next-lesson]深入指导代码生成。

[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/
