---
title: "レッスン 6 - Playwright MCPで機能を検証する"
description: "Copilot CLIでPlaywright MCPを確認または設定し、ブラウザーでフィルタリング機能を確認します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

コードを書くだけでは不十分です。データ、外部サービスの利用、Copilotが追加の自動化を利用できる環境が必要です。ここでMCPサーバーが役立ちます。MCPサーバーはCopilot CLIの組み込み機能を超えてツールやサービスを提供します。

このレッスンでは、次のことを行います。

- Model Context Protocol（MCP）を理解し、Copilot CLIでの利用方法を確認する。
- 利用できない場合はPlaywright MCPサーバーを追加する。
- エージェントにブラウザーを操作させ、フィルタリング機能を確認させる。

## シナリオ

単体テストとエンドツーエンドテストは重要ですが、UIの更新を検証するには実際にUIを操作する必要があります。CopilotがユーザーとしてWebサイトを操作できるようにし、変更の自動化を進め、更新が期待通り動作するという確信を高めます。

## Model Context Protocol（MCP）とは

[Model Context Protocol（MCP）][mcp-blog-post]は、AIエージェントが外部ツールやサービスと通信する方法を提供します。MCPを使うと、AIエージェントはリアルタイムで外部ツールやサービスと通信できます。最新情報へのアクセスや、ユーザーに代わって操作を実行できます。

これらのツールやリソースにはMCPサーバー経由でアクセスします。MCPサーバーはAIエージェントと外部ツール、サービスの橋渡しです。各MCPサーバーは、AIエージェントが利用できる異なるツールとリソースを表します。

代表的なMCPサーバーには次があります。

- **[GitHub MCPサーバー][github-mcp]**: GitHubリポジトリ、issue、pull requestを管理するAPIへのアクセスを提供します。
- **[Playwright MCPサーバー][playwright-mcp-server]**: Playwrightを使ったブラウザー自動化機能を提供します。

ほかにも多数のMCPサーバーがあります。GitHubはエコシステムの発見性と貢献を高める[MCPレジストリ][mcp-registry]を運営しています。

> [!CAUTION]
> MCPサーバーはプロジェクトのほかの依存関係と同じように扱ってください。利用前にソースコードを確認し、公開元を検証し、セキュリティへの影響を検討してください。

## Playwright MCPサーバーを追加する

Playwright MCPサーバーが利用できない場合は、CopilotがユーザーのようにWebサイトを操作できるよう追加します。

> [!NOTE]
> Copilot CLIですでにPlaywright MCPが設定されている場合は、セットアップ手順をスキップして次のセクションへ進んでください。

1. Codespaceに戻ります。
2. Copilot CLIで次のコマンドを入力し、MCPサーバー追加ダイアログを開きます。

   ```plaintext
   /mcp add
   ```

3. 名前に`playwright`を入力して<kbd>Tab</kbd>を押します。
4. サーバータイプが**STDIO**であることを確認し、<kbd>Enter</kbd>を押してから<kbd>Tab</kbd>を押します。
5. **Command**ダイアログに次を貼り付けます。

   ```plaintext
   npx -y @playwright/mcp@latest --headless --no-sandbox
   ```

6. Macでは<kbd>Control</kbd>+<kbd>S</kbd>、Windows/Linuxでは<kbd>Ctrl</kbd>+<kbd>S</kbd>を押して新しいMCPサーバーを保存します。
7. <kbd>Esc</kbd>を押してMCPダイアログを終了します。

## CopilotにPlaywright経由で機能を確認させる

これまで機能が期待通り動作することを手動で確認しました。ここでは、Copilotで利用できるPlaywright MCPサーバーを使って同じ確認を行います。

1. 次のプロンプトを使い、Playwright MCPで機能を検証するようCopilotに依頼します。

   ```plaintext
   Start the app and use Playwright MCP to check filtering against the issue and our plan. Tell me what works and what doesn't, without making changes. Stop the server you started when you're done.
   ```

> [!NOTE]
> 通常Copilotは自動的にMCPサーバーを選択するため、明示的に指示する必要はありません。ただし、利用するツールが分かっている場合は、方向付けを支援して一貫性のある結果とトークン節約につながります。

