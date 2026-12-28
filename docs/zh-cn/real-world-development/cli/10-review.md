---
title: "第 10 课 - 总结与后续步骤"
description: "回顾 Copilot CLI 工作流、两个拉取请求、可复用自定义项和其他资源。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

你已在持续的 Tailspin Toys 工作流中使用 GitHub Copilot CLI：

- 准备 Codespace、安装 Copilot CLI、探索项目并找到筛选议题；
- 添加星级评分，在转发的浏览器中审查并合并首个拉取请求；
- 从议题开始，在 Plan 模式中规划，在 Autopilot 模式中构建，并在交互模式中审查；
- 使用自定义指令、定制 `quality-checks`技能并运行检查；
- 配置 Playwright MCP 并在真实浏览器中验证功能；
- 创建 QA 自定义智能体并评估需求、覆盖率和浏览器证据；
- 审查完整筛选改动并为拉取请求授权 Agent Merge；
- 探索上下文、模型、共享和云委派等斜杠命令。

## 更多可探索的功能

- `/review`请求代码审查智能体分析改动；
- `/rubber-duck`讨论问题并获得另一视角；
- `/fleet`并行编排独立子任务；
- `/worktree`隔离独立任务；
- `/delegate`将任务委派给 Copilot 云智能体。

## 后续步骤

使用工具最好的提升方式就是持续实践。可将其用于生产代码、个人项目或长期想做却未开始的小应用。与团队分享经验并向其他团队学习。

如需继续探索，可使用可选的[Foundry Backer Concierge 系列][foundry]；也可比较 [VS Code 工作流][vscode]、[GitHub Copilot app 工作流][app]或[Copilot 云智能体工作流][cloud]。

## 资源

- [关于 GitHub Copilot CLI][about-cli]
- [Copilot CLI 命令参考][cli-reference]
- [自定义 Copilot CLI][customize-cli]
- [使用 Copilot CLI 管理拉取请求][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
