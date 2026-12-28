---
title: "练习 1 - 自定义指令（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置条件][previous-lesson] · [下一课：智能体模式 →][next-lesson]

上下文是使用生成式 AI 的关键。[指令文件][instruction-files]用于为代码生成提供项目上下文、编码准则和文档标准。

在本练习中，你将：

- 探索仓库级和路径限定的指令文件；
- 在现有指令下生成发行商数据辅助函数；
- 在 `.github/copilot-instructions.md`中添加仓库级标准；
- 再次运行相同提示词并观察代码遵循新标准；
- 提交指令更新和筛选切片。

> [!CAUTION]
> 生成代码可能与既定标准不完全一致。Copilot 具有概率性。本练习的重点是观察指令更新后行为趋势，而不是逐字符匹配。

## 指令文件

Tailspin Toys 的开发准则包括：

- 数据层始终需要单元测试；
- 界面应采用深色模式并具有现代感；
- 使用 TSDoc 文档注释记录代码；
- 在文件头添加说明用途的注释块。

指令文件分为：

- `.github/copilot-instructions.md`：发送给仓库中所有请求的项目级指令；
- `.github/instructions/*.instructions.md`：针对语言、文件类型或任务的指令。

> [!NOTE]
> 在 IDE 中，指令文件用于 Copilot Chat 代码生成，不用于代码补全或下一处编辑建议。

## 探索项目指令

1. 打开 `.github/copilot-instructions.md`并阅读项目简介、**Agent notes**、**Code standards**等部分。
2. 打开 `.github/instructions`并查看 Astro、Drizzle、测试等指令。
3. 打开 `.github/instructions/unit-tests.instructions.md`，查看顶部的 `applyTo`。
4. 打开 `.github/instructions/drizzle.instructions.md`并查看指令间的链接和项目示例。

## 使用更新前的指令

1. 关闭上次练习中的编辑器标签页。
2. 打开 `src/lib/publishers.ts`。
3. 在 Copilot Chat 中选择 **Agent**并发送：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

> [!CAUTION]
> 若 Copilot 已自行添加文档注释仍属正常；本练习重点是更新指令后的一致性改善。

## 添加仓库级标准

在 `.github/copilot-instructions.md`的现有标准下方添加：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存文件。

## 再次运行提示词

在 Copilot Chat 中选择 **New Chat**，重新发送相同提示词。观察新文件是否包含文件注释头和 TSDoc 注释。

下一课将使用智能体模式实现完整功能：[练习 2][next-lesson]。

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