2. Copilotがブラウザーで実行する確認手順を観察します。
3. レポートを読み、すべて期待通り動作するか確認します。

Copilotはサーバーを起動し、PlaywrightでWebサイトを操作し、サーバーを停止してレポートを提示します。

## まとめと次のステップ

Copilot CLIから実ブラウザーでPlaywright MCPを使い、機能を確認できました。要点は次のとおりです。

- Model Context Protocol（MCP）とCopilot CLIでの使い方を理解した。
- 利用できない場合はPlaywright MCPサーバーを追加した。
- エージェントにブラウザーを操作させ、フィルタリング機能を確認した。

次に、スキルとブラウザーツールを専門ロールとして統合する[QAカスタムエージェント][next-lesson]を作成します。

## リソース

- [MCPとは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCPサーバー][playwright-mcp-server]
- [Copilot CLIにMCPサーバーを追加する][add-mcp]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-qa-agent/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp
[github-mcp]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[add-mcp]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers
title: "演習 6 - MCP と Playwright"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## custom agent とは

GitHub Copilot の [カスタム エージェント][custom-agents-concept] を使うと、開発ワークフロー内の特定のタスクや領域に合わせた専門的な AI アシスタントを作成できます。リポジトリの `.github/agents` フォルダー内にある markdown ファイルで agent を定義することで、focused instruction、best practice、コーディング パターン、ドメイン固有の知識を Copilot に与え、特定の種類の作業をより効果的に進められるようにできます。チームは自分たちの専門知識を再利用可能な agent として定義できます。たとえば、[WCAG][wcag] への準拠を徹底するアクセシビリティ agent、secure coding practice に従うセキュリティ agent、一定の test pattern を保つ testing agent などです。

custom agent は、プロジェクトの `.github/agents` フォルダー、またはグローバルな `~/.copilot/agents` にある markdown ファイルで定義します。各ファイルには、少なくとも `name` と `description` を含む YAML frontmatter があり、その後に agent の振る舞い、専門性、instruction を定義する markdown プロンプトが続きます。

### custom agent と agent skill の比較

custom agent と [agent skill][agent-skills-concept] には、概念的に重なる部分があります。どちらも主に markdown ファイルで定義され、AI にどのように作業すべきかを伝えます。最も分かりやすい区別は、**custom agent** は作業者で、**skill** はツールだということです。

custom agent には独自の context window があり、作業を進める中で skill（さらにはほかの agent）をオーケストレーションすることを前提に設計されています。このラボでは、アクセシビリティ custom agent がガイドラインに照らしてサイトをレビューし、更新します。その過程で、pull request ワークフロー用の skill や、test の実行と管理を行う skill などを呼び出すことがあります。

> [!NOTE]
> custom agent の書き方に、唯一の「正しい」方法はありません。AI 全般に言えることですが、自分の環境やシナリオに合う形を見つけるために、テストと反復を行ってください。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills
[wcag]: https://www.w3.org/WAI/standards-guidelines/wcag/
## シナリオ

多くの Web アプリケーションは、すべてのユーザーにとって十分にアクセシブルとは言えず、現在作業している Web サイトも例外ではありません。アクセシビリティ上の不足を特定して解消するために、custom agent を使用します。

Tailspin Toys は、自社のクラウドファンディング プラットフォームを、視覚能力や好みにかかわらずすべてのユーザーが利用しやすいものにしたいと考えています。最近のユーザー フィードバックでは、現在の dark theme はテキストと背景色のコントラストが不十分で読みにくいという指摘がありました。このアクセシビリティ上の懸念に対応するため、デザイン チームは、ユーザーがオン / オフを切り替えられる high-contrast mode の実装を求めています。

アクセシビリティは重要であるため、できるだけ早く実装したいと考えています。そこで、機能生成のために custom agent を活用します。
この演習では、次のことを行います。

- custom agent を確認する。
- custom agent を有効にし、Copilot CLI を使ってタスクを割り当てる。

## アクセシビリティ custom agent を確認する

アクセシビリティ用の custom agent は、すでに用意されています。Copilot をどのように導くのか理解するために、その内容を確認しましょう。

1. `.github/agents/accessibility.md` を開きます。
2. `name` フィールドと `description` フィールドを持つ YAML frontmatter を確認します。

