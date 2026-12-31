---
title: "演習0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

Copilot cloud agentの演習を始める前に準備を整えます。[Template][template-repository]からTailspin Toysリポジトリのコピーを作成し、instructionファイルの編集とcloud agentの作業レビューに使う[codespace][codespaces]を起動します。

## ラボリポジトリをセットアップする

作成したコード用のリポジトリコピーを作成するには、テンプレートからインスタンスを作ります。新しいインスタンスにはラボに必要なファイルが含まれます。

1. 新しいブラウザーウィンドウで[Tailspin Toysテンプレート][tailspin-template]を開きます。
2. ラボリポジトリページの**Use this template**を選択し、**Create a new repository**を選択してコピーを作成します。

   ![Use this templateボタン](../../../_images/ex0-use-template.png)

3. GitHubまたはMicrosoftが主催するイベントで参加している場合は、メンターの指示に従います。それ以外の場合は、GitHub Copilotにアクセスできる組織にリポジトリを作成できます。

   ![リポジトリテンプレート設定](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリパス（**organization-or-user-name/repository-name**）をメモします。

## codespaceを作成する

次に、codespaceを使ってラボ演習を進めます。

[GitHub Codespaces][codespaces]はブラウザーでコードの作成、実行、デバッグを行えるクラウド開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする完全なIDEを提供します。

1. 新しく作成したリポジトリに移動します。
2. 緑色の**Code**ボタンを選択します。

   ![Codeボタンを選択](../../../_images/ex0-code-button.png)

3. **Codespaces**タブを選択し、**+**ボタンで新しいCodespaceを作成します。

   ![新しいcodespaceを作成](../../../_images/ex0-create-codespace.png)

codespaceの作成には数分かかりますが、手動で各サービスをインストールするよりはるかに速いです。

> [!CAUTION]
> 後の演習でcodespaceに戻ります。当面はブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップはcodespaceまたはローカル[dev container][dev-containers]で実行できます。どちらも必要な前提条件を整えた環境を提供します。ローカルで実行する場合は、クローンしたリポジトリをVS Codeで開き、プロンプトが表示されたら**Reopen in Container**を選択します。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 概要

ラボリポジトリのコピーを作成し、codespaceの作成を開始しました。このcodespaceを使ってCopilot cloud agentと協力します。

## 次のステップ

cloud agentが従うカスタム instructionを追加します。[演習1 - カスタム instruction][next-lesson]に進んでください。

## リソース

- [GitHub Codespaces概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespacesを開始する][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
