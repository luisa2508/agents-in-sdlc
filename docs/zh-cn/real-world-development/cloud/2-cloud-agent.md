---
title: "练习 2 - GitHub Copilot 云智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义说明][previous-lesson] |
|:--|

许多组织都面临技术债务，例如未解决的安全问题、需要更新的遗留代码，以及因时间不足而长期搁置的功能请求。GitHub Copilot 云智能体可以自主更新代码和添加功能。完成后会生成可供开发人员审查的草稿 PR，从而将繁琐任务交给智能体，并让开发人员专注于更大的事项。

你将了解：

- 为生成代码自定义环境；
- 确保操作安全；
- 清晰界定 issue 范围的重要性；
- 如何分配 issue。

## 场景

Tailspin Toys 希望处理部分技术债务。初代网站的承包商未妥善编写文档；实际上几乎完全缺少文档。团队希望在所有导出的函数中添加 TSDoc 文档注释。

设计团队还希望在游戏详情页展示同类别的相关游戏，以便用户继续浏览。当前不要求完整实现，只需可用于接受 UX 测试的版本。

这些任务通常会被优先级更高的工作推迟，很适合交给 Copilot 云智能体异步处理。

## 介绍 GitHub Copilot 云智能体

[GitHub Copilot 云智能体](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent-formerly-copilot-coding-agent) 可以在后台执行任务，方式与人类开发人员类似。[将 GitHub issue 分配给 Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions) 后，它会创建草稿拉取请求跟踪进度、设置环境并开始工作。你可以在会话进行中或完成后查看。准备审查时，它会在拉取请求中提及你。

## 明确界定任务范围

即使看似简单的操作，在深入分析后也可能具有复杂性。请仔细界定分配给云智能体的任务，并将其视为 AI结对程序员：分阶段工作、学习、试验并适时调整。

## 配置云智能体环境

云智能体使用 [GitHub Actions][github-actions] 运行工作环境。可通过 `.github/workflows/copilot-setup-steps.yml` 中的[专用设置工作流][setup-workflow]提前配置环境。

实验环境已预配置 Node.js、项目依赖、端到端测试所需浏览器，以及迁移和填充后的 SQLite 数据库。

```yaml
name: "Copilot Setup Steps"

on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"
      - name: Install JavaScript dependencies
        run: npm ci
      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium
      - name: Set up the database
        run: npm run db:setup
```

该工作流中的要点包括：

- 名为 `copilot-setup-steps` 的单个 job 会在 GitHub Actions 中 Copilot 开始处理拉取请求前执行；
- `workflow_dispatch` 触发器允许从存储库的 **Actions** 选项卡手动运行工作流，以便测试环境。

## 添加文档

文档缺失会拖慢生产力并增加维护或新成员入门的难度。可将添加文档作为 issue 分配给云智能体。

1. 在新浏览器标签页中打开存储库。
2. 选择 **Issues**，再选择 **New issue**。
3. 选择 **Blank issue**。
4. 将 **Title** 设置为 `Code lacks documentation`。
5. 将 **Description** 设置为：

   ```plaintext
   Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
   ```

6. 创建 issue。
7. 在右侧选择 **Assign to Copilot**。
8. 等待并审查生成的草稿 PR。可能需要几分钟。

## 添加相关游戏区块

再次创建 issue：

1. 在存储库中打开 **Issues** 并选择 **New issue**。
2. 将 **Title** 设置为 `Show related games on the game details page`。
3. 将 **Description** 设置为：

   ```markdown
   We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
   ```

4. 创建 issue，并选择 **Assign to Copilot**。

> [!NOTE]
> 工作开始时，issue 首条评论可能显示 👀 表情，表示 Copilot 正在处理任务。

## 总结和后续步骤

本课介绍了 [GitHub Copilot 云智能体][copilot-agents]。你可以将 issue 异步分配给 Copilot，以处理技术债务、新功能或迁移。

接下来，[创建并使用自定义智能体][next-lesson]。

## 资源

- [关于 Copilot 云智能体][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]

| [下一课：自定义智能体 →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions
