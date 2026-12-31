---
title: "レッスン 4 - カスタム instruction で Copilot を導く"
description: "リポジトリの instruction を確認し、ドキュメント標準を追加してフィルタリングコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使う場合、コンテキストは重要です。タスクを特定の方法で実施する必要がある場合は、そのガイダンスを Copilot に利用させる必要があります。[instruction ファイル][instruction-files]には、どのコードを作成するかだけでなく、どのように構造化するかが記述されています。フィルタリングを構築した今、Copilot が使用した instruction を確認し、ドキュメント標準を追加してコードに適用します。

このレッスンでは、次のことを行います。

- リポジトリの instruction とパススコープ instruction がエージェントに届く仕組みを確認する。
- instruction ファイルを更新し、コーディング標準に従わせる。
- instruction ファイルがコードに与える影響を確認する。

## シナリオ

優れた開発チームなら Tailspin Toys のように、開発プラクティスに関するガイドラインと要件を定めています。その内容には次が含まれます。

- コメントはコードを言い換えるのではなく、意図や自明でない判断を説明する。
- `db/` と `src/lib/` のエクスポート関数には、目的、パラメーター、戻り値を TSDoc/JSDoc で文書化し、該当する場合は注入可能な `db` 引数も記述する。
- 再利用可能な Astro コンポーネントには `Props` の契約を文書化し、関連コードの変更時にはコメントを最新に保つ。
- 既存のフォーマットと lint ガイダンスを維持する。

instruction ファイルを使うことで、Copilot にこれらのプラクティスに沿った作業に必要な情報を提供します。

## instruction ファイル

カスタム instruction を使うと、Copilot にコンテキストや好みを与え、コーディングスタイルや要件を理解させることができます。これは、より適切な提案やコードスニペットを得る強力な機能です。好みのコーディング規約やライブラリー、含めたいコメントの種類まで指定できます。リポジトリ全体の instruction、特定のファイルを対象とするタスクレベルの instruction を作成できます。

instruction ファイルには2種類あります。

- `.github/copilot-instructions.md`: リポジトリへの**すべての**リクエストで Copilot に送られる単一の instruction ファイルです。ほとんどのリクエストに関連するプロジェクトレベルの情報を記述します。
- `.github/instructions/*.instructions.md`: 特定の言語、ファイルタイプ、タスクのガイドラインを提供します。

> [!NOTE]
> その他の instruction形式とサポート状況は環境によって異なります。特定の形式に依存する前に、[カスタム instruction のサポートリファレンス][custom-instructions-support]を確認してください。

## プロジェクトのカスタム instruction ファイルを確認する

スタータープロジェクトには instruction ファイルが含まれています。変更前に内容を確認し、どのような影響があるか見てみましょう。

1. Codespace に戻ります。
2. Codespaces エディター（ターミナルではなく）で `.github/copilot-instructions.md` を開きます。
3. プロジェクトの簡潔な説明とコーディングガイダンスを確認します。これらの instruction は、このリポジトリで Copilot とやり取りするすべての場面に適用されます。
4. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データレイヤー、テストなどの instruction があることを確認します。
5. `.github/instructions/unit-tests.instructions.md` を開きます。先頭の `applyTo` フィールドに注目します。どのファイルに instruction を適用するかを決める glob を設定しています。
6. `.github/instructions/drizzle.instructions.md` を開きます。他の instruction ファイルや既存プロジェクトファイルへのリンクに注目してください。これにより大きな instruction セットを再利用可能な小さなファイルに分割し、Copilot が従う例を指定できます。

## チームのガイダンスに instruction を合わせる

既存のファイルはよい出発点ですが、まだ不足があります。コアの `copilot-instructions.md` を変更し、新しく生成する TypeScript に TSDoc コメントを追加させます。

1. `.github/copilot-instructions.md` の **Code formatting guidance** セクション（約35行目）を探します。
2. 次の項目を最後の bullet として追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使用する

Copilot CLI は会話の開始時にリポジトリ instruction を読み込みます。instruction を保存したらフィルタリング会話を終了して再開し、機能のコンテキストを失わずに新しいガイダンスで開始します。

1. フィルタリング会話が開いている場合は `/exit` を入力して終了します。Copilot CLI は会話を自動保存します。
2. `game-filters-cli` ブランチのリポジトリルートから保存済み会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示されたらフィルタリング会話を選び、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 更新したガイダンスを Copilot に適用させます。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。生成された新しい TSDoc コメントがコードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction ファイルからコンテキストを取得する仕組みを確認し、新しい標準を機能に適用しました。具体的には、次のことを行いました。

- リポジトリの instruction とパススコープ instruction がエージェントに届く仕組みを確認した。
- coding standards に従うよう instruction ファイルを更新した。
- instruction ファイルがコードに与える影響を確認した。

次に、lint とテストを一貫して実行できるよう、[再利用可能な quality-checks skill をカスタマイズして実行][next-lesson]します。

## リソース

- [Copilot CLI 用のカスタム instruction を追加する][instruction-files]
- [カスタム instruction サポート][custom-instructions-support]
- [カスタム instruction 作成のベストプラクティス][instructions-best-practices]
- [Awesome Copilot — instruction ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/
