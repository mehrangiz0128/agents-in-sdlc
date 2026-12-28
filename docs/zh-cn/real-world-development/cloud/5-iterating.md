---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

你已让 GitHub Copilot 完成文档、相关游戏功能以及无障碍功能等任务。现在需要审查代码变更，并在必要时提供反馈。

> [!NOTE]
> 与传统开发流程一样，生成式 AI 产生的代码仍需人工审查。应通过正常的 DevOps 流程检查文档、相关游戏功能和无障碍功能。

## 安全与 Copilot 云智能体

云智能体异步执行任务，因此会施加以下安全限制：

- 智能体仅能读取仓库，并只能向其使用的分支写入。
- 云智能体在 GitHub Actions 中运行独立、临时的环境。
- 工作流运行前需要人工批准。
- 默认限制对外部资源的访问，包括 MCP 服务器。

## 审查生成的文档

1. 打开仓库并选择 **Pull Requests**。
2. 打开标题类似于 **Add missing documentation** 的拉取请求。
3. 选择 **Files changed** 审查 TSDoc 文档注释、TypeScript 规范和文件注释头。
4. 确认变更无误后，在 **Conversation** 中批准等待运行的工作流。

   ![批准并运行工作流](../../../_images/shared-approve-workflows.png)

## 向 Copilot 请求更改

可在拉取请求的评论或代码行内评论中使用 `@copilot` 请求修改，例如：

- 在每个代码文件顶部添加简要说明。
- 为 TypeScript 和 Astro 文件添加 TSDoc 文档注释。
- 为 Astro 应用结构创建 README。

选择 **View Session** 查看 Copilot 如何创建新会话并修改代码。

## 审查相关游戏功能

1. 打开标题类似于 **Show related games on the game details page** 的拉取请求。
2. 选择 **Files changed**审查生成的代码。
3. 根据需要批准工作流并切换到 Copilot 创建的分支进行手动测试：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

## 审查无障碍功能

无障碍自定义智能体应实现高对比度模式和浅色模式。

1. 打开对应拉取请求并审查其 **Files changed**。
2. 重点检查：
   - 模式切换的 UI 组件；
   - 使用 local storage 保存用户偏好；
   - 高对比度和浅色模式的 CSS；
   - ARIA 标签和键盘导航等无障碍属性；
   - 管理模式切换的 JavaScript/TypeScript。

可在浏览器中切换到 Copilot 分支并测试模式切换是否持续生效。

## 可选练习

- 为游戏详情页创建支持者兴趣表。
- 为游戏列表添加分页。
- 为数据访问辅助函数添加输入验证和错误处理。

## 总结

你已完成云智能体工作流。你已：

- 检查自定义指令；
- 将议题异步分配给 Copilot；
- 创建并使用无障碍自定义智能体；
- 使用智能体页面监控和引导会话；
- 审查拉取请求并请求迭代。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将议题分配给 Copilot][assign-issue]
- [Copilot 云智能体防火墙][agent-firewall]

[github-copilot]: https://github.com/features/copilot
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
