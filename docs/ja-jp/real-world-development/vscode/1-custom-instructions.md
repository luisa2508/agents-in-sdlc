---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成AIで作業する際にはコンテキストが重要です。タスクを特定の方法で実行する必要がある場合や、Copilotが知っておくべき背景情報がある場合は、そのコンテキストに確実にアクセスできるようにします。特定のコンテキストを共有する方法は複数あり、その中でも重要なのが[instructionファイル][instruction-files]です。これはコード生成のための指示を提供する仕組みです。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパススコープinstructionファイルを通して、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準がCopilotに届く仕組みを確認します。
- 現在のinstructionで、フィルタリング用の最初のデータスライス（publishers helper）を生成します。
- `.github/copilot-instructions.md`にリポジトリ全体の新しい標準を追加します。
- 同じプロンプトを再実行し、生成コードが新しい標準を取り入れる様子を確認します。
- instructionの更新とフィルタリングスライスを`main`にコミットし、次の演習で更新後の指示をCopilotが使用できるようにします。

> [!CAUTION]
> 生成コードは設定した一部の標準から外れる場合があります。Copilotは確率的に動作します。この演習の目的は、instructionを更新した後に動作がどのように変わる傾向があるかを確認することであり、出力を文字単位で一致させることではありません。

## instructionファイル

### シナリオ

Tailspin Toysには、開発手法に関するガイドラインと要件があります。これには次のものが含まれます。

- データレイヤーには常に単体テストが必要です。
- UIはダークモードでモダンな外観にします。
- TSDoc doc commentの形式でコードにドキュメントを追加します。
- 各ファイルの先頭に、ファイルの目的を説明するコメントブロックを追加します。

instructionファイルを使用することで、Copilotが上記の方針に沿って正しく作業できる情報を確実に提供します。

### カスタム instruction

カスタム instructionを使用すると、Copilotにコンテキストと設定を提供し、コーディングスタイルや要件をより正確に理解させることができます。これは、より適切な提案やコードスニペットを得るためにCopilotを誘導できる強力な機能です。好みのコーディング規約やライブラリ、コードコメントの形式などを指定できます。リポジトリ全体に適用するinstructionと、特定のタスク向けのinstructionを作成できます。

instructionファイルには2種類あります。

- `.github/copilot-instructions.md`は、リポジトリへの**すべての**リクエストでCopilotに送られる単一のinstructionファイルです。プロジェクトレベルの情報、チャットやCLIリクエストで重要になる技術スタック、構築内容の概要、ベストプラクティス、グローバルガイダンスなどを記載します。
- `.github/instructions/*.instructions.md`ファイルは、特定のタスクやファイルタイプ向けのinstructionです。TypeScriptやAstroのガイドライン、UIコンポーネントの作成方法、新しい単体テストの作成方法などを指定できます。

> [!NOTE]
> IDEで作業する場合、instructionファイルはCopilot Chatでのコード生成にのみ使用され、コード補完や次の編集候補には使用されません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agentは、コード生成時にリポジトリレベルのinstructionと、`applyTo`フロントマターを持つ`*.instructions.md`ファイルの両方を使用します。
>
> また、CopilotはAGENTS.mdやCLAUDE.mdなど、[他の標準を使用するinstructionファイル][custom-instructions-support]もサポートしています。

### instructionファイル管理のベストプラクティス

instructionファイルの作成について詳しく説明することはこのワークショップの範囲外です。ただし、サンプルプロジェクトの例は代表的なアプローチです。大まかには次のようになります。

- `copilot-instructions.md`のinstructionは、構築内容、プロジェクト構造、グローバルなコーディング標準など、プロジェクトレベルのガイダンスに限定します。
- `*.instructions.md`ファイルは、単体テスト、Astroコンポーネント、データレイヤーなどのファイルタイプや特定のタスク向けの詳細なinstructionを提供します。
- 自然言語を使用し、明確なガイダンスと、適切なコードと避けるべきコードの例を示します。

instructionファイルを使用する唯一の正解はありません。AIも同様で、プロジェクトで最も効果的な方法は試行錯誤で見つかります。

