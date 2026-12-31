---
title: "レッスン 8 - 機能 PR の作成とマージ"
description: "フィルタリング、instruction、skill の更新、QA プロファイル、テストをまとめて確認し、PR を作成して Agent Merge を使用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

フィルタリングの実装、instruction の更新、skill の更新、QA プロファイル、テストは 1 つのブランチに保存されています。これらをまとめて確認し、pull request を作成します。star-rating の pull request は自分でマージしましたが、今回は **Agent Merge** に処理を任せます。

> [!NOTE]
> 通常は、機能、instruction の更新、skill の更新、QA agent を別々の PR に分割します。ワークショップを効率化するため、フィルタリングと品質ワークフローを 1 つの会話とブランチにまとめ、この PR に含めています。

このレッスンでは次のことを学習します。

- Agent Merge の概要と、merge ライフサイクルを自動化する仕組み。
- 機能変更全体と検証証跡の確認。
- フィルタリング用 PR の作成。
- レビュー後に Agent Merge を有効化し、PR がマージされたことの確認。

## シナリオ

フィルタリングワークフロー全体で、Copilot を使って機能の計画、実装、検証を行ってきました。Tailspin Toys は、開発者の管理下で merge の承認を維持しながら、残りの PR 作業を自動化したいと考えています。

## Agent Merge の紹介

**Agent Merge** は pull request を完了させるための残りの作業を自動化します。有効化すると、Copilot は失敗中の CI チェックの修正、レビューコメントへの対応、必要に応じた rebase を行い、リポジトリで許可されている場合は GitHub auto-merge を有効にします。

これまで自分で **Merge pull request** を選択していました。Agent Merge にその作業を任せられます。Agent Merge を有効にする前に、変更をレビューして準備完了であることを確認してください。

## Agent Merge を使って PR を管理する

すべてのコードを作成したので、まとめてレビューし、PR を作成し、残りの処理を Agent Merge に任せましょう。

1. Codespace に戻ります。
2. `/agent` を入力して agent ダイアログを開きます。
3. オプション一覧から **Default** を選択し、<kbd>Enter</kbd>を押します。
4. `/pr create` コマンドで新しい PR を作成します。
5. `/pr agentmerge` を使って agent merge を有効化します。
6. Copilot が PR の CI プロセスを監視します。すべて成功すると merge を実行します。
7. Copilot から「PR #14 was squash-merged successfully」に近いメッセージが表示されたことを確認します。

> [!IMPORTANT]
> Agent Merge は、必須承認、ブランチ保護、merge queue、リポジトリ設定、権限不足を回避しません。ブロックされた場合は、報告された理由を確認し、リポジトリで許可されている場合はレビュー済みの merge を手動で完了してください。

## 概要と次のステップ

コード生成、テスト、検証、pull request プロセスなど、開発プロセスの多くを自動化しました。

- Agent Merge の概要と merge ライフサイクルの自動化方法を学習しました。
- 機能変更全体と検証証跡を確認しました。
- フィルタリング用 PR を作成しました。
- レビュー後に Agent Merge を有効化し、PR がマージされたことを確認しました。

次に、コンテキスト、モデル、共有、オプションのクラウド委任に役立つ[Copilot CLI のスラッシュコマンド][next-lesson]を確認します。

## リソース

- [Copilot CLI で pull request を管理する][manage-prs]
- [Copilot CLI コマンドリファレンス][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
