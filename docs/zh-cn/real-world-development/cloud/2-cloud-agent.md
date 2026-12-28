---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义指令][previous-lesson] |
|:--|

许多组织都需要处理技术债务，例如未解决的安全问题、需要更新的遗留代码，以及因时间不足而长期搁置的功能请求。GitHub Copilot 云智能体可更新代码并添加功能，并以自主方式执行任务。完成工作后，智能体会创建供开发人员审查的草稿拉取请求。

## 场景

Tailspin Toys 的技术债务包括文档缺失和游戏发现体验不足：

- 为所有导出的函数添加 TSDoc 文档注释。
- 在游戏详情页展示同类别的相关游戏，以便用户继续浏览。

本练习将把这些任务异步分配给 Copilot 云智能体。

## GitHub Copilot 云智能体简介

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent)可在后台执行任务。它会创建草稿拉取请求、设置环境并开始工作；你可以在任务进行中或完成后查看会话。

分配议题时，请注意：

- 使用明确、可验证的范围。
- 提供必要上下文和验收标准。
- 在审查拉取请求前检查智能体会话。

## 为云智能体设置开发环境

云智能体使用 [GitHub Actions][github-actions]运行环境。仓库中的 `.github/workflows/copilot-setup-steps.yml` 可在智能体开始工作前安装依赖并准备数据库。

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

## 添加文档议题

1. 在新浏览器标签页中打开仓库。
2. 选择 **Issues**，再选择 **New issue** 和 **Blank issue**。
3. 将 **Title** 设置为 `Code lacks documentation`。
4. 将 **Description** 设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

5. 创建议题并在右侧选择 **Assign to Copilot**。
6. 选择 **Assign**。

## 添加相关游戏功能议题

1. 创建标题为 `Show related games on the game details page` 的议题。
2. 使用以下需求：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

3. 创建议题并分配给 Copilot 云智能体。

> [!NOTE]
> 拉取请求可能经过几分钟才出现。智能体正在设置环境、分析项目并确定实施方案。

## 总结与后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]如何异步处理议题。你已了解环境设置、清晰范围的重要性以及议题分配方式。

继续学习[创建和使用自定义智能体][next-lesson]。

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[github-actions]: https://docs.github.com/actions
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
