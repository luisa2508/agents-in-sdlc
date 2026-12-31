---
title: "演習 2 - Copilot エージェントモードで新機能を追加する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

アプリケーションへの最も簡単な更新でも、複数のファイルを変更し、テストを実行する必要があるのが一般的です。開発者の作業では、必要なファイルを探し、変更し、テストを実行し、デバッグし、見落としたファイルを見つけて再度更新する流れになります。

こうした作業にはCopilot Agent Modeを使用できます。

Copilot Agent Modeは、IDE内でより自律的に作業します。既存のプロジェクト構造を調査し、必要な更新を行い、テストなどのタスクを実行し、検出した問題を自動修正するという、開発者と同様の振る舞いをします。Agent Modeを使用してサイトに新機能を追加する方法を確認しましょう。

> [!NOTE]
> 名前は似ていますが、Agent Modeとcloud agentは異なる操作モデル向けに設計されています。Agent ModeはIDE内で作業し、フィードバックサイクルと対話を高速に行います。cloud agentはチームメンバーに近い形で非同期に作業し、issueやpull requestを通して対話します。

この演習で学ぶ内容は次のとおりです。

- Copilot Agent Modeがプロジェクトを調査し、関連ファイルを特定し、連携した変更を適用する方法。
- GitHub Copilot Agent ModeがUIとデータレイヤー全体に新機能を実装する方法。
- マージ前にCopilot Agent Modeが生成した変更とテストをレビューする方法。

## シナリオ

ゲーム数が増えるにつれて、ユーザーがカテゴリと出版社で絞り込めるようにします。前の演習でpublishers helperを追加したため、Copilot Agent Modeを使用してデータレイヤー、UI、テストの残りを完成させます。

## Tailspin Toys Web サイトを実行する

変更を始める前に、Tailspin Toys Webサイトを確認して現在の機能を理解しましょう。

このWebサイトは、開発者向けテーマのボードゲーム向けクラウドファンディングプラットフォームです。ゲームの一覧と詳細を表示します。単一のAstroアプリで、ビルド時にページを静的HTMLとしてレンダリングします。ページはフロントマター内でDrizzle ORMを使用し、ローカルSQLiteデータベースを直接照会します。独立したバックエンドAPIやクライアントサイドUIフレームワークはありません。再利用可能なデータアクセスhelperは`src/lib/`にあり、標準DOM APIを使用したスコープ付きの小さなAstro `<script>`で対話機能を追加します。

### Webサイトを起動する

Webサイトの起動を簡単にするため、単一のAstro開発サーバーを起動する`npm run dev`タスクを用意しています。次の手順でGitHub Codespace内から実行できます。

1. codespaceに戻ります。前の演習から`main`に戻っているはずです。
2. <kbd>Control</kbd>+<kbd>`</kbd>（Mac）または<kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押して、Codespace内に新しいターミナルウィンドウを開きます。
3. フィルタリング作業用の新しいブランチを作成して切り替えます。

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 次のコマンドを実行してWebサイトを起動します。

   ```bash
   npm run dev
   ```

   Astro開発サーバーの準備が完了すると、次のようなURLを示すバナーが表示されます。

   ```bash
   🚀 Tailspin Toys is ready!
      Astro server: http://localhost:4321
      Press Ctrl-C to stop.
   ```

> [!NOTE]
> `http://localhost:4321`を開くダイアログが表示された場合は、**x**を選択して閉じます。

5. <kbd>Command</kbd>（Mac）または<kbd>Ctrl</kbd>（Windows/Linux）を押しながら、ターミナルのAstroサーバーアドレス`http://localhost:4321`を選択してWebサイトを開きます。

> [!NOTE]
> Codespaceを使用している場合、Codespaceターミナルからlocalhost URLのリンクを選択すると、`https://<your-codespace-name>-4321.app.github.dev/`へリダイレクトされます。これはこのcodespaceがホストするWebサーバーへのプライベートトンネルです。

### Webサイトを確認する

Webサイトを起動したら、機能を確認できます。主な機能は次のとおりです。

- **ホームページ**: タイトル、画像、説明付きのボードゲーム一覧を表示します。
- **ゲーム詳細ページ**: ゲームを選択すると、タイトル、説明、出版社、カテゴリなどの詳細ページが表示されます。

## バックログを確認する

> [!TIP]
> **Copilot Chatを開く**
>
> 以下の演習を始める前に、codespaceに戻り、Copilot Chatパネルを開いて**New Chat**を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに指示します。

Webサイトの初期実装は動作していますが、新しい機能を追加して強化します。まずバックログを確認しましょう。プロジェクトテンプレートからセットアップしたときにissueのバックログが作成されています。GitHub Copilotに一覧表示を依頼します。

