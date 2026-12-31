---
title: "演習3 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilotの[カスタムエージェント][custom-agents-concept]を使うと、開発ワークフロー内の特定タスクや領域に特化したAIアシスタントを作成できます。リポジトリの`.github/agents`フォルダー内のMarkdownファイルでエージェントを定義し、明確なinstruction、ベストプラクティス、コーディングパターン、ドメイン固有の知識をCopilotに与えられます。チームは専門知識を再利用可能なエージェントとして定義できます。たとえば[WCAG][wcag]準拠を徹底するアクセシビリティエージェント、セキュアコーディングに従うセキュリティエージェント、一貫したテストパターンを維持するテストエージェントです。

カスタムエージェントはプロジェクトの`.github/agents`フォルダー、またはグローバルな`~/.copilot/agents`にあるMarkdownファイルで定義します。各ファイルには少なくとも`name`と`description`を含むYAML frontmatterがあり、その後に動作、専門性、instructionを定義するMarkdownプロンプトが続きます。

### カスタムエージェントとagent skillの比較

カスタムエージェントと[agent skill][agent-skills-concept]には概念的な重複があります。どちらも主にMarkdownファイルで定義され、AIがどのように操作するかを示します。区別として、**カスタムエージェントは作業者**、**skillはツール**です。

カスタムエージェントには独自のコンテキストウィンドウがあり、作業中にskillやほかのエージェントを調整できます。このラボでは、アクセシビリティカスタムエージェントがアクセシビリティガイドラインに照らしてサイトをレビューし更新します。作業中にはpull requestワークフローskillやテスト実行skillを呼び出す場合があります。

> [!NOTE]
> カスタムエージェントを作成する唯一の正解はありません。AIのほかの機能と同様に、テストと反復で環境やシナリオに合う形を見つけてください。

カスタムエージェントでは次の内容を確認します。

- カスタムエージェントの定義方法。
- カスタムエージェントへのタスク割り当て。

## シナリオ

Tailspin Toysは、視覚能力や好みにかかわらず、クラウドファンディングプラットフォームをすべてのユーザーが利用できるようにすることに取り組んでいます。現在のダークテーマはテキストと背景のコントラストが不足して読みにくいというフィードバックがあります。デザインチームはユーザーが切り替えられるハイコントラストモードの実装を依頼しました。アクセシビリティは重要なため、可能な限り早く実装します。

## アクセシビリティカスタムエージェントを確認する

アクセシビリティ用カスタムエージェントがすでに用意されています。

1. Codespaceに戻ります。
2. `.github/agents/accessibility.md`を開きます。
3. `name`と`description`フィールドを持つYAML frontmatterを確認します。

> [!CAUTION]
> カスタムエージェントでは、`name`と`description`を含むfrontmatterが必須です。

4. 次のセクションを確認します。
   - アクセシブルなWebサイト向けコードを生成する際の中核的な責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScriptのコード例。
   - よくある落とし穴と問題。

## issueを作成して割り当てる

mission controlは環境内のすべてのエージェントを操作する中心的な場所です。タスクの割り当て、監視、方向修正、追加ガイダンスの提供ができます。まずハイコントラストモード作成タスクをCopilotに割り当てます。

1. リポジトリに移動します。
2. **Issues**タブを選択します。
3. **New issue**を選び、新しいissueダイアログを開きます。
4. **Blank issue**を選択します。
5. **Title**を`Add high contrast mode to website`にします。
6. **Description**を次にします。

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

7. **Create**を選択します。
8. 右側で**Assign to Copilot**を選びます。
9. カスタムエージェント一覧から**Accessibility agent**を選択します。

   ![カスタムエージェントとアクセシビリティが強調されたcloud agent割り当て画面](../../../_images/ex5-select-custom-agent.png)

10. **Assign**を選択します。Copilotがバックグラウンドで作業を開始します。

## 概要と次のステップ

GitHub Copilotの[カスタムエージェント][custom-agents]を確認しました。カスタムエージェントは特定タスクや領域に特化したAIアシスタントで、チームの専門知識と標準を再利用可能な形で定義できます。

具体的には、カスタムエージェントの定義方法とタスク割り当て方法を確認しました。ハイコントラストモードの実装中に、mission controlから[エージェントセッションの監視と操作][next-lesson]へ進みます。

## リソース

- [カスタムエージェントについて][custom-agents]
- [組織でカスタムエージェントを使用する準備][org-custom-agents]
- [enterpriseでカスタムエージェントを使用する準備][enterprise-custom-agents]

---

| [← 前のレッスン: GitHub Copilot cloud agent][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
