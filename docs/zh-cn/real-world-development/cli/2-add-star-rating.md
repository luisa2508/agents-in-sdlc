---
title: "第 2课 - 添加星级评分：快速获得成果"
description: "使用 Copilot CLI 对游戏卡片进行小幅修改，在转发浏览器中审查，并将其作为第一个拉取请求合并。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

已安装 Copilot CLI 并尝试过一次对话，现在可以对项目进行第一次修改。保持改动规模较小：游戏数据中已有星级评分，但主页上的游戏卡片尚未显示它。你将请智能体展示评分、审查更改并合并第一个拉取请求。

在本课中，你将：

- 在功能分支上开始一次聚焦的 Copilot 对话；
- 请智能体对项目进行小幅修改；
- 使用 `/diff` 审查更改；
- 在转发浏览器中运行应用以确认更改；
- 创建并合并第一个拉取请求。

## 场景

Tailspin Toys 中的每款游戏都有星级评分，游戏详情页已经显示该评分。主页上的游戏卡片目前只显示标题、类别、发行商和说明。作为热身练习，你将让智能体在每张卡片上显示现有评分；这是一个很适合首次会话的微小、独立修改。

## 对话的组成

**对话**是你与 Copilot CLI 就某项任务进行协作的场所。与 Copilot app 不同，普通 CLI 对话使用终端中当前检出的存储库和 Git 分支，而不会创建专用 worktree。保存的对话可让你稍后继续讨论；文件和分支仍是磁盘上的普通 Git 状态。

一次对话中会看到：

- 你的提示和智能体的回复；
- 智能体探索和编辑文件时的工具活动；
- 可通过 `/diff` 棘查的更改。

## 开始对话并请求更改

1. 返回 Codespace。
2. 如果终端未打开，按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 使用以下命令启动 Copilot：

   ```bash
   copilot --yolo
   ```

4. 使用斜杠命令 `/new` 并按 <kbd>Enter</kbd>，确保已开始新会话。
5. 使用以下提示请求更改：

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot 会探索项目、定位用于显示游戏详情的文件并创建必要代码。你已使用 Copilot CLI 添加了一个新功能！

## 审查差异

合并前应审查所有 AI 生成的更改，即使改动很小。

1. 输入 `/diff` 并检查每个更改文件。
2. 确认游戏卡片在评分存在时显示数字评分，在 `starRating` 为 `null` 时显示 `No rating yet`。
3. 确认测试覆盖两种状态。
4. 审查 Copilot 运行检查的结果，并请它修复任何失败。
5. 审查完成后，按 <kbd>Esc</kbd>退出差异界面。

> [!NOTE]
> 与所有生成式 AI 工具一样，Copilot 具有概率性而非确定性，因此你的具体代码可能不同。应审查行为，而不是期望完全相同的实现。

## 检查更改

不要只读代码而假定它能正常工作。请 Copilot 启动网站，以便在 Codespaces 转发的浏览器中检查更新后的界面：

1. 请 Copilot 启动应用：

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. 当 Codespaces 报告端口 `4321` 可用时，选择 **Open in Browser**。
3. 确认游戏卡片按满分五分显示评分。
4. 返回 Copilot，并请它停止已启动的服务器：

   ```plaintext
   Stop the development server you started.
   ```

## 创建并合并第一个拉取请求

功能已创建！现在创建拉取请求（PR）以合并新代码。

1. 请默认智能体提交更改：

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. 输入 `/pr create`。创建 PR 时，Copilot CLI 会推送现有提交并显示 PR URL。
3. 按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux）并选择 Copilot CLI 显示的 URL。
4. 审查更改文件和检查。
5. 准备就绪后，选择 **Merge pull request**，然后确认合并。
6. 返回 Codespace，并使用 `/exit`退出 Copilot CLI。
7. 更新本地 `main`：

   ```bash
   git checkout main
   git pull
   ```

## 总结和后续步骤

恭喜！你已使用 GitHub Copilot CLI 完成了第一次更改：

- 在功能分支上开始了聚焦对话；
- 指导智能体对游戏卡片进行小幅修改；
- 使用 `/diff`审查更改；
- 在转发浏览器中运行应用以确认星级评分；
- 创建并合并第一个拉取请求。

接下来，你将[从筛选 issue 开始并使用 Plan 和 Autopilot 模式][next-lesson]构建更大功能。

## 资源

- [关于 GitHub Copilot CLI][about-copilot-cli]
- [Copilot CLI 命令参考][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
