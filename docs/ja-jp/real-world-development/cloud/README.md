---
slug: ja-jp/real-world-development/cloud
title: "GitHub Copilot cloud agent"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

**[GitHub Copilot cloud agent](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent)**は、GitHub Copilotをクラウドで非同期に動作させます。GitHubで作業を割り当てると、cloud agentがバックグラウンドでリポジトリを調査し、変更を加え、pull requestを作成します。ユーザーはほかの作業に集中できます。

演習では、cloud agentが従うカスタム instruction を追加し、GitHub issueを割り当てて実装させます。作業をレビューし、カスタムエージェントで方針を調整し、agentsダッシュボードでセッションを監視・操作し、pull requestをレビューして結果を反復改善します。

## 演習

| 演習 | トピック | 説明 |
|----------|-------|-------------|
| [0. 前提条件][ex0] | セットアップ | リポジトリとcodespaceを作成する |
| [1. カスタム instruction][ex1] | コンテキスト | cloud agentが従うカスタム instructionを追加する |
| [2. Cloud Agent][ex2] | 非同期エージェント | Copilot cloud agentにissueを割り当てる |
| [3. カスタムエージェント][ex3] | 専門エージェント | カスタムエージェントを確認して使用する |
| [4. エージェントの管理][ex4] | 監視 | エージェントセッションを監視・操作する |
| [5.反復改善][ex5] | レビュー | PRをレビューし、Copilotの作業を反復改善し、次のステップを選ぶ |

## 前提条件

ワークショップに参加する前に、次を確認してください。

- [ ] 有効な **Copilot Student、Pro、Pro+、Business、Enterprise** プランがあるGitHubアカウント
- [ ] アカウントまたは組織でCopilot cloud agentが有効になっていること

> [!TIP]
> 有料プランをお持ちでない場合、認証済み学生は[GitHub Education][callout-student-plan-education]でGitHub Copilotを無料で利用できます。**Copilot Student**プランには、このワークショップで使用するエージェント、MCP、コードレビュー、Copilot CLI機能が含まれるため、すべてのハーネスを完了できます。

[callout-student-plan-education]: https://github.com/education/students

> [!NOTE]
> Cloud agentは**Copilot Student、Pro、Pro+、Business、Enterprise**で利用できます。Copilot Freeでは利用できません。Copilot BusinessまたはEnterpriseでは、管理者が組織で有効にする必要があります。

> [!NOTE]
> このハーネスではMCPを扱いません。CopilotでMCPサーバーを使用するには、[CLIハーネス](../cli/)または[VS Codeハーネス](../vscode/)を参照してください。

## はじめに

**[演習0: 前提条件から開始する →][ex0]**

[ex0]: 0-prerequisites/
[ex1]: 1-custom-instructions/
[ex2]: 2-cloud-agent/
[ex3]: 3-custom-agents/
[ex4]: 4-managing-agents/
[ex5]: 5-iterating/
