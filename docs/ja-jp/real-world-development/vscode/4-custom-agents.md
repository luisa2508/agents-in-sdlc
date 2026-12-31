---
title: "演習 4 - カスタムエージェント"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## カスタムエージェントとは

GitHub Copilotの[カスタムエージェント][custom-agents-concept]を使用すると、開発ワークフロー内の特定のタスクや領域に合わせた専門AIアシスタントを作成できます。リポジトリの`.github/agents`フォルダーにMarkdownファイルでエージェントを定義し、特定の作業を効果的に実行するための集中したinstruction、ベストプラクティス、コーディングパターン、ドメイン知識をCopilotに提供できます。チームは専門知識を再利用可能なエージェントにまとめられます。たとえば、[WCAG][wcag]への準拠を強制するアクセシビリティエージェント、安全なコーディングを行うセキュリティエージェント、一貫したテストパターンを維持するテストエージェントなどがあります。

カスタムエージェントは、プロジェクトの`.github/agents`フォルダー、またはグローバルな`~/.copilot/agents`にMarkdownファイルとして定義します。各ファイルは、少なくとも`name`と`description`を含むYAMLフロントマターと、エージェントの動作、専門知識、instructionを定義するMarkdownプロンプトで構成されます。

### カスタムエージェントとagent skillの比較

カスタムエージェントと[agent skill][agent-skills-concept]には一部重なる部分があります。どちらも主にMarkdownファイルで定義し、AIが操作を実行する方法を示します。明確に分けるなら、**カスタムエージェント**は作業者、**skill**はツールです。

カスタムエージェントには独自のコンテキストウィンドウがあり、作業の一環としてskillやほかのエージェントを連携させることができます。このラボでは、アクセシビリティ用カスタムエージェントがアクセシビリティガイドラインに照らしてサイトをレビューし更新します。

> [!NOTE]
> カスタムエージェントの作成方法に唯一の正解はありません。AIと同様に、テストと反復を通して環境やシナリオに合う方法を見つけてください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/

## シナリオ

Tailspin Toysは、視覚的な能力や設定にかかわらず、すべてのユーザーがクラウドファンディングプラットフォームにアクセスできるよう取り組んでいます。最近のフィードバックでは、テキストと背景のコントラスト不足から現在のダークテーマを読みにくいと感じるユーザーがいることが示されました。このアクセシビリティ上の懸念に対処するため、デザインチームはオン・オフを切り替えられるハイコントラストモードの実装を依頼しました。

アクセシビリティは重要な要件であるため、できるだけ迅速に実装したいと考えています。カスタムエージェントを使用して機能を生成します。

この演習では、次のことを行います。

- 既存のアクセシビリティ用カスタムエージェントを確認します。
- Copilot Chatでアクセシビリティエージェントを使用し、ハイコントラストモードを実装します。

## アクセシビリティ用カスタムエージェントを確認する

アクセシビリティ用カスタムエージェントはすでに作成されています。内容を確認し、Copilotへどのようなガイダンスを提供するか理解しましょう。

codespaceに戻り、ターミナルを開いて、アクセシビリティ作業用の`main`から新しいブランチに切り替えます（演習3のフィルタリングPRとは別に管理します）。

```bash
git checkout main
git pull
git checkout -b accessibility-vscode
```

1. `.github/agents/accessibility.md`を開きます。
2. `name`フィールドと`description`フィールドを含むYAMLフロントマターに注目します。

> [!CAUTION]
> カスタムエージェントには、`name`と`description`を含むフロントマターが必要です。

3. 続くセクションで、次の内容を確認します。
   - アクセシブルなWebサイトを生成する際の主要な責務。
   - アクセシビリティのベストプラクティス。
   - HTML、CSS、JavaScriptのコード例。
   - よくある落とし穴と間違いの一覧。

## Copilot Chat でカスタムエージェントを使う

VS Codeは、`.github/agents`で定義されたすべてのカスタムエージェントをCopilot Chatビュー下部のエージェントドロップダウンに表示します。カスタムエージェントを選択すると、そのエージェントのinstructionとツールを使用するチャットセッションになります。

> [!TIP]
> **Copilot Chatを開く**
>
> 以下の演習を始める前に、codespaceに戻り、Copilot Chatパネルを開いて**New Chat**を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに指示します。

1. Chatビューのエージェントドロップダウンで、まだ選択していない場合は**Agent**を選択します。

   ![Chatビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. チャットビュー下部のエージェントドロップダウンを選択します（既定では**default**が表示されています）。
3. 利用可能なエージェントの一覧から**Accessibility agent**を選択します。
4. アクセシビリティエージェントに次のプロンプトを送信します。

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chatが作業を開始します。コードベースを調査し、変更案を提示し、プロジェクトファイルを編集します。各編集はファイルパスと差分とともにチャット内に表示されます。
6. 編集が適用されると、**Files changed**インジケーターが更新され、エージェントが変更したファイル一覧を確認できます。

> [!NOTE]
> この処理には数分かかる場合があります。Copilotはリポジトリに実際の変更を加えます。作業中にAstroコンポーネント、CSS、関連テストなどの既存ファイルを編集します。

進行中の作業のレビューと調整は次の演習で行います。

## 概要と次のステップ

このレッスンでは、[カスタムエージェント][custom-agents]を確認し、チームの専門知識と標準を再利用可能なエージェントにまとめる方法を学びました。

確認した概念は次のとおりです。

- カスタムエージェントの定義方法。
- Copilot Chatのエージェントモードでカスタムエージェントを使用する方法。

次に、[エージェントの作業を監視・方向付け][next-lesson]します。変更が発生するたびにレビューし、同じセッションにライトモード切り替えを追加します。

## リソース

- [カスタムエージェントについて][custom-agents]
- [IDEでカスタムエージェントを作成する][creating-custom-agents-ide]
- [VS Codeのカスタムエージェント][custom-agents-vscode]
- [カスタムエージェント設定][custom-agents-config]
- [awesome-copilotのカスタムエージェント][awesome-copilot-agents]

---

| [← 前のレッスン: 機能をPlaywright MCPサーバーでテスト][previous-lesson] | [次のレッスン: エージェントの監視と管理 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
