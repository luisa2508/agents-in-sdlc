---
title: "レッスン 9 - GitHub Copilot CLI のスラッシュコマンド"
description: "コンテキスト、モデル、セッション共有の管理や、任意の cloud agent 委任に使うスラッシュコマンドを確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

優れた CLI ツールと同様に、GitHub Copilot CLI には操作用のスラッシュコマンドが多数用意されています。これらのコマンドは高度な機能、内部情報、追加の設定オプションを公開します。すでに `/diff`、`/mcp`、`/skills`、`/agent`、`/pr` を使用しました。ここでは、ほかに便利なコマンドをいくつか確認します。

このレッスンでは、次のことを行います。

- `/context` と `/compact` を使い、Copilot の会話コンテキスト管理を確認する。
- `/model` を使い、利用可能なモデルを確認する。
- `/share` がセッションをエクスポートまたは共有する仕組みを学ぶ。
- 並列作業、worktree、cloud agent への委任に使える任意のコマンドを確認する。

## シナリオ

CLI のコアワークフローは完了しました。ここでは、コンテキスト管理、モデル切り替え、セッション共有、[Copilot cloud agent][about-cloud-agent]への任意の委任など、追加機能を確認します。

## Copilot CLI のコンテキストを確認する

規模が大きい、複雑なタスクでは、モデルの最大コンテキストウィンドウに達する場合があります。Copilot CLI は必要に応じて会話を自動的に圧縮します。スラッシュコマンドで確認または圧縮できます。

1. Codespace に戻り、まだ開いていない場合はリポジトリルートから Copilot CLI を起動します。
2. 次を入力します。

   ```plaintext
   /context
   ```

3. モデル、現在のトークン使用量、コンテキストの内訳（system instruction、tool、メッセージ、空き領域）を確認します。
4. 会話を圧縮します。

   ```plaintext
   /compact
   ```

5. 再度 `/context` を入力して結果を比較します。会話が小規模な場合は、大きな変化がないことがあります。

> [!NOTE]
> Copilot CLI はコンテキストウィンドウがいっぱいになると自動的に圧縮します。タイミングを選びたい場合は `/compact` を使用します。無関係なタスクに切り替えて新しい会話を開始する場合は、`/clear` または `/new` を使用します。

## モデルを選択する

モデルごとに得意分野や特性が異なり、開発者ごとの好みもあります。Copilot CLIでは、利用可能なモデルを一覧表示し、選択できます。

1. 次を入力します。

   ```plaintext
   /model
   ```

2. 利用可能なモデルと使用状況を確認します。
3. 現在のモデルを保持するか、別のモデルを選択するか、<kbd>Esc</kbd> を押して一覧を閉じます。

## セッションを共有する

チームで協力し、学習内容を共有することは、AIツールの活用改善に役立ちます。`/share` コマンドは、セッションを Markdown または HTML ファイルにエクスポートしたり、共有リンクを作成したり、GitHub gist を公開したりできます。

1. `/help` を入力し、インストール済みバージョンの `/share` オプションを確認します。
2. セッションを共有する場合は、ローカルの Markdown エクスポートには `/share file` など、目的に合う宛先を選択します。
3. 誰かに送信または公開する前に、エクスポート内容を確認します。セッションエクスポートには、プロンプト、応答、プロジェクト詳細が含まれる場合があります。

リンクや gist の公開は任意です。チームが共有を意図していないリポジトリや会話の内容は公開しないでください。

## 任意: スケールアウトまたは委任

ワークショップのコア演習は完了です。Copilot CLIには、規模の大きなタスク向けのコマンドもあります。

- `/fleet`: 独立したサブタスクをサブエージェントに分割し、並列実行できます。
- `/worktree`: 別タスク用の隔離された Git worktree を作成できます。
- `/delegate`: タスクを Copilot cloud agent に送信します。cloud agent は非同期で作業し、pull request を作成する場合があります。

これらのコマンドは追加の worktree やリモート作業を発生させる可能性があるため任意です。試す前に、新しくスコープを明確にしたタスクを開始し、通常のワークフローで結果を確認します。非同期エージェント作業を詳しく試す場合は、[cloud agent ワークショップ][cloud-workshop]に進んでください。

## まとめと次のステップ

Copilot CLI のスラッシュコマンドを使うと、設定、セッション共有、内部の動作確認ができます。このレッスンでは、次のことを行いました。

- `/context` と `/compact` を使って Copilot の会話コンテキスト管理を確認した。
- `/model` を使って利用可能なモデルを確認した。
- `/share` によるセッションのエクスポートや共有を学んだ。
- 並列作業、worktree、cloud agentへの委任に使える任意コマンドを確認した。

ほかにも多くのスラッシュコマンドがあり、Copilot CLI で確認できることはまだあります。[学習内容を振り返り][next-lesson]、学習を継続するための次のステップへ進みましょう。

## リソース

- [Copilot CLI コマンドリファレンス][cli-reference]
- [Copilot CLI のコンテキスト管理][context-management]
- [Copilot cloud agentについて][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
