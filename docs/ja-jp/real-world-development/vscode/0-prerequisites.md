---
title: "演習 0: 前提条件"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

VS Code 演習を始める前に、必要な環境をすべて準備します。Tailspin Toysリポジトリのコピーを作成し、作業に使用する[codespace][codespaces]を起動して、エディターでGitHub Copilot Chatが動作していることを確認します。

## ラボリポジトリをセットアップする

作成するコード用のリポジトリのコピーを作成するため、[テンプレート][template-repository]からインスタンスを作成します。新しいインスタンスにはラボに必要なファイルがすべて含まれ、演習を進めながら使用します。

1. 新しいブラウザーウィンドウで、[Tailspin Toysテンプレート][tailspin-template]を開きます。
2. ラボリポジトリページの**Use this template**ボタンを選択し、リポジトリのコピーを作成します。その後、**Create a new repository**を選択します。

    ![Use this templateボタン](../../../_images/ex0-use-template.png)

3. GitHubまたはMicrosoftが主催するイベントの一環としてワークショップを受講している場合は、メンターの指示に従ってください。それ以外の場合は、GitHub Copilotにアクセスできる組織に新しいリポジトリを作成できます。

    ![リポジトリテンプレート設定を入力する画面](../../../_images/ex0-repository-settings.png)

4. 作成したリポジトリパス（**organization-or-user-name/repository-name**）をメモしてください。ラボの後半で参照します。

> [!NOTE]
> **バックログの準備が完了しています**
>
> テンプレートからリポジトリを作成すると、GitHub issueのバックログが自動的に作成されます。ワークショップ全体を通してこのissueを使用します。新しくissueを作成する必要はありません。

## codespace の作成

次に、codespaceを使用してラボの演習を完了します。

[GitHub Codespaces][codespaces]はブラウザーでコードの作成、実行、デバッグを行えるクラウドベースの開発環境です。複数のプログラミング言語、拡張機能、ツールをサポートする、完全な機能を備えたIDEを提供します。

1. 新しく作成したリポジトリに移動します。
2. 緑色の**Code**ボタンを選択します。

    ![Codeボタンを選択](../../../_images/ex0-code-button.png)

3. **Codespaces**タブを選択し、**+**ボタンで新しいCodespaceを作成します。

    ![新しいcodespaceを作成](../../../_images/ex0-create-codespace.png)

codespaceの作成には数分かかりますが、すべてのサービスを手動でインストールする場合よりもはるかに速いです。この間、次の演習で取り上げるGitHub Copilotの他の機能を確認できます。

> [!CAUTION]
> 後の演習でcodespaceに戻ります。当面はブラウザーのタブで開いたままにしてください。

> [!NOTE]
> このワークショップはcodespaceまたはローカルの[dev container][dev-containers]で実行できるように設計されています。どちらもスムーズな操作に必要な前提条件を備えています。ローカルで実行する場合は、クローンしたリポジトリをVS Codeで開き、プロンプトが表示されたら**Reopen in Container**を選択してください。VS Codeはcodespaceと同じdev containerを構築します。

## GitHub Copilot Chat とエージェントモード

GitHub Copilot Chatのエージェントモードにアクセスするには、IDEにGitHub Copilot Chat拡張機能がインストールされている必要があります。GitHub Codespaceを使用している場合は、通常すでにインストールされています。

> [!TIP]
> GitHub Copilot Chat拡張機能がインストールされていない場合は、[Visual Studio Code Marketplaceからインストール][copilot-chat-extension]できます。または、Visual Studio Codeで拡張機能ビューを開き、**GitHub Copilot Chat**を検索して**インストール**を選択します。

拡張機能をインストールしたら、有効化するためにGitHubアカウントで認証する必要がある場合があります。

1. codespaceに戻ります。
2. エディターの右側にCopilot Chatが表示されていない場合は、codespace上部の**Copilot Chat**アイコンを選択します。
3. Copilot Chatウィンドウに「Hello world」などのメッセージを入力し、Enterキーを押します。これでCopilot Chatが有効になります。
4. 認証していない場合は、GitHubアカウントへのサインインを求められます。表示される手順に従って認証します。

    ![Copilot Chat認証プロンプトの例](../../../_images/ex1-copilot-authentication.png)

5. 認証後、Copilot Chatウィンドウが表示されます。

## 概要

ラボリポジトリのコピーを作成し、コードの作成を開始するcodespaceの作成プロセスを開始しました。

## 次のステップ

Copilotを活用しましょう。[演習1 - カスタム指示][next-lesson]に進み、プロジェクトの規約をCopilotに教えます。

## リソース

- [GitHub Codespaces概要][codespaces]
- [テンプレートからリポジトリを作成する][template-repository]
- [Codespacesを使い始める][codespaces-quickstart]

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers
[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[copilot-chat-extension]: https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-chat
[next-lesson]: ../1-custom-instructions/
