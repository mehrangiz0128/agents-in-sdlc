---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)** を使用すると、GitHub Copilot がクラウドで非同期に作業します。GitHub 上で作業を割り当てると、cloud agent がバックグラウンドでリポジトリを調査し、変更を行い、プルリクエストを作成します。作業中も別の作業を続けられます。

これらの演習では、cloud agent が従うカスタム指示を追加し、GitHub Issue を割り当てて実装を任せます。カスタムエージェントを使って作業方法を調整し、agents ダッシュボードでセッションを監視・操作し、最後にプルリクエストをレビューして結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリと Codespace を作成 |
| [1. カスタム指示][ex1] | コンテキスト | cloud agent が従うカスタム指示を追加 |
| [2. Cloud Agent][ex2] | 非同期エージェント | Copilot cloud agent に Issue を割り当て |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを確認して使用 |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視し操作 |
| [5.反復改善][ex5] | レビュー | PR をレビューし、Copilot の作業を反復改善して次の手順を選択 |

## 前提条件

ワークショップに参加する前に、次の条件を確認してください。

- [ ] GitHub アカウントと有効な **Copilot Student、Pro、Pro+、Business、または Enterprise** プラン
- [ ] アカウントまたは組織で Copilot cloud agent が有効になっていること

> [!TIP]
> 有料プランをお持ちでない場合は、確認済みの学生は [GitHub Education][callout-student-plan-education] を通じて GitHub Copilot を無料で利用できます。**Copilot Student** プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI 機能が含まれています。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Cloud agent は **Copilot Student、Pro、Pro+、Business、Enterprise** で利用できます。Copilot Free を除くすべてのプランで利用可能です。Copilot Business または Enterprise では、管理者が組織で有効化する必要があります。

> [!NOTE]
> このハーネスでは MCP を扱いません。MCP サーバーを使用するには、[CLI ハーネス](../cli/)または [VS Code ハーネス](../vscode/)を参照してください。

## はじめに

**[演習 0: 前提条件から開始する →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
