---
title: "练习 1 - 自定义指令（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置条件][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

上下文是使用生成式 AI 的关键。如果任务需要特定方式完成，或者 Copilot 应了解背景信息，就应确保这些上下文可被获取。[指令文件][instruction-files]负责提供此类指导，让 Copilot 不仅了解**要做什么**，还了解**如何做**。

在本练习中，你将：

- 了解仓库级自定义指令和路径限定指令文件如何向 Copilot 提供项目上下文、编码准则和文档标准；
- 在 `.github/copilot-instructions.md` 中添加一项仓库级标准。

> [!NOTE]
> 与 VS Code 和 CLI 工作流不同，本练习不会运行“修改前后”的并排提示词，因为云智能体在 GitHub 上异步工作，实时展示影响比较困难。后续审查云智能体创建的拉取请求时，你可以看到指令文件的影响。

## 指令文件

### 场景

与优秀的开发团队一样，Tailspin Toys 对开发实践有一套准则和要求，包括：

- 数据层始终需要单元测试。
- 用户界面应采用深色模式并具有现代感。
- 应通过 TSDoc 文档注释将文档添加到代码中。
- 每个文件开头应添加说明文件用途的注释块。

通过指令文件，你可以确保 Copilot 按照这些实践要求执行任务。

## 自定义指令

自定义指令用于向 Copilot 提供上下文和偏好，使它更好地理解你的编码风格和需求。指令文件分为两类：

- `.github/copilot-instructions.md`：仓库级指令文件，会发送给该仓库的 **每个** Copilot 请求，其中应包含项目概述、技术栈、全局编码标准等。
- `.github/instructions/*.instructions.md`：针对特定任务或文件类型的指令文件，可定义 TypeScript、Astro、UI 组件或测试等方面的准则。

> [!NOTE]
> 在 IDE 中，指令文件用于 Copilot Chat 的代码生成，而不用于代码补全或下一处编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体会在生成代码时使用仓库级指令和带 `applyTo` frontmatter 的 `*.instructions.md` 文件。

## 探索仓库中的自定义指令文件

1. 打开 `.github/copilot-instructions.md`。
2. 阅读项目简介以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。
3. 打开 `.github/instructions` 文件夹，其中包含 Astro、Drizzle 数据层、测试等指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`，查看顶部的 `applyTo` 字段，它使用 glob（相对于仓库根目录）确定指令适用的文件。例如，`**/*.test.ts` 会匹配所有 TypeScript 测试文件。
5. 阅读项目的单元测试指令。
6. 打开 `.github/instructions/drizzle.instructions.md` 并查看底部；其中会链接到其他指令文件和仓库中的现有示例，便于拆分大型指令集并复用内容。

> [!NOTE]
> `.github/copilot-instructions.md` 中的 **Code formatting requirements** 已定义项目编码标准，但尚未要求使用 TSDoc 文档注释和文件注释头。下一步将添加这些规则。

## 添加仓库级标准

在本练习中，你只需编辑一个项目规则：要求在代码中以 TSDoc 文档注释和文件级注释头记录文档。

1. 在 codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. 重新打开 `.github/copilot-instructions.md`。
3. 找到 **Code formatting requirements** 部分。在现有标准下方添加：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 仓库级文件适合项目范围的标准；语言、文件类型或任务专用指令应放在 `*.instructions.md` 文件中。

## 提交、推送并合并指令更新

云智能体读取它所处理议题目标分支上的指令文件，因此更改必须进入 `main` 分支。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。

## 总结与后续步骤

你已了解 Copilot 如何读取指令文件，并向 `.github/copilot-instructions.md` 添加了仓库级文档标准。

下一步将在 GitHub 上[将第一个议题分配给 Copilot 云智能体][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
