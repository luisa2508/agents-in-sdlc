---
title: "演習5: GitHub Copilotの作業を反復改善する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

## 作業をレビューする

このラボでは、ユーザー体験の改善と機能追加にGitHub Copilotを使用しました。コードドキュメントの追加、デザインチーム向けの関連ゲーム機能、ハイコントラストモードとライトモードのアクセシビリティ機能を依頼しました。生成されたコード変更を確認し、必要に応じてCopilotにフィードバックを送って改善します。

### シナリオ

生成AIを導入しても、ソフトウェア設計とDevOpsの基礎は変わりません。生成されたコードは常にレビューし、通常のDevOpsプロセスで進める必要があります。チームによるレビューを有効にする前に、ドキュメント、関連ゲーム機能、アクセシビリティ機能に関するGitHub Copilotの提案を確認します。

## セキュリティとGitHub Copilot cloud agent

Copilot cloud agentは監督なしで非同期にタスクを実行するため、安全性を確保する制約があります。

- Copilotはリポジトリへの読み取り権限と、作業用ブランチへの**書き込み権限のみ**を持ちます。
- cloud agentはGitHub Actions内で、作業用の一時的な環境を作成します。
- GitHub Actionsワークフローは実行前に人間の承認が必要です。
- MCPサーバーを含む外部リソースへの[アクセスは既定で制限されます][agent-firewall]。

## 生成されたドキュメントを確認する

GitHub Copilot cloud agentが生成した最初のpull request（PR）、コードドキュメントの追加から確認します。GitHub.comの標準的なPRインターフェイスを使用します。

> [!NOTE]
> PRを確認するとき、GitHub Copilotがファイアウォールによってブロックされたという警告が表示される場合があります。これは想定された動作です。既定では、外部MCPサーバーなどの外部リソースへのアクセスが制限されます。必要に応じて[Copilot cloud agentのファイアウォールをカスタマイズまたは無効化][agent-firewall]できます。

1. github.comのリポジトリに戻ります。
2. **Pull Requests**を選択して、pull request一覧を開きます。
3. **Add missing documentation**などのタイトルが付いたpull requestを開きます。

> [!NOTE]
> Copilotがまだ作業中の場合、pull requestには**[WIP]**フラグが表示されます。その場合はCopilotが作業を完了するまで待ちます。数分かかることがあります。

4. 作業が完了したら、**Files changed**タブを選択して変更を確認します。

   ![Files changedタブ](../../../_images/shared-pr-files-changed.png)

5. 新しく作成されたTSDoc doc commentやその他のドキュメントを含む更新コードを確認します。正確な変更内容はタスクによって異なります。

   変更内容を確認する際は、TSDoc doc comment、TypeScript規約、コメントヘッダーを探します。これらは演習2の冒頭で確認したカスタムinstructionファイルから得られます。

6. 更新内容を確認して問題がなければ、**Conversation**タブに戻ってスクロールします。
7. 一部のワークフローが承認待ちになっているインジケーターが表示されます。
8. ワークフローが承認待ちの場合は、**Approve and run workflows**を選択します。

   ![ワークフローの承認と実行](../../../_images/shared-approve-workflows.png)

9. pull requestのchecksセクションにワークフローがキューされます。問題がなければ、単一のAstroアプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。

## GitHub Copilotに変更を依頼する

pull requestでCopilotと協力する場合は、一方的なやり取りに限定されません。チームメンバーと同様に、pull request内のコメントやコードのインラインコメントでCopilotをタグ付けできます。Copilotはコメントを確認し、対応する新しいセッションを開始します。結果は確定的ではないため、依頼する正確な文面は指定できません。Copilotに更新してほしい例は次のとおりです。

- 各コードファイルの先頭に目的を簡潔に説明するコメントヘッダーを追加する。
- TypeScriptファイルとAstroファイルにTSDoc doc commentを追加する。
- Astroアプリの構造を説明するREADMEを作成する。

1. `@copilot`をタグ付けし、生成されたドキュメントの変更を依頼するコメントを追加します。上記の例またはコードベースで確認したいドキュメント改善を指定できます。
2. **View Session**を選択し、Copilotが作業を進める様子を確認します。Copilotが更新用の新しいセッションを開始します。
3. **Back to pull request**を選択してpull requestに戻ります。

   ![pull requestに戻る](../../../_images/ex7-back-to-pr.png)

4. Copilotが変更を完了すると、pull requestに新しいコミットが表示されます。
5. **Files changed**タブを選択して変更を確認します。

満足するまで反復して構いません。問題がなければ、PRをdraftからreadyに変更し、mainブランチへマージします。

![PRをreadyに変更](../../../_images/ex7-ready-for-review.png)

## 関連ゲーム機能を確認する

ゲーム詳細ページに関連ゲームを表示するissueに対応してCopilotが生成したPRを確認します。

1. GitHub.comのリポジトリに戻ります。
2. **Pull Requests**タブを選択します。
3. **Show related games on the game details page**などのタイトルが付いたPRを選択します。
4. **Files changed**タブを選択し、生成されたコードを確認します。
5. 更新内容を確認して問題がなければ、**Conversation**タブに戻りスクロールします。
6. 一部のワークフローが承認待ちになっているインジケーターが表示されます。
7. ワークフローが承認待ちの場合は、**Approve and run workflows**を選択します。

   ![ワークフローの承認と実行](../../../_images/shared-approve-workflows.png)

