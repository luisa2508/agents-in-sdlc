---
title: "演習 3 - Playwright MCP サーバーで機能をテストする"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Agent Modeでフィルタリング機能を作成しました。pull requestを開く前に、ブラウザーで実際に動作することを確認します。自分でアプリを操作する代わりに、**Playwright MCPサーバー**を接続し、Copilotに実際のブラウザーを操作させて機能をテストしてから、ブランチをpublishしてPRを作成します。

この演習では、次のことを行います。

- Model Context Protocol（MCP）と、MCPサーバーがCopilotのツールを拡張する仕組みを学びます。
- Playwright MCPサーバーをワークスペースに追加します。
- ブラウザーでフィルタリング機能を手動テストするようCopilotに依頼します。
- ブランチをpublishし、フィルタリング作業のpull requestを作成します。

## Model Context Protocol (MCP) とは

Agent Modeはエディターの外部にアクセスできることで、はるかに強力になります。Model Context Protocol（MCP）は、Copilotがそれを実現する仕組みです。エージェントが外部ツールやサービスと対話する標準的な方法です。

![Agent Modeの内部構成と、MCPサーバーやVS Code拡張機能から提供されるツールとの対話を示す図](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/)は、AIエージェントが外部ツールやサービスと通信する方法を提供します。MCPを使用すると、AIエージェントはリアルタイムで外部ツールやサービスと通信できます。リソースを使用して最新情報にアクセスし、ツールを使用してユーザーに代わって操作を実行できます。

これらのツールとリソースにはMCPサーバー経由でアクセスします。MCPサーバーは、AIエージェントと外部ツールやサービスの橋渡しをします。既存APIやNPMパッケージなどのローカルツールを含む外部ツールとの通信を管理します。MCPサーバーごとに、エージェントがアクセスできるツールとリソースのセットが異なります。

代表的なMCPサーバーには次のものがあります。

- **[GitHub MCPサーバー](https://github.com/github/github-mcp-server)**: GitHubリポジトリ管理APIへのアクセスを提供します。リポジトリの作成、更新、issueやpull requestの管理などをエージェントが実行できます。
- **[Playwright MCPサーバー](https://github.com/microsoft/playwright-mcp)**: Playwrightを使用したブラウザー自動化機能を提供します。ページ移動、フォーム入力、ボタン選択などをエージェントが実行できます。

ほかにもさまざまなツールやリソースへのアクセスを提供するMCPサーバーがあります。GitHubはエコシステムの発見と貢献を促進する[MCPレジストリ](https://github.com/mcp)を提供しています。

> [!CAUTION]
> セキュリティの観点から、MCPサーバーはプロジェクトの他の依存関係と同様に扱ってください。使用前にソースコードを確認し、公開元を検証し、セキュリティへの影響を検討してください。信頼できるMCPサーバーのみを使用し、機密リソースや操作へのアクセス許可には注意してください。

## MCP 設定を確認する

`.vscode/mcp.json`ファイルは、このVS Codeワークスペースで利用可能なMCPサーバーを設定します。

1. codespaceで`.vscode/mcp.json`を開きます。
2. 次のように、`github`サーバーがすでに設定されています。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       }
     }
   }
   ```

この`github`エントリはプロジェクトテンプレートに含まれるため、前の演習でCopilotがバックログのissueを参照できました。[リモートGitHub MCPサーバー][remote-github-mcp-server]を使用するためローカルへのインストールは不要です。VS CodeがHTTP経由で接続し、最初にツールを使用するときにGitHubへ認証します。

## Playwright MCP サーバーを追加する

2つ目のサーバーを追加します。[Playwright MCPサーバー][playwright-mcp-server]を使用すると、Copilotはブラウザーを制御でき、機能テストに必要な環境が整います。

1. `.vscode/mcp.json`に、次のような`playwright`エントリを`github`の横に追加します。

   ```json
   {
     "servers": {
       "github": {
         "type": "http",
         "url": "https://api.githubcopilot.com/mcp/"
       },
       "playwright": {
         "command": "npx",
         "args": ["@playwright/mcp@latest", "--headless"]
       }
     }
   }
   ```

2. ファイルを保存します。

リモートの`github`サーバーとは異なり、`playwright`は**ローカル**サーバーです。VS Codeが`npx @playwright/mcp@latest`を実行して起動します。`--headless`フラグは、ブラウザーを表示ウィンドウなしで実行するようPlaywrightに指示します。Codespaceにはデスクトップ画面がないため、この設定が必要です。

> [!NOTE]
> Tailspin ToysプロジェクトはエンドツーエンドテストでPlaywrightをすでに使用しているため、必要なブラウザーは通常インストール済みです。ブラウザーがないとCopilotから報告された場合は、`npx playwright install chromium`を実行して再試行します。

## サーバーを起動して信頼する

VS CodeはMCPサーバーを**必要なとき**に起動します。Copilotがサーバーのツールを初めて必要としたとき、VS Codeはサーバーを起動し、信頼を確認します。

1. `.vscode/mcp.json`で、`playwright`エントリの上に表示される**Start**アクションを選択し、サーバーを起動して設定が正しいことを確認します。
2. VS Codeがサーバーを信頼してよいか確認したら、設定を確認し、サーバーを起動できるよう信頼を選択します。

手動での起動は任意です。スキップした場合、次の手順でCopilotがツールを初めて必要とするときに、VS Codeがサーバーを起動し、信頼の確認を求めます。

## フィルタリング機能をテストする

[Playwright MCPサーバー][playwright-mcp-server]を使用すると、Copilotが実際のブラウザーを操作できます。アプリを確認するために自分で操作する代わりに、エージェントがページを開き、移動し、フィルターを適用して結果を報告します。会話を離れずに機能が期待通り動作するか確認する最も迅速な方法です。

内部では、Playwright MCPサーバーはスクリーンショットではなく、ページの[アクセシビリティツリー][playwright-mcp-server]を使用します。そのため、ボタン、リンク、リスト項目などの構造化されたラベル付き要素を支援技術と同じ方法で処理できます。簡単な機能チェックがアクセシビリティの簡易確認にもなります。

サーバーとアプリを接続したら、Copilotに作成したばかりのフィルタリング機能をテストするよう依頼します。

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

CopilotはPlaywright MCPサーバー経由でブラウザーを起動し、各手順を実行して結果を報告します。issueの受け入れ基準と照合し、問題があればフォローアップで修正を依頼してからpull requestを作成します。

> [!NOTE]
> このテストでは、アプリが`http://localhost:4321`で起動している必要があります。開発サーバーを停止していた場合は、プロンプトを送信する前に再起動します。CopilotがPlaywright MCPサーバーを初めて使用するときはブラウザーのダウンロードが必要になる場合があります。ブラウザーがないと報告された場合は、`npx playwright install chromium`を実行して再試行します。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## ブランチを publish して pull request を作成する

機能が正常に動作することを確認できたら、チームがレビューできるpull request（PR）を作成します。最初に`filtering-vscode`ブランチをpublishします。

1. Codespaceで**Source Control**パネルに移動し、Copilotが変更した内容を確認します。
2. **+**アイコンを選択して変更をステージします。
3. **Sparkle**ボタンを使用してコミットメッセージを生成します。

   ![変更内容を示すSource Controlパネルのスクリーンショット](../../../_images/ex3-source-control-changes.png)

4. **Publish**を選択して、ブランチをリポジトリにpushします。

## pull request を作成する

github.comやGitHubコマンドラインインターフェイス（CLI）など、pull requestを作成する方法はいくつかあります。すでにGitHub Copilotを使用しているため、CopilotにPRの作成を任せます。関連するissueを検索し、そのissueに関連付けたPRを作成できます。

1. Copilot Chatパネルに移動し、**New Chat**を選択して新しいセッションを開始します。
2. エージェントドロップダウンで**Agent**を選択し、CopilotがGitHubツールを使用できるようにします。
3. CopilotにPRの作成を依頼します。

   ```plaintext
   Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
   ```

4. 必要に応じて**Continue**を選択し、Copilotが情報を収集して操作を実行できるようにします。GitHubツールを初めて使用するときは認証を求められる場合があります。表示されるプロンプトに従って許可します。
5. Copilotがissueを検索し、正しいissueを特定してPRを作成する様子を確認します。
6. Copilotが生成したリンクを選択してpull requestを確認します。ただし、まだマージしないでください。

## 概要と次のステップ

この演習では、次のことを行いました。

- Model Context Protocol（MCP）と、MCPサーバーがCopilotのツールを拡張する仕組みを学びました。
- Playwright MCPサーバーをワークスペースに追加しました。
- ブラウザーでフィルタリング機能を手動テストしてから変更をリリースしました。
- ブランチをpublishし、フィルタリング作業のpull requestを作成しました。

MCPサーバーを使用して機能を**テスト**しました。MCPはCopilotを拡張する方法の一つにすぎません。次は[カスタムエージェントを作成][next-lesson]し、アクセシビリティレビューなどの集中したタスクを効率化しましょう。

## リソース

- [MCPとは何か、なぜ注目されているのか][mcp-blog-post]
- [Microsoft Playwright MCPサーバー][playwright-mcp-server]
- [GitHub MCPサーバー][github-mcp-server]
- [GitHub MCPレジストリ][mcp-registry]
- [VS CodeのMCPサーバー][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
