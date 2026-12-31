---
title: "レッスン 10 - まとめと次のステップ"
description: "Copilot CLI のワークフロー、2 件の pull request、再利用可能なカスタマイズ、その他のリソースを振り返ります。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

GitHub Copilot CLI を使い、Tailspin Toys の継続的なワークフロー全体を実行しました。

- Codespace の準備、Copilot CLI のインストール、プロジェクトの調査、フィルタリング Issue の発見。
- star rating の追加、転送されたブラウザーでの結果レビュー、最初の pull request の手動マージ。
- フィルタリング Issue から開始し、Plan mode でアプローチを定義し、Autopilot mode で構築し、Interactive mode でレビュー。
- project instruction で agent をガイドし、既存の `quality-checks` skill をカスタマイズして unit test、lint、type check を実行。
- Playwright Model Context Protocol (MCP) サーバーを追加し、実ブラウザーでフィルタリングを確認。
- 要件、カバレッジ、skill の結果、ブラウザーの証跡を評価する QA custom agent を作成して選択。
- フィルタリング変更全体をレビューし、フィルタリング PR の Agent Merge を承認。
- コンテキスト、モデル、共有、オプションのクラウド委任に使うスラッシュコマンドを確認。

## 作成した成果

ワークショップには、更新済みの `main` から作成したそれぞれ別のブランチにある 2 件の PR マイルストーンがあります。

1. **Star ratings:** ゲームカードに既存の `starRating` と明示的な未評価状態を表示。
2. **フィルタリングと品質ワークフロー:** フィルタリングを実装し、instruction を更新して機能に適用し、`quality-checks` レポートをカスタマイズし、QA プロファイルを作成し、関連テストを追加。

フィルタリングの計画から PR 作成まで、同じ会話とブランチを使用しました。ワークショップを効率化するため、この作業を 1 つの PR にまとめました。

## 検証方法の違い

自動テスト、自分でブラウザーを確認、MCP を通じた Copilot のブラウザー調査など、コードを複数の方法で確認しました。`quality-checks` skill は unit test、lint、type check を実行し、新しい形式で報告しました。QA はその結果を要件レビューとテストカバレッジと照合してから PR を作成しました。

追加したテストは本当に不足していた部分を補う必要があります。新しいテストが不要な QA 実行でも正しい場合があります。merge を承認する前にコードと証跡を確認し、変更後は影響を受ける証跡を更新してください。

## ベストプラクティス

Copilot に渡すコンテキストとツールが作業内容を左右します。このワークショップでは、instruction の更新、skill のカスタマイズ、QA プロファイルの作成、MCP サーバーの設定を行いました。これらのカスタマイズを会話間で再利用し、チームのニーズに合わせて調整してください。instruction は標準を設定し、skill は繰り返し可能なタスクを記述し、custom agent は専門的な役割を定義し、MCP サーバーは外部ツールを接続します。agent の要約だけでなく、実際の変更とツールの結果を確認してください。

タスクに合わせて **mode と model** を選択します。構築前のアプローチ検討には **Plan**、集中した変更の確認には **Interactive**、十分にスコープが定まったタスクには **Autopilot** を使います。定型的な編集には高速なモデルを、複雑な作業には高性能なモデルを選びます。

コンテキストはインフラストラクチャと同じくらい重要です。何を、なぜ、どのように作るかを明確にすることが出力を大きく変えます。

## さらに学ぶ

主要なワークフローは完了しました。確認する価値のある CLI 機能をいくつか紹介します。

- `/review`: code review agent に変更の分析を依頼。
- `/rubber-duck`: 問題を一緒に検討し、別の視点を得る。
- `/fleet`: 独立したサブタスクを並行オーケストレーション。
- `/worktree`: 別タスクを分離。
- `/delegate`: タスクを Copilot cloud agent に委任。

## 次のステップ

ツールを上達させる最善の方法は使い続けることです。本番コード、趣味のコード、長い間着手できていない小さなアプリに活用してください。学びをチームと共有し、チームの学びから学びましょう。いつも通り、ドキュメントも確認してください。

Tailspin Toys をターミナルから拡張する場合は、オプションの [Foundry Backer Conciergeシリーズ][foundry]に進んでください。ほかの環境との比較には、[VS Code ワークショップ][vscode]、[GitHub Copilot app ワークショップ][app]、[Copilot cloud agent ワークショップ][cloud]があります。

## リソース

- [GitHub Copilot CLIについて][about-cli]
- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLIをカスタマイズする][customize-cli]
- [pull requestをCopilot CLIで管理する][manage-prs]

[previous-lesson]: ../9-cli-power-tools/
[foundry]: ../8-foundry-agent/
[vscode]: ../../vscode/
[app]: ../../app/
[cloud]: ../../cloud/
[about-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[customize-cli]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
