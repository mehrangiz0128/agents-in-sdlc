---
title: "第 2 课 - 添加星级评分：快速实现的改动"
description: "使用 Copilot CLI 修改游戏卡片，在转发的浏览器中审查，并通过首个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

现在你已安装 Copilot CLI并尝试过对话，可以开始修改项目。先做一个小改动：游戏数据中已有星级评分，但首页游戏卡片尚未显示它。你将让智能体显示评分、审查改动并合并首个拉取请求。

在本课中，你将：

- 在功能分支上开始一次聚焦的 Copilot 对话；
- 请求智能体对项目做小幅修改；
- 使用 `/diff` 审查修改；
- 运行应用并在转发的浏览器中确认修改；
- 创建并合并首个拉取请求。

## 场景

Tailspin Toys 中每款游戏都有星级评分，并且详情页已显示该评分。但首页卡片仅显示标题、类别、发行商和描述。作为热身练习，你将让智能体在每张卡片上显示现有评分。

## 开始对话并请求修改

1. 返回 Codespace。
2. 如果终端未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 使用以下命令启动 Copilot：

   ```bash
   copilot --yolo
   ```

4. 使用 `/new` 并按 <kbd>Enter</kbd>开始新会话。
5. 使用以下提示词：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

## 审查差异

所有 AI 生成的改动在合并前都应审查。

1. 输入 `/diff`并检查每个变更文件。
2. 确认卡片有评分时显示数字，`starRating` 为 `null`时显示 `No rating yet`。
3. 确认测试覆盖两种状态。
4. 检查智能体运行的检查结果，并让它修复失败项。

> [!NOTE]
> 生成式 AI 具有概率性，因此具体实现可能不同，应审查行为而不是期望完全一致的代码。

## 检查修改

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. 端口 `4321`可用时选择 **Open in Browser**。
3. 确认卡片显示五分制评分。
4. 请 Copilot 停止服务器。

## 创建并合并首个拉取请求

1. 请默认智能体提交修改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。Copilot CLI 会推送提交并显示拉取请求 URL。
3. 审查变更文件和检查，然后选择 **Merge pull request**并确认合并。
4. 使用 `/exit`退出 Copilot CLI，并更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结与后续步骤

恭喜！你已使用 GitHub Copilot CLI 完成首个改动并合并拉取请求。

下一课将从筛选议题出发，使用 Plan 和 Autopilot 模式：[第 3 课][next-lesson]。

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
