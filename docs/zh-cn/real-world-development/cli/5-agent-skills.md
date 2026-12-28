---
title: "第 5 课 - 自定义并使用 quality-checks 技能"
description: "探索现有的 quality-checks 技能、自定义结果格式并用其验证筛选功能。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

编写代码只是工作的一部分。除了手动验证和指令文件，你还需要运行测试、lint 和其他 CI 检查。对于这类重复任务，**智能体技能**最合适。

在本课中，你将：

- 探索现有的 `quality-checks`技能；
- 自定义结果格式；
- 重新加载并运行技能。

## 场景

Tailspin Toys 使用 `quality-checks`技能运行单元测试、lint 和类型检查。团队希望改进报告格式，使结果更易阅读。

## 探索技能

智能体技能会按需加载可复用的任务指令、可执行脚本和支持资源。技能通常位于项目的 `.github/skills`目录中，也可位于 `~/.copilot/skills`。

1. 在 Codespaces 编辑器中打开 `.github/skills/quality-checks/SKILL.md`。
2. 阅读顶部的 `name`和 `description`。
3. 阅读技能如何指导测试和 lint 流程。
4. 注意技能尚未包含 **Results output formatting**部分。

## 修改前运行技能

在筛选对话中发送：

```plaintext
Run the quality-checks skill for unit tests, lint, and type checks.
```

阅读报告末尾的结果。

## 自定义报告

在 `SKILL.md`末尾添加：

```markdown
## Results output formatting

Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
```

保存文件。

## 运行更新后的技能

Copilot CLI 无需重启对话即可重新加载技能。

1. 输入：

   ```plaintext
   /skills reload
   ```

2. 再次发送：

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 将新报告与首次报告对比。

下一课将通过 [Playwright MCP 服务器][next-lesson]让 Copilot 直接与站点交互。

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