> [!CAUTION]
> `name` と `description` を含む frontmatter は、custom agent に必須です。

3. 続いて、次の内容が示されている各セクションを読みます。
   - アクセシブルな Web サイトのコードを生成するときの中核的な責務。
   - アクセシビリティのベスト プラクティス。
   - HTML、CSS、JavaScript のコード例。
   - よくある落とし穴やミスの一覧。
## Copilot CLI で custom agent を使う

Copilot CLI では、`/agent` コマンドを使って custom agent を開始できます。では、Web サイトに対してアクセシビリティの確認を実行しましょう。

> [!TIP]
> **Copilot CLI セッションを開始する**
>
> 以下の演習を始める前に、codespace に戻ってターミナルを開きます（まだ開いていない場合は <kbd>Ctrl</kbd>+<kbd>\`</kbd>）。次に、`--yolo` と `--enable-all-github-mcp-tools` を付けて Copilot CLI を起動します。
>
> ```bash
> copilot --yolo --enable-all-github-mcp-tools
> ```
>
> 新しく開始する代わりに、このプロジェクトの直近のセッションを引き継ぐには `copilot --yolo --enable-all-github-mcp-tools --continue` を実行します。前の演習から Copilot CLI がすでに実行中であれば、`/clear` を送ってクリーンな会話を開始してください。
>
> `--enable-all-github-mcp-tools` を付けると、現在のセッションで GitHub MCP の読み取り / 書き込みツールが有効になります。これにより、ワークショップの流れの中で Copilot がバックログを読み取り、pull request を開けるようになります。

> [!CAUTION]
> `--yolo` は完全な自動権限（`--allow-all-tools`、`--allow-all-paths`、`--allow-all-urls`）を有効にします。Codespace や VM のような分離された環境でのみ使用し、日常的な開発の既定値として alias しないでください。詳しくは [Allowing and denying tool use][allow-all-warning] を参照してください。

[allow-all-warning]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/allowing-tools
1. Copilot CLI のプロンプト ウィンドウで `/agent` と入力し、<kbd>Enter</kbd> を押して agent の一覧を表示します。
2. 利用可能な agent の一覧から **Accessibility agent** を選択します。
3. 次のプロンプトを使い、アクセシビリティ agent に対してアクセシビリティ関連のバックログ項目をレビューし、修正を生成するよう依頼します。

    ```
    Perform an accessibility review of the site. Pull the related issue down from the repository for details. Implement a high-contrast mode toggle that persists the user's preference across page reloads. Ensure there are e2e tests for any updates made to the project. Then create a PR with the updates.
    ```

4. Copilot がタスクの実行を開始します。まず issue を取得し、その後レビュー、更新の生成、最後に PR の作成へと進みます。PR を作成するときに、このプロジェクトの PR 用 skill を利用していることにも気づくはずです。

> [!NOTE]
> この処理には数分かかることがあります。ここまでに学んだ内容を振り返ったり、飲み物を楽しんだり、Copilot CLI で利用できる追加コマンドを扱う次のモジュールを先に読んだりするのによい時間です。

## まとめと次のステップ

このレッスンでは、GitHub Copilot の [カスタム エージェント][custom-agents] を確認しました。custom agent は、特定のタスクや領域に合わせた専門的な AI アシスタントです。custom agent を使うと、チームの専門知識や標準を再利用可能な agent に落とし込み、Copilot が特定の種類の作業をより効果的に行えるよう導けます。

このレッスンで確認した内容は次のとおりです。

- custom agent がどのように定義されるか。
- Copilot CLI で custom agent を使う方法。

次は、[いくつかの slash command][next-lesson] を確認し、Copilot CLI の追加テクニックを学びましょう。

## リソース

- [カスタム エージェント][custom-agents]
- [リポジトリ用カスタム エージェントの作成][creating-custom-agents]
- [awesome-copilot のカスタム エージェント][awesome-copilot-agents]
- [organization で custom agent を使う準備][org-custom-agents]
- [enterprise で custom agent を使う準備][enterprise-custom-agents]

[previous-lesson]: ../5-agent-skills/
[next-lesson]: ../7-slash-commands/
[custom-agents]: https://docs.github.com/copilot/how-tos/use-copilot-agents/use-copilot-cli#use-custom-agents
[creating-custom-agents]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
