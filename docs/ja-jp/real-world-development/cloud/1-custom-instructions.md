---
title: "演習1 - カスタム instruction（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: Copilot cloud agent →][next-lesson]

生成AIを使う場合、コンテキストは重要です。タスクを特定の方法で実施する必要がある場合、あるいはCopilotに背景情報を伝える必要がある場合、そのコンテキストが到達可能である必要があります。[instructionファイル][instruction-files]はそのガイダンスを提供し、Copilotが何をするかだけでなくどのようにするかを理解させます。

この演習では、次のことを行います。

- リポジトリのカスタム instructionとパススコープinstructionが、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメント標準をCopilotに伝える仕組みを確認する。
- `.github/copilot-instructions.md`にリポジトリ全体の新しい標準を追加する。

> [!NOTE]
> VS CodeやCLIハーネスと異なり、ここではbefore/afterプロンプトを実行しません。Copilot cloud agentはGitHub issue上で非同期に動作するため、リアルタイムの並行比較は困難です。このハーネスの後半で生成されたpull requestをレビューすると、instructionファイルの影響を確認できます。

## instructionファイル

### シナリオ

優れた開発チームならTailspin Toysのように、開発プラクティスに関するガイドラインと要件を定めています。その内容には次が含まれます。

- データレイヤーには常に単体テストが必要。
- UIはダークモードでモダンな外観にする。
- TSDoc doc commentでコードにドキュメントを追加する。
- 各ファイルの先頭に、ファイルの目的を説明するコメントブロックを追加する。

instructionファイルを使うことで、Copilotにチームのプラクティスに沿った作業に必要な情報を提供します。

### カスタム instruction

カスタム instructionは、コーディングスタイルや要件をCopilotが理解できるよう、コンテキストや好みを提供します。好みの規約、ライブラリー、コメントの種類を指定できます。リポジトリ全体のinstruction、特定ファイルやタスク向けのinstructionを作成できます。

instructionファイルには2種類あります。

- `.github/copilot-instructions.md`: リポジトリへのすべてのリクエストでCopilotに送られる単一ファイル。技術スタック、構築内容、ベストプラクティス、グローバルガイダンスなど、ほとんどのチャットやCLIリクエストに関連するプロジェクトレベルの情報を記述します。
- `.github/instructions/*.instructions.md`: 特定タスクやファイルタイプ向けのinstruction。TypeScriptやAstro、UIコンポーネント、新しい単体テストセットなどのガイドラインを提供できます。

> [!NOTE]
> IDEでのinstructionファイルはコード補完や次の編集候補ではなく、Copilot Chatのコード生成に使用されます。
>
> Copilot Chat、Copilot CLI、Copilot cloud agentは、リポジトリレベルのinstructionと、`applyTo`frontmatterを持つ`*.instructions.md`ファイルの両方をコード生成時に使用します。
>
> CopilotはAGENTS.mdやCLAUDE.mdなど、ほかの標準のinstructionファイルも[サポート][custom-instructions-support]します。

### instructionファイル管理のベストプラクティス

- `copilot-instructions.md`は構築内容、プロジェクト構造、グローバルコーディング標準などプロジェクトレベルのガイダンスに限定します。
- `*.instructions.md`は単体テスト、Astroコンポーネント、データレイヤーなどのファイルタイプやタスクに特化させます。
- 自然言語を使い、明確なガイダンスと適切・不適切なコード例を示します。

instructionファイルを作成する唯一の正解はありません。AIも同様で、試行錯誤を通してプロジェクトに最適な方法を見つけます。

> [!TIP]
> GitHub Copilotを使用するすべてのプロジェクトには、堅牢なinstructionファイルのコレクションを用意することをお勧めします。サンプルプロジェクトでは、[UI更新][ui-instructions]や[Astro][astro-instructions]などさまざまなタスク向けのファイルがあります。
>
> Copilotはinstructionファイルの生成も支援できます。表面ごとに方法が異なります（たとえばVS Codeでは**Configure Chat → Generate Agent Instructions**、Copilot CLIでは`/init`）。このレッスンでは、対象となる作業面に応じた操作を案内します。
>
> テンプレートや開始点を探す場合は、instructionファイル、カスタムエージェントなどのリソースがある[awesome-copilot][awesome-copilot]を参照してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## プロジェクトのカスタム instructionを確認する

このリポジトリには、1つのコア`.github/copilot-instructions.md`と、さまざまなタスク向けの`*.instructions.md`ファイルが含まれています。

1. `.github/copilot-instructions.md`を開きます。
2. プロジェクト概要と**Agent notes**、**Code standards**、**Scripts**、**Repository Structure**などのセクションを確認します。
3. `.github/instructions`フォルダーを確認し、Astro、Drizzle、テスト向けinstructionがあることを確認します。
4. `.github/instructions/unit-tests.instructions.md`を開き、先頭の`applyTo`フィールドが`**/*.test.ts`などのファイルへinstructionをスコープすることを確認します。
5. 最後に`.github/instructions/drizzle.instructions.md`を確認し、ほかのinstructionや既存プロジェクトファイルへのリンクを見ます。
6. 単体テストに特化したinstructionを確認します。

> [!NOTE]
> `copilot-instructions.md`の**Code formatting requirements**はコーディング標準を示しますが、まだコード内ドキュメントを必須としていません。次の手順でTSDoc doc commentとファイルコメントヘッダーのルールを追加します。

## 新しいリポジトリ標準を追加する

プロジェクト全体のルールとして、ドキュメントをTSDoc doc commentとファイルレベルコメントヘッダーでコード内に記述する規則を追加します。

1. ターミナルで作業ブランチを作成します。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

2. `.github/copilot-instructions.md`を開き、約27行目付近の**Code formatting requirements**を探します。
3. 次のMarkdownを既存standardの下に追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. ファイルを保存します。

## instruction更新をcommit、push、mergeする

cloud agentはissueが対象とするブランチからinstructionを読みます。変更を`main`に反映させる必要があります。

1. ステージングしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをpushします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.comで`custom-instructions-cloud`から`main`へのpull requestを作成してマージします。

> [!TIP]
> ワークショップでは`main`で直接作業することもできますが、ブランチ手順は実プロジェクトに近い進め方です。

## 概要と次のステップ

このプロジェクトでCopilotがinstructionファイルからコンテキストを取得する仕組みを確認し、`.github/copilot-instructions.md`にリポジトリ全体の新しい標準を追加しました。以降の演習で生成されるpull requestにこの標準が反映されることを確認します。

次に、[最初のissueをCopilot cloud agentに割り当てます][next-lesson]。

## リソース

- [GitHub Copilotカスタマイズ用instructionファイル][instruction-files]
- [カスタム instruction作成のベストプラクティス][instructions-best-practices]
- [よりよいカスタム instructionを書くための5つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instructionファイル、カスタムエージェントなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
