---
title: "第 12 课 - 使用 GitHub Pages 部署站点"
description: "使用 GitHub Copilot app 配置 Pages 工作流、审查拉取请求并验证已上线的 Space Quiz。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

通过 GitHub Pages 部署 Space Quiz，让网站拥有公开地址。Copilot 可准备工作流并指导部署，但你仍需负责审查变更并确认站点已上线。

在本课中，你将：

- 请 Copilot 配置 GitHub Pages 部署；
- 合并前审查工作流和拉取请求；
- 跟踪部署并验证发布站点。

## 场景

Space Quiz 已在 GitHub 仓库中，但用户仍需要简单的访问方式。使用 GitHub Pages 发布单文件站点即可通过公开 URL访问，无需添加服务器或运行时依赖。

## 请 Copilot 准备部署

> [!WARNING]
> 创建拉取请求可能提交并推送代码。发送提示词前，请审查批准设置和目标仓库。

在 `space-quiz`会话中发送：

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## 审查工作流和拉取请求

1. 确认仅在仓库没有 README 时才添加。
2. 审查工作流的构建、部署步骤、触发器和权限。
3. 确认工作流从默认分支部署，而不是从未合并的拉取请求部署。
4. 请求必要修正并审查更新后的差异。合并前应等待所需检查通过。

## 授权合并和部署

> [!WARNING]
> 以下提示词授权智能体合并已审查的拉取请求、修改仓库 Pages 设置并发布站点。请仅在完成审查并确认仓库和拉取请求后发送。

将 `<PR_NUMBER>`替换为已审查的拉取请求编号：

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![三阶段示意图：已合并的 space-quiz 拉取请求、成功运行的 GitHub Actions Deploy website 工作流，以及位于 yourname.github.io/space-quiz/ 的上线站点。](../../../_images/first-steps-app-pages-deploy.svg)

## 验证部署

1. 等待 GitHub Actions 部署运行成功。
2. 打开报告的 URL并确认 Space Quiz 可以加载。

只有部署成功且站点可访问时，才能认为任务完成。

## 总结与后续步骤

继续学习[第 13 课：回顾与后续步骤][next-lesson]。

[next-lesson]: ../13-review/
