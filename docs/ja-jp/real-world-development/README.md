---
title: "実世界の開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成されたアプリケーション、共有されたバックログを使用し、ソフトウェア開発ライフサイクル全体で GitHub Copilot を活用します。計画、コード作成、動作テスト、プルリクエストのレビュー、エージェントによる作業管理を反復的に行います。

## シナリオ

あなたは Tailspin Toys の新しい開発者です。Tailspin Toys は、ボードゲーム開発者向けテーマのクラウドファンディングを提供する架空の企業です。チームのバックログは GitHub Issues に登録済みで、フィルターやページネーションなどの機能作業に加え、アクセシビリティやコーディング標準などの品質改善をすぐに着手できます。

## 使用環境を選択

GitHub Copilot は、どの作業環境でも利用できます。構築方法に合った環境を選択してください。各ワークショップは独自のセットアップから始まり、共有された Tailspin Toys のシナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使用します。Plan モードと Autopilot モード、指示、スキル、カスタムエージェント、Playwright MCP、Agent Merge、実用的なスラッシュコマンドを活用します。

### [GitHub Copilot app][app]

並列エージェントセッションを実行し、セッションモードを切り替え、キャンバスで共同作業を行い、デスクトップアプリから GitHub Issues とプルリクエストを管理します。

### [GitHub Copilot cloud agent][cloud]

非同期エージェントに GitHub Issues を割り当て、作業を指示して進捗を監視し、作成されたプルリクエストをレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使用します。エディターから離れずに Copilot Chat のエージェントモード、MCP サーバー、カスタムエージェントを活用します。

[cli]: cli/
[app]: app/
[cloud]: cloud/
[vscode]: vscode/
