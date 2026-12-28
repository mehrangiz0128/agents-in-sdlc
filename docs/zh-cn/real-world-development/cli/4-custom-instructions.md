---
title: "第 4 课 - 使用自定义指令指导 Copilot"
description: "探索仓库指令，添加文档标准，并将其应用于筛选代码。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

上下文是使用生成式 AI 的关键。[指令文件][instruction-files]不仅说明需要什么代码，还说明代码应如何构造。本课将探索 Copilot 使用的指令、添加文档标准，并应用到筛选功能。

## 场景

Tailspin Toys 的开发准则包括：

- 注释应说明意图和不明显的决策，而不是复述代码。
- `db/` 和 `src/lib/` 中导出的函数应使用 TSDoc/JSDoc说明用途、参数和返回值，并在适用时包含可注入的 `db`参数。
- 可复用的 Astro 组件应记录其 `Props`契约。
- 保留现有格式和 lint 指导。

## 指令文件

有两类指令文件：

- `.github/copilot-instructions.md`：发送给仓库中所有 Copilot 请求的项目级指令；
- `.github/instructions/*.instructions.md`：针对语言、文件类型或任务的路径限定指令。

> [!NOTE]
> 其他指令格式和支持因环境而异。使用前请查阅[自定义指令支持参考][custom-instructions-support]。

## 探索项目中的指令

1. 在 Codespaces 编辑器中打开 `.github/copilot-instructions.md`。
2. 查看项目简介和编码指导。
3. 打开 `.github/instructions`并探索 Astro、Drizzle、测试等指令。
4. 打开 `.github/instructions/unit-tests.instructions.md`，查看顶部的 `applyTo`。
5. 打开 `.github/instructions/drizzle.instructions.md`，查看指令间的链接以及项目示例。

## 更新指令

在 `.github/copilot-instructions.md`中找到约第 35 行的 **Code formatting guidance**，添加：

```markdown
- All new TypeScript should contain TSDocs comments for documentation purposes.
```

## 使用更新后的指导

Copilot CLI 在对话开始时加载仓库指令。

1. 如果筛选对话仍在运行，输入 `/exit`。
2. 在 `game-filters-cli`分支的仓库根目录恢复会话：

   ```bash
   copilot --resume
   ```

3. 请求 Copilot 应用更新后的指导：

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. 输入 `/diff`并检查新增的 TSDoc 注释。

下一课将[自定义并运行可复用的质量检查技能][next-lesson]。

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
