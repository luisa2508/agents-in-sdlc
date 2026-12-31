---
title: "练习 2 - 使用 Copilot 智能体模式添加新功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

应用程序的简单更新通常需要修改多个文件并运行测试。Copilot 智能体模式正是为此设计：它可以探索现有项目结构、执行必要更新、运行测试并修复发现的问题，帮助你在站点中引入新功能。

> [!NOTE]
> 智能体模式和云智能体适用于不同场景。智能体模式在 IDE 中执行任务，反馈更快；云智能体则异步处理 issue 和拉取请求，像团队成员一样协作。

在本练习中，你将了解：

- Copilot 智能体模式如何探索项目、识别相关文件并协调修改；
- GitHub Copilot 智能体模式如何跨 UI 和数据层实现新功能；
- 如何在合并到代码库前审查智能体生成的更改和测试。

## 场景

随着游戏数量增加，用户希望按类别和发行商筛选。上一练习已添加 publisher helper，本练习将使用 Copilot 智能体模式完成剩余的数据层、UI 和测试工作。

## 运行 Tailspin Toys 网站

在修改前，先了解网站当前功能：

- 网站是面向桌游爱好者的众筹平台，列出游戏并展示详情。
- 这是一个单一 Astro 应用，在构建时将页面渲染为静态 HTML。
- 页面通过 Drizzle ORM 直接在 frontmatter 中查询本地 SQLite 数据库；没有独立后端 API 或客户端 UI 框架。
- 可复用的数据访问 helper 位于 `src/lib/`；交互使用标准 DOM API 和小范围 Astro `<script>`。

1. 返回 codespace，确认已回到 `main`。
2. 打开新终端；使用 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）。
3. 创建筛选功能分支：

   ```bash
   git checkout main
   git pull
   git checkout -b filtering-vscode
   ```

4. 运行以下命令启动网站：

   ```bash
   npm run dev
   ```

5. 待 Astro 开发服务器就绪后，在终端中按住 <kbd>Command</kbd>（Mac）或 <kbd>Ctrl</kbd>（Windows/Linux）并选择 `http://localhost:4321`。

> [!NOTE]
> 在 Codespace 中，选择终端中的 localhost 链接会跳转到 `https://<your-codespace-name>-4321.app.github.dev/`，这是指向当前 codespace 的私有隧道。

## 使用 Copilot 浏览待办事项

> [!TIP]
> **打开 Copilot Chat**
>
> 返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始干净的新对话。

1. 在 Chat 视图的智能体下拉菜单中选择 **Agent**。

   ![显示 Chat 视图智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

2. 从可用模型列表中选择 **Claude Sonnet 4.5**。

> [!CAUTION]
> 本研讨会并不表示偏好某个特定模型；编写研讨会时使用的是 Claude Sonnet 4.5，因此示例包含该模型。由于 LLM 具有概率性，实际建议可能与研讨会中的示例有所不同，这是正常现象。

3. 使用以下提示询问 Copilot 的 issue 待办事项：

   ```plaintext
   Please show me the backlog of items from my GitHub repository. Help me prioritize them based on those which will be most useful to the user.
   ```

4. 选择 **Continue**，允许它列出所有 issue。
5. 审查生成的 issue 列表及优先级。

## 实现筛选功能

完成筛选功能至少需要更新以下部分：

- 在数据层（`src/lib/`）中添加或完善筛选逻辑；
- 添加或更新筛选行为测试；
- 更新游戏列表页面，引入筛选 UI。

此外，合并前测试必须全部通过。

1. 在当前对话中继续，或选择 **New Chat** 开始新对话。
2. 选择 **Add Context**、**Instructions** 和 **ui**。

   ![显示选择 UI 说明文件示例的截图](../../../_images/ex3-select-instructions-file.png)

3. 确认已从智能体下拉菜单中选择 **Agent**。
4. 确认仍选择 **Claude Sonnet 4.5**。
5. 使用以下提示，请 Copilot 根据待办事项中的相关 issue 实现功能：

   ```plaintext
   Please update the site to include filtering by publisher and category based on the requirements from the related GitHub issue in the backlog. A publishers helper already exists from the previous exercise, so preserve and refine that work as needed while completing the remaining data-layer, UI, and tests. Ensure all tests are passing before completion. The server is already running, so you do not need to start it up.
   ```

6. Copilot 开始探索项目、定位相关文件并修改代码、运行测试。

   ![显示 Copilot 正在探索项目文件的截图](../../../_images/ex3-agent-mode-explores.png)

> [!NOTE]
> Copilot 会探索项目、修改文件并运行测试。复杂度较高时可能需要几分钟。编辑器中可能出现 **Keep** 和 **Undo** 按钮；完成后可选择保留或撤销全部更改，无需在工作进行时逐项选择。

7. 当 Copilot 提示运行测试时，选择 **Continue**。
8. 测试过程中可能出现失败；Copilot 会在代码生成和测试之间迭代，直至发现的错误全部解决。
9. 浏览生成的代码，检查潜意在问题。

> [!CAUTION]
> 始终必须审查 Copilot 或其他 AI 工具生成的代码。

10. 返回正在运行的网站浏览器，探索新的筛选功能。
11. 确认功能正常并审查代码后，在 Copilot Chat 窗口中选择 **Keep**。

## 总结和后续步骤

恭喜！本练习展示了如何使用 GitHub Copilot 智能体模式为 Tailspin Toys 网站添加新功能：

- 智能体模式可跨 UI 和数据层实现新功能；
- 可探索项目、识别相关文件并协调更改；
- 合并前应审查其生成的更改和测试。

接下来，[使用 Playwright MCP 服务器测试功能][next-lesson]并创建拉取请求。

### 奖励练习：实现分页

随着游戏数量增加，将需要启用分页。运用本练习所学技能，提示 Copilot 更新站点以实现分页，并考虑页面大小是否由用户选择或固定设置。

## 资源

- [Copilot ask、edit 和 agent 模式：作用与适用场景][choose-mode]
- [VS Code 中的 Agent mode][vs-code-agent-mode]

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-mcp/
[choose-mode]: https://github.blog/ai-and-ml/github-copilot/copilot-ask-edit-and-agent-modes-what-they-do-and-when-to-use-them/
[vs-code-agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
