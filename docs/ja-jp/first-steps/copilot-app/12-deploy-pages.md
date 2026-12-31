---
title: "レッスン 12 - GitHub Pages でサイトをデプロイする"
description: "GitHub Pages を使ってサイトをデプロイする準備と確認を行います。"
authors:
  - jamesmontemagno
lastUpdated: 2026-10-12
---

Space Quiz を公開するため、GitHub Pages にデプロイします。Copilot はワークフローの準備とデプロイの案内を行えますが、変更内容のレビューとサイトの公開確認は担当者が行う必要があります。

このレッスンでは、次の作業を行います。

- Copilot に GitHub Pages デプロイの設定を依頼する。
- マージ前にワークフローとプルリクエストをレビューする。
- デプロイの進行状況を確認し、公開されたサイトを検証する。

## シナリオ

Space Quiz はすでに GitHub リポジトリにありますが、簡単に試せる公開方法が必要です。単一ファイルのサイトを GitHub Pages に公開すると、サーバーやランタイムの依存関係を追加せずに、公開 URL で利用できるようになります。

## Copilot にデプロイの準備を依頼する

> [!WARNING]
> プルリクエストの作成はコードのコミットとプッシュを伴う場合があります。このプロンプトを送る前に、承認設定とデプロイ先のリポジトリを確認してください。**Approve all** を選択している場合は、別の確認プロンプトが表示されない場合があります。

`space-quiz` プロジェクトの Copilot app セッションで、次のプロンプトを送ります。

```plaintext
Prepare a GitHub Pages deployment for this repository. Create a GitHub Actions workflow that builds the website if needed and deploys it to GitHub Pages after changes reach the default branch. Add a README describing the app and how to run it locally if one does not already exist. Create a pull request with these changes and report its link and any required Pages settings or permissions. Do not merge, enable auto-merge, change Pages settings, or deploy. Stop and wait for my review.
```

## ワークフローとプルリクエストをレビューする

1. README はリポジトリにまだ存在しない場合にだけ追加されていることを確認します。
2. ビルドとデプロイの手順、トリガー、権限など、プルリクエストの変更内容をレビューします。
3. ワークフローが、未マージのプルリクエストではなくデフォルトブランチからデプロイすることを確認します。
4. 修正を依頼し、更新された差分をレビューします。マージを承認する前に、必要なプルリクエストのチェックがすべて完了するまで待ちます。

## マージとデプロイを承認する

> [!WARNING]
> 次のプロンプトは、レビュー済みのプルリクエストのマージ、リポジトリの Pages 設定の変更、サイトの公開をエージェントに承認するものです。レビューとリポジトリ、プルリクエストの確認が完了してから送ってください。承認設定によっては、追加の確認プロンプトなしでこれらの操作が行われる場合があります。

レビューしたプルリクエストの番号で `<PR_NUMBER>` を置き換えて、この別のプロンプトを送ります。

```plaintext
I have reviewed pull request <PR_NUMBER> in this repository and authorize its merge and deployment. Enable GitHub Pages using GitHub Actions, merge that pull request only after required checks pass, and monitor the deployment until it succeeds. Report the final URL of the live website. If you lack permission to enable Pages or merge, tell me exactly what I need to approve or do; do not report success until the site is live.
```

![マージされた space-quiz のプルリクエスト、Build website、Upload artifact、Deploy to Pages のステップを含む成功した GitHub Actions の Deploy website 実行、公開された yourname.github.io/space-quiz/ の Space Quiz を示す 3 段階の図。](../../../_images/first-steps-app-pages-deploy.svg)

## デプロイを確認する

1. GitHub Actions のデプロイ実行が成功するまで進行状況を確認します。
2. 報告された URL を開き、Space Quiz が読み込まれることを確認します。

エージェントが Pages の有効化やプルリクエストのマージに必要な権限を持っていない場合は、提示された具体的な手順に従います。デプロイが完了して公開サイトが読み込まれるまで、このタスクは完了したものとして扱わないでください。

## 概要と次のステップ

Space Quiz を公開サイトとして利用できるようになり、エージェントの報告だけに頼らずデプロイを確認しました。[レッスン 13: レビューと次のステップ][next-lesson]に進みます。

[next-lesson]: ../13-review/