1. Chatビューのエージェントドロップダウンで**Agent**を選択します。**Agent**エージェントは、ファイル全体で変更を計画・実装し、ターミナルコマンドを実行し、ツールを呼び出します。

   ![Chatビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

2. 利用可能なモデルの一覧から**Claude Sonnet 4.5**を選択します。

> [!CAUTION]
> ワークショップの作成者は特定のモデルを推奨しているわけではありません。このワークショップではClaude Sonnet 4.5を使用したため、その手順を含めています。モデルによって提案が異なる場合がありますが、Copilotは確率的に動作するため正常な動作です。

> [!NOTE]
> Copilotは確率的な性質により別のMCPコマンドを使用する場合がありますが、タスクを完了できるはずです。

3. 次のプロンプトをCopilotに送信し、バックログのissueを確認します。

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. **Continue**を選択して、issue一覧を取得するコマンドを実行します。
5. 生成されたissue一覧を確認します。

Copilotがユーザーに最も役立つものを基準に、項目の優先順位付けまで行っていることを確認できます。

## instruction file を確認する

エージェントにコード生成を開始させる前に、Copilotへコンテキストを提供するinstructionファイルを確認します。[ユーザーインターフェイス（UI）][ui-instructions]ファイルには、Webサイトへの機能追加方法に関するコンテキストが含まれています。

1. codespaceで`.github/instructions/ui.instructions.md`に移動します。
2. 機能追加の全体的なガイドラインを確認します。
   - アーキテクチャの概要。
   - コンポーネント設計、テスト可能性、アクセシビリティの原則。
   - 各ファイルタイプ向けinstructionへのリンク。
     - Astro
     - Tailwind CSS
     - Drizzle

> [!TIP]
> instructionファイルは、ほかのinstructionファイルやプロジェクト内のファイルを参照できます。パスはinstructionファイルの場所からの相対パスです。これにより複雑なinstructionを小さな再利用可能な部分に分割し、例やテンプレートを提供できます。

## フィルタリング機能を実装する

フィルタリングを完成させるには、アプリケーションに少なくとも3種類の更新が必要です。

- データレイヤー（`src/lib/`）の残りのフィルタリングロジックを追加または改善します。
- フィルタリング動作のテストを追加または更新します。
- ゲーム一覧ページにフィルタリングUIを追加します。

また、マージ前にテストを実行し、すべて成功させる必要があります。Copilot Agent Modeでこれらの作業を完了できます。

1. 現在のCopilotとの会話を続けるか、**New Chat**を選択して新しい会話を開始します。
2. **Add Context**、**Instructions**、**ui**を順に選択し、UI instructionファイルを指定します。

   ![UI instructionファイルの選択例を示すスクリーンショット](../../../_images/ex3-select-instructions-file.png)

3. Chatビューのエージェントドロップダウンで**Agent**を選択したままにします。

   ![Chatビューのエージェントピッカーを示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. モデルとして**Claude Sonnet 4.5**を選択したままにします。
5. バックログの関連issueに基づいて機能を実装するよう、次のプロンプトをCopilotに送信します。

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilotがプロジェクトを調査し、目的の機能に関連するファイルを特定します。データレイヤーのhelper、UI、テストが見つかり、ファイルの変更とテストの実行を開始します。

   ![Copilotがプロジェクトファイルを調査する様子を示すスクリーンショット](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilotはプロジェクトの調査、ファイルの変更、テストの実行など複数のタスクを実行します。タスクの複雑さやコードベースによっては数分かかる場合があります。作業中、コードエディターに**Keep**と**Undo**ボタンが表示されることがあります。完了時にはすべての変更について**Keep**または**Undo**を選択できます。作業中に選択する必要はありません。

7. Copilotから求められたら、**Continue**を選択してテストを実行します。

   ![テスト実行を確認するCopilot Chatペインのダイアログを示すスクリーンショット](../../../_images/ex3-agent-mode-run-tests.png)

8. Copilotがコード生成とテストを行き来するため、一時停止したりテストが失敗したりする場合があります。問題がないことを確認するまで繰り返す通常の動作です。

   ![Copilot Agent ModeのChatセッション完了例を示すスクリーンショット](../../../_images/ex3-agent-mode-proposed-changes.png)

9. 生成されたコードに潜在的な問題がないか確認します。

> [!CAUTION]
> CopilotなどのAIツールが生成したコードは、常にレビューすることが重要です。

10. 実行中のWebサイトのブラウザーに戻り、新しい機能を確認します。
11. 動作とコードの確認が完了したら、Copilot Chatウィンドウで**Keep**を選択します。

## 概要と次のステップ

この演習では、GitHub Copilot Agent Modeを使用してTailspin Toys Webサイトに新機能を追加しました。次のことを確認しました。

- GitHub Copilot Agent ModeがUIとデータレイヤー全体に新機能を実装できること。
- Copilot Agent Modeがプロジェクトを調査し、関連ファイルを特定し、連携した変更を適用できること。
- マージ前にCopilot Agent Modeが生成した変更とテストをレビューすること。

次に[Playwright MCPサーバーで機能をテスト][next-lesson]し、pull requestを作成しましょう。

### ボーナス演習 - ページネーションの実装

ゲーム数が増えると、ページネーション機能が必要になります。この演習で学んだスキルを使用して、Copilotにページネーションを実装するよう依頼します。考慮事項は次のとおりです。

- 既存のinstructionファイルを含む、既存のベストプラクティスに従います。
- ページサイズをユーザーが選択できるようにするか固定するか、実装方法を決定します。
- プロンプトを作成する際は、目的の実装に必要なガイダンスをCopilotに提供します。
- 必要に応じて変更を依頼し、コンテキストを提供しながらCopilotと反復作業を行います。これが通常の流れです。

## リソース

- [CopilotのAsk、Edit、Agentモード: 違いと使用タイミング][choose-mode]
- [VS CodeのAgent Mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
