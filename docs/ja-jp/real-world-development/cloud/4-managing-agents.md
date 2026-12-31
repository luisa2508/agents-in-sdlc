---
title: "演習4 - エージェントの監視と管理"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

直近の演習では、ユーザー体験の改善と機能追加という3つのタスクをCopilot cloud agentに割り当てました。cloud agentは非同期・自律的に動作しますが、タスクを監視できることも重要です。GitHub.comの[agentsページ][agents-page]など、割り当て済みタスクを管理するツールがあります。このmission controlで、すべてのエージェントタスクを確認し、実行内容を調査し、進行中セッションに方向を与えられます。

このレッスンでは、次のことを行います。

- agentsページを使ってcloud agentタスクを監視する。
- 実行中セッションに追加機能を依頼する。

## シナリオ

ハイコントラストモード作成をエージェントに割り当てた後、チームはライトモードも追加すると判断しました。サイトのスタイル更新と切り替え機能の実装がすでに進行中なので、これも含めるのが自然です。ハイコントラストモードとライトモードの両方を追加するようエージェントの作業を方向付けます。

## Copilot cloud agentタスクを確認する

Copilot cloud agentに割り当てた全タスクの現在状態を確認します。

1. [Copilot agentsページ](https://github.com/copilot/agents)に移動します。
2. メインペインと左ペインのタスク一覧を確認します。次を含む、割り当て済みタスクが表示されます。
   - コードベースのドキュメント更新。
   - ゲーム変更用APIの生成。
   - Webサイトへのハイコントラストモード追加。
3. 実行中タスクを1つ選び、Copilotが実施したステップを確認します。リポジトリのコードチェックアウト、作業環境の作成、MCPサーバーのセットアップ、タスク完遂の各ステップが含まれる場合があります。

> [!NOTE]
> 表示される正確なステップは、Copilotの作業状態と採用した方法によって異なります。

4. 右側のpull request（PR）ペインにも注目します。追加監視用にPRと変更ファイルを確認できます。

## cloud agentをステアリングする

アクティブなタスクを確認したので、ハイコントラストモードの作業中にライトモード切り替えも含めるよう依頼します。

1. ハイコントラストモード追加を参照するセッションを選択します。タイトルはCopilotの名前と作業状態によって異なります。

   ![mission controlのアクセシビリティセッション](../../../_images/ex6-accessibility-session.png)

2. セットアップ完了と作業開始を示すまで数分間セッションを確認します。
3. **Steer active session while Copilot is working**ダイアログに次のプロンプトを追加します。

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![agentsページのcloud agentタスクとsteeringダイアログ](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd>を押して送信します。
5. Copilotがプロンプトを認識し、作業フローに反映する様子を確認します。

## Copilotに作業を任せる

前回と同様に、Copilotが更新されたタスクに取り組みます。送信時に進行中だったステップを完了した後、新しいリクエストをワークフローに組み込みます。

作業には数分かかるため、ここまで学んだ内容を振り返る良いタイミングです。

## 概要と次のステップ

このレッスンでは、GitHub Copilot cloud agentタスクを監視・操作するcentral hubであるCopilot agentsページを確認しました。mission controlでアクティブ・完了タスクを追跡し、作業をレビューし、実行中タスクのスコープ変更や追加ガイダンスを指示できます。

具体的には、mission controlとagentsページを使ってcloud agentタスクを監視し、実行中セッションに追加機能を依頼しました。

Copilotがアクセシビリティ機能の作業を完了したら、[Copilotが作成したpull requestを反復改善][next-lesson]します。

## リソース

- [Copilot agentsページ][agents-page]
- [カスタムエージェントについて][custom-agents]

---

| [← 前のレッスン: カスタムエージェント][previous-lesson] | [次のレッスン: Copilotの作業を反復改善 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