> [!TIP]
> GitHub Copilotを使用するすべてのプロジェクトには、堅牢なinstructionファイルのコレクションを用意することをお勧めします。このプロジェクトで確認すると、[UI更新][ui-instructions]や[Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilotはinstructionファイルの生成も支援できます。表面ごとに方法が異なります（たとえばVS Codeでは**Configure Chat → Generate Agent Instructions**、Copilot CLIでは`/init`）。
>
> テンプレートや開始点を探している場合は、instructionファイル、カスタムエージェントなどのリポジトリである[awesome-copilot][awesome-copilot]を参照してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム指示を確認する

このリポジトリに含まれるinstructionファイルを確認します。コアの`copilot-instructions.md`と、さまざまなタスク向けの`*.instructions.md`ファイルのコレクションがあります。エディターまたはGitHubのWeb UIで開いてください。

1. `.github/copilot-instructions.md`を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure**などのセクションを確認します。**Code standards**の下にある、ネストされた**GitHub Actions Workflows**ガイダンスも確認してください。これらはCopilotとのあらゆるやり取りに適用されます。
3. `.github/instructions`フォルダーを開いて内容を確認します。Astroファイル、Drizzleデータレイヤー、テストなどに関するinstructionがあることを確認します。
4. `.github/instructions/unit-tests.instructions.md`を開きます。先頭の`applyTo`フィールドに注目してください。このglobはリポジトリルートからの相対パターンで、どのファイルにinstructionを適用するかを決定します。たとえば、`**/*.test.ts`に一致するすべてのTypeScriptテストファイルに適用されます。
5. 単体テスト作成に特化したinstructionを確認します。
6. 最後に`.github/instructions/drizzle.instructions.md`を開き、末尾までスクロールします。`unit-tests.instructions.md`やプロジェクト内の既存ファイルへのリンクに注目してください。これらのリンクを使用すると、大規模なinstructionセットを小さく再利用可能なファイルに分割し、Copilotに従うべき例を示すことができます（リンク先のパスはinstructionファイルからの相対パスです）。

> [!NOTE]
> `copilot-instructions.md`の**Code formatting requirements**セクションには、プロジェクトのコーディング標準が記載されていますが、まだコード内ドキュメントに関するルールがありません。次の手順でTSDoc doc commentとファイルコメントヘッダーのルールを追加します。

## ブランチを作成する

ベストプラクティスに従って、変更用のブランチを作成します。

1. 前の演習で使用したcodespaceに戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd>（Mac）または<kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instruction 更新前に Copilot Chat を使う

> [!TIP]
> **Copilot Chatを開く**
>
> 以下の演習を始める前に、codespaceに戻り、Copilot Chatパネルを開いて**New Chat**を選択し、新しい会話を開始します。モードとモデルの選択は演習ごとに指示します。

カスタム instructionの影響を確認するため、現在のinstructionファイルを使用してプロンプトを送信します。その後、instructionを更新して同じプロンプトを再送信し、違いを確認します。

1. 前の演習で開いたエディタータブを閉じ、Copilotが必要なコンテキストだけを参照するようにします。
2. helperが配置される場所をCopilotに知らせるため、`src/lib/publishers.ts`を開きます。
3. Chatビューのエージェントドロップダウンから**Agent**を選択し、Copilotがファイルを変更できるようにします。

   ![Chatビューのエージェントピッカーを示すスクリーンショット](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilotがプロジェクトを調査し、helperファイルとテストを含むコード更新を適用します。
6. 提案されたhelperは、最初の引数として`db`クライアントを受け取り、型付きのpublishers配列を返す型付き関数になります。これは`.github/instructions/drizzle.instructions.md`（`src/lib/*.ts`に適用）のデータレイヤー規約によるものです。
7. 提案されたコードにTSDoc doc commentとファイルレベルのコメントヘッダーがないことを確認します。

> [!CAUTION]
> Copilotは確率的に動作するため、instructionがなくてもdoc commentを追加する場合があります。その場合でも問題ありません。instruction更新後の一貫性の改善こそがこの演習の目的です。

## 新しいリポジトリ標準を追加する

前述のとおり、`.github/copilot-instructions.md`はCopilotにプロジェクトレベルの情報を提供するためのファイルです。リポジトリのコーディング標準を記録し、コード提案を改善します。

1. `.github/copilot-instructions.md`を再度開きます。
2. **Code formatting requirements**セクションを探します。通常27行付近にあります。プロジェクトのコーディング標準を示すセクションですが、コード内ドキュメントのルールがないため、生成されたhelperにdoc commentが含まれませんでした。
3. 既存の標準のすぐ下に、CopilotがファイルコメントヘッダーとTSDoc doc commentを追加するよう指示する次のMarkdownを追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md`を保存します。

> [!TIP]
> 前のレッスンで確認したように、instructionファイルはリポジトリレベル（`.github/copilot-instructions.md`）でグローバルガイダンスを提供するか、特定の言語やファイルタイプ向けに`*.instructions.md`ファイルで提供できます。リポジトリ全体の標準であるdoc commentルールには、リポジトリレベルのファイルが適しています。

## prompt を再実行して変更を確認する

1. Copilot Chatに戻り、**New Chat**を選択して会話履歴をクリアします。
2. Copilotが正しいファイルに注目できるよう、再び`src/lib/publishers.ts`を開きます。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されます。

   ```typescript
   /**
    * Tailspin Toys Crowd Funding プラットフォーム用の publisher データアクセスヘルパー。
    * データベースから publisher 情報を取得する関数を提供します。
    */
   ```

5. 提案された関数に、次のようなTSDoc commentが追加されます。

   ```typescript
   /**
    * ID と名前を含むすべての publisher の一覧を返します。
    *
    * @param db - Drizzle データベースクライアント。
    * @returns publisher オブジェクトの配列に解決する promise。
    */
   ```

新しいプロジェクト標準を適用し、次の演習で使用する実際のコードに影響を与えました。

## instruction を commit してブランチを push する

instructionファイルもリポジトリ資産であり、ほかの項目と同じソース管理方法で管理します。

1. <kbd>Control</kbd>+<kbd>`</kbd>（Mac）または<kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押して、新しいターミナルウィンドウを開きます。
2. instructionの更新とhelperの変更が存在することを、次のコマンドで確認します。

   ```bash
   git status
   ```

3. instructionの更新と、helper基盤用にCopilotが変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # テストなどの追加ファイルがある場合は、そのファイルも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにpushします。

   ```bash
   git push -u origin custom-instructions
   ```

## pull request を作成してマージする

ブランチをpushしたら、バックログのドキュメント標準issueに関連付けるpull requestを作成します。手動でも作成できますが、Copilotを使用して作業を任せることもできます。プロジェクトにはGitHubツールが接続されています。

> [!NOTE]
> これはGitHub操作をCopilotに任せる最初の演習です。プロジェクトテンプレートにはGitHubツールが設定済みであるため追加のセットアップは不要です。最初にツールを使用するとき、VS CodeはGitHubへのサインインを求める場合があります。表示されるプロンプトに従って許可してください。この接続については、後の演習で詳しく扱います。

1. codespaceでCopilot Chatを開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）または<kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）を押してCopilot Chatビューを開き、エージェントピッカーで**Agent**を選択します。
3. instructionファイルの更新に関するissueを検索し、現在のブランチからPRを作成するようCopilotに依頼します。PRでは、instructionの更新と新しいpublishers helper基盤の両方を説明し、issueをクローズする関連付けを含めます。

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilotがissueの検索とPRの作成を開始します。
5. CopilotがGitHub操作を実行するために**Allow**を求めたら、コマンドを確認して適切に許可します。
6. PRが作成されたら、次のプロンプトでmainへのマージとローカルブランチのmainへの切り替えをCopilotに依頼します。

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub操作やシェルコマンドの実行を求められたら、内容を確認して必要に応じて許可します。

GitHub Copilotの支援を受けてpull requestを作成し、マージできました。

## 概要と次のステップ

instructionファイルからコンテキストを取得する仕組みを確認し、Copilot Chatで次の作業を行いました。

- コード生成プロンプトを送信し、既存のinstructionを使用した場合の出力を確認しました。
- `.github/copilot-instructions.md`にリポジトリ全体の新しい標準を追加しました。
- 同じプロンプトを再実行し、提案されたコードが新しい標準を取り入れる様子を確認しました。
- instructionの更新とhelper基盤を`main`にコミットし、次の演習で使用できるようにしました。

次は、[エージェントモード][next-lesson]でinstructionを活用し、Copilotがコードベース全体に新機能を追加します。

## リソース

- [GitHub Copilotカスタマイズ用instructionファイル][instruction-files]
- [カスタムinstruction作成のベストプラクティス][instructions-best-practices]
- [よりよいカスタムinstructionを書くためのヒント][copilot-instructions-five-tips]
- [個人向けカスタムinstruction][personal-instructions]
- [Awesome Copilot — instructionファイル、カスタムエージェント、その他のリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
