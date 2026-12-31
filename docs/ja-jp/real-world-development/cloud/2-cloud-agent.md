---
title: "演習2 - GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: カスタム instruction][previous-lesson] |
|:--|

技術的負債に苦しんでいない組織はほとんどありません。未解決のセキュリティ問題、更新が必要なレガシーコード、時間不足でバックログに残っている機能リクエストなどがあります。GitHub Copilotのcloud agentは、コード更新や機能追加を自律的に実行できます。完了すると、人間の開発者がレビューするドラフトPRを作成します。これにより、定型作業を委任して開発を加速し、開発者は大局的な作業に集中できます。

Copilot cloud agentでは、次の内容を確認します。

- コード生成用環境のカスタマイズ。
- セキュアな操作の確認。
- スコープが明確なissueの重要性。
- issueのCopilotへの割り当て。

## シナリオ

Tailspin Toysには解消すべき技術的負債があります。最初のWebサイトを作成したコントラクターはドキュメントを不十分な状態で残しました。最初のステップとして、アプリケーション内のすべてのエクスポート関数にTSDoc doc commentを追加することを検討しています。

デザインチームはゲーム発見体験の改善準備も進めています。各ゲーム詳細ページに、同じカテゴリーのほかのゲームを表示し、利用者がブラウズを続けられるようにしたいと考えています。洗練された実装ではなく、UXの受け入れテストに使える状態が必要です。

これらは優先度の低い定型タスクであり、Copilot cloud agentに割り当てるのに適しています。cloud agentは非同期に作業し、開発者はほかのタスクに集中し、完了後に結果をレビューできます。

## GitHub Copilot cloud agentの紹介

[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)は、人間の開発者と同様にバックグラウンドでタスクを実行します。[GitHub issueへの割り当て](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions)など複数の方法があります。割り当てると、Copilotは進捗を追跡するドラフトPRを作成し、環境をセットアップし、タスクを開始します。セッションは実行中でも完了後でも確認できます。提案された解決策をレビューできる状態になると、PRでユーザーに通知します。

## スコープを明確にするinstructionの重要性

Copilotを使う場合でも考える必要はありません。見かけ上単純な操作でも、詳細を確認すると複雑になる場合があります。[Copilot cloud agent向けタスクのスコープ設定][cloud-agent-best-practices]には注意が必要です。AIペアプログラマーとして扱い、段階的に作業し、学び、試行し、必要に応じて調整します。生成AIを追加してもソフトウェア開発の基礎は変わりません。

## リポジトリのカスタム instruction

前の演習でカスタム instructionとそれによるCopilotの誘導を確認しました。カスタム instructionのハンズオンを完了していれば、実行中の`.github/copilot-instructions.md`を確認しています。そうでない場合は、リポジトリに含まれるinstructionファイルを読み取り専用で確認し、後でその効果を見極めます。

GitHubのWeb UIまたは実行中のcodespaceで次のファイルを開きます。

- `.github/copilot-instructions.md`: 特にTypeScript規約とTSDoc doc commentに関する**Code standards**セクションを確認します。
- `.github/instructions/unit-tests.instructions.md`: これらのinstructionを`**/*.test.ts`ファイルにスコープする`applyTo`frontmatterを確認します。

次のセクションで`Code lacks documentation` issueを割り当てたとき、作成されるPRでTSDocコメント、TypeScript規約、コメントヘッダーがinstructionの影響として現れます。

## Copilot cloud agentの開発環境をセットアップする

コード作成には、環境やセットアップスクリプトが必要です。Copilotにタスクを割り当てる場合も同様です。cloud agentは作業環境に[GitHub Actions][github-actions]を使用します。事前に必要なツールと依存関係を準備するため、`.github/workflows/copilot-setup-steps.yml`で[セットアップワークフロー][setup-workflow]を作成できます。

ラボ用に構成済みなので、Node.js、プロジェクト依存関係、エンドツーエンドテスト用ブラウザーバイナリー、移行・シード済みのSQLiteデータベースを利用できます。

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      - name: Set up database
        run: npm run db:setup
```

このワークフローには、単一ジョブ`copilot-setup-steps`が含まれます。Copilotがpull requestで作業を開始する前にGitHub Actionsで実行されます。`workflow_dispatch`により**Actions**タブから手動実行できます。

## ドキュメントを追加する

ドキュメントは重要ですが、多くのプロジェクトでは古いか不足しています。これは生産性を下げ、保守や新メンバー参加を困難にする技術的負債です。Copilotはドキュメント作成に優れているため、これをCopilot cloud agentに割り当てるのに適しています。

1. 新しいブラウザータブでgithub.comのリポジトリを開きます。
2. **Issues**タブを選択します。
3. **New issue**を選びます。
4. **Blank issue**を選択します。
5. **Title**を`Code lacks documentation`にします。
6. **Description**を次にします。

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

7. issueを作成します。
8. 右側で**Assign to Copilot**を選びます。

   ![issueへのCopilot割り当て](../../../_images/shared-assign-copilot.png)

9. **Assign**を選択します。
10. **Pull Requests**タブを開き、新しく生成されたPRを確認します。タイトルは`[WIP]: Code lacks documentation`のようになります。
11. 数分待つと、CopilotがTodoリストを作成します。

   ![Copilot割り当ての詳細](../../../_images/ex4-assign-copilot-details.png)

12. リストとタスクを確認します。
13. プルリクエストのタイムラインを下にスクロールすると、Copilotがissueへの作業を開始したことがわかります。
14. **セッションを表示**ボタンを選択します。

   ![Copilotセッションビュー](../../../_images/ex4-view-session.png)

> [!NOTE]
> セットアップワークフローの実行、プロジェクト分析、作業方法の決定には数分かかる場合があります。

## 関連ゲームセクションを追加する

Copilot cloud agentを使う利点は、ユーザーが一方のタスクに集中し、エージェントが別タスクを進められることです。デザインチーム向けの関連ゲームセクションも、Copilotに割り当てます。

1. github.comのリポジトリに戻ります。
2. **Issues**タブから**New issue**を選びます。
3. **Title**を`Show related games on the game details page`にします。
4. **Description**を次にします。

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

5. issueを作成し、**Assign to Copilot**で割り当てます。

   ![Copilotへのissue割り当て](../../../_images/shared-assign-copilot.png)

![Copilotがissueで作業中を示す目の絵文字](../../../_images/ex4-issue-eyes-emoji.png)

Copilotは2つ目のリクエストに取り組みます。cloud agentはSWEと同様に動作するため、積極的に監視する必要はありません。完了後にレビューします。

## まとめと次のステップ

このレッスンでは[GitHub Copilot cloud agent][copilot-agents]を確認しました。issueを割り当てると、cloud agentが非同期に作業し、技術的負債、新機能、フレームワーク移行を支援します。

- コード生成用環境のカスタマイズ。
- セキュアな操作の確認。
- スコープが明確なissueの重要性。
- issueのCopilotへの割り当て。

次に、[カスタムエージェントの作成と使用][next-lesson]へ進みます。

## リソース

- [Copilot cloud agentについて][copilot-agents]
- [GitHub issueをCopilotに割り当てる][assign-issue]
- [Copilot cloud agentセットアップワークフローのベストプラクティス][cloud-agent-best-practices]

| [次のレッスン: カスタムエージェント →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
