---
title: "実世界の開発"
slug: ja-jp/real-world-development
authors:
  - geektrainer
lastUpdated: 2026-09-16
---

現実的なシナリオ、完成されたアプリケーション、共有されたバックログを使い、ソフトウェア開発ライフサイクル全体で GitHub Copilot を体験します。変更の計画、コードの作成、動作のテスト、pull request のレビュー、エージェントによる作業管理を反復的に行います。

## シナリオ

あなたは架空のボードゲーム企業 Tailspin Toys の新しい開発者です。チームのバックログは GitHub issue として登録されており、取り組む準備ができています。フィルタリングやページネーションなどの機能開発に加え、アクセシビリティやコーディング標準などの品質改善も含まれています。

## 環境を選択

GitHub Copilot は、作業場所に合わせて利用できます。好みの構築方法に合った環境を選択してください。各ワークショップは独自のセットアップから始まり、共有の Tailspin Toys シナリオを使用します。

### [GitHub Copilot CLI][cli]

ターミナルでエージェント型アシスタントを使用します。プランモード、Autopilot モード、instruction、skill、カスタムエージェント、Playwright MCP、Agent Merge、実用的な slash command を扱います。

### [GitHub Copilot app][app]

並行するエージェントセッションを実行し、セッションモードを切り替え、キャンバスで共同作業し、デスクトップ app で GitHub issue と pull request を管理します。

### [GitHub Copilot cloud agent][cloud]

GitHub issue を非同期エージェントに割り当て、作業を導き、進捗を監視し、エージェントが作成する pull request をレビューします。

### [Visual Studio Code][vscode]

Visual Studio Code と GitHub Codespaces で GitHub Copilot を使用します。エディターを離れずに、Copilot Chat のエージェントモード、MCP server、カスタムエージェントを扱います。

[cli]: ./cli/
[vscode]: ./vscode/
[cloud]: ./cloud/
[app]: ./app/