8. pull requestのchecksセクションにワークフローがキューされます。問題がなければ、単一のAstroアプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。
9. **任意:** Codespaceでこのブランチに切り替え、関連ゲーム機能を手動テストできます。Codespaceでターミナルを開き、次のコマンドを実行します（`<branch-name>`はCopilotが作成したブランチ名、たとえば**copilot/fix-8**に置き換えてください）。

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilotが関連ゲーム機能を構築しました。以前と同様に、Copilot cloud agentと反復作業を行って更新を依頼できます。たとえば、表示する関連ゲーム数の調整や、コメントヘッダーとTSDoc doc commentの追加を依頼できます（このissueはカスタムinstructionを更新する前に割り当てたことに注意してください）。以前と同様に、**Conversation**タブにコメントを追加して依頼すると、Copilotが新しいセッションを開始します。

## アクセシビリティ機能を確認する

最後に、カスタムアクセシビリティエージェントを使用して実装したアクセシビリティ機能を確認します。このPRには、演習3で割り当てたハイコントラストモードと、演習4のmission controlで依頼したライトモードの両方が含まれるはずです。

1. GitHub.comのリポジトリに戻ります。
2. **Pull Requests**タブを選択します。
3. **Add high contrast mode to website**などのタイトルが付いたPRを選択します。

> [!NOTE]
> Copilotがまだ作業中の場合、pull requestには**[WIP]**フラグが表示されます。その場合は完了まで待ちます。数分かかることがあります。

4. **Files changed**タブを選択し、生成されたコードを確認します。
5. 実装を確認し、特に次の点に注意します。
   - モード切り替え用のトグルUIコンポーネント
   - ユーザー設定を保持するローカルストレージ
   - ハイコントラストモードとライトモードのCSSやスタイル
   - ARIAラベル、キーボードナビゲーションなどのアクセシビリティ属性
   - モード切り替えを管理するJavaScript/TypeScriptコード

6. 更新内容を確認して問題がなければ、**Conversation**タブに戻りスクロールします。
7. 一部のワークフローが承認待ちになっているインジケーターが表示されます。
8. ワークフローが承認待ちの場合は、**Approve and run workflows**を選択します。

   ![ワークフローの承認と実行](../../../_images/shared-approve-workflows.png)

9. pull requestのchecksセクションにワークフローがキューされます。問題がなければ、単一のAstroアプリのプロジェクトチェックが成功します。完了まで数分かかる場合があります。
10. **任意:** Codespaceでこのブランチに切り替え、アクセシビリティ機能を手動テストできます。Codespaceでターミナルを開き、次のコマンドを実行します（`<branch-name>`はCopilotが作成したブランチ名に置き換えてください）。

    ```bash
    git fetch origin
    git checkout <branch-name>
    ```

    アプリケーションを起動し、ブラウザーでハイコントラストモードとライトモードの切り替えが期待通り動作し、ページ再読み込み後も設定が保持されることを確認します。

カスタムアクセシビリティエージェントにより、Copilotはアクセシビリティのベストプラクティスに沿った機能を実装しました。アクセシビリティ上の懸念や改善点が見つかった場合は、前のPRと同様にコメントで**@copilot**をタグ付けして更新を依頼できます。

## 任意の演習 - エージェントへの委任を継続する

cloud agentは、実際のバックログ項目を委任してほかの作業に集中できるときに最も効果的です。リポジトリにissueを追加し、Copilotに割り当てる習慣を作りましょう。

- ゲーム詳細ページに支援者関心登録フォームを作成する。
- ゲーム一覧ページにページネーションを実装する。
- データアクセスhelperに入力検証とエラー処理を追加する。

## 概要

Cloud agentハーネスを完了しました。これらのレッスンでは次のことを行いました。

- このリポジトリに含まれるカスタムinstructionファイルを確認し、後のcloud agentの出力への影響を確認しました。
- issueをCopilot cloud agentに割り当て、環境セットアップ、計画、非同期実行を確認しました。
- アクセシビリティ用カスタムエージェントを作成し、ハイコントラストモードとライトモードの切り替えを追加しました。
- Copilot agentsページをmission controlとして使用し、アクセシビリティセッションを監視・方向付けしました。
- cloud agentのpull requestをレビュー・反復し、`@copilot`で変更を依頼し、ワークフローを承認しました。

## 確認と次のステップ

Cloud agentハーネスを完了しました。さらに学習する場合は、ほかのハーネスが補完します。

- **[VS Codeハーネス](../../vscode/)**: IDEからCopilot ChatのエージェントモードとMCP統合を確認します。
- **[CLIハーネス](../../cli/)**: ターミナルからPlanモード、Autopilotモード、agent skill、QAカスタムエージェント、Playwright MCP、Agent Mergeを使用して変更をレビューします。

独自のリポジトリでも、次のフォローアップを試せます。

- リファクタリングやテストカバレッジに関するissueをcloud agentに割り当てる。
- 別の領域向けにカスタムエージェントを作成する。
- 別のスタック向けに`copilot-setup-steps.yml`を設定する。

## リソース

- [GitHub Copilot][github-copilot]
- [Copilotエージェントについて][copilot-agents]
- [GitHub issueをCopilotに割り当てる][assign-issue]
- [Copilot cloud agentセットアップワークフローのベストプラクティス][cloud-agent-best-practices]
- [Copilot cloud agentファイアウォールの設定][agent-firewall]

---

| [← 前のレッスン: エージェントの管理][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/customize-copilot/customize-cloud-agent/customize-the-agent-firewall

[previous-lesson]: ../4-managing-agents/
