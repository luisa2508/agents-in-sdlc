---
title: "练习 3 - 使用 Playwright MCP 服务器测试功能"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：智能体模式][previous-lesson] · [下一课：自定义智能体 →][next-lesson]

你刚使用智能体模式构建了筛选功能。打开拉取请求前，应确认它能在浏览器中正常工作。你不必亲自逐页操作，只需连接 **Playwright MCP 服务器**，让 Copilot 使用真实浏览器测试该功能，然后发布分支并创建 PR。

在本练习中，你将：

- 了解 Model Context Protocol（MCP）以及 MCP 服务器如何通过新工具扩展 Copilot；
- 在工作区中添加 Playwright MCP 服务器；
- 请 Copilot 使用它在浏览器中手动测试筛选功能；
- 发布分支并为筛选工作创建拉取请求。

## 什么是 Model Context Protocol（MCP）？

当智能体能够超越编辑器范围时，智能体模式会更加强大。Model Context Protocol（MCP）正是 Copilot 实现这一点的方式，它为智能体提供了一种与外部工具和服务通信的标准方法。

![显示智能体模式内部工作方式及其如何与上下文、LLM 和工具交互的图表，包括 MCP 服务器和 VS Code 扩展提供的工具](../../../_images/ex1-mcp-diagram.png)

[Model Context Protocol（MCP）](https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/) 为 AI 智能体提供与外部工具和服务通信的方式。通过 MCP，AI 智能体可实时与外部工具和服务通信，使用资源获取最新信息，并使用工具代为执行操作。

这些工具和资源通过 MCP 服务器访问；MCP 服务器充当 AI 智能体与外部工具和服务之间的桥梁。它负责管理智能体与外部工具（例如现有 API 或 NPM 包等本地工具）之间的通信。

常见 MCP 服务器包括：

- **[GitHub MCP Server](https://github.com/github/github-mcp-server)**：提供一组用于管理 GitHub 存储库的 API，可执行创建存储库、更新存储库以及管理 issue 和拉取请求等操作。
- **[Playwright MCP Server](https://github.com/microsoft/playwright-mcp)**：使用 Playwright 提供浏览器自动化功能，可导航网页、填写表单和选择按钮。

GitHub 提供 [MCP registry](https://github.com/mcp)，用于帮助发现并参与 MCP 生态系统。

> [!CAUTION]
> 关于安全性，应像对待项目中的其他依赖项一样对待 MCP 服务器。使用前请仔细审查源代码、验证发布者，并考虑安全影响。只使用可信服务器，并谨慎授予对敏感资源或操作的访问权限。

## 查看 MCP 配置

`.vscode/mcp.json` 文件配置了此 VS Code 工作区可用的 MCP 服务器。

1. 在 codespace 中打开 `.vscode/mcp.json`。
2. 你应看到已配置的 `github` 服务器：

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

项目模板已包含此 `github` 条目，因此 Copilot 能读取上一练习中的待办事项。它使用 [remote GitHub MCP server][remote-github-mcp-server]，无需本地安装；VS Code 会通过 HTTP 连接，并在 Copilot 首次使用工具时提示使用 GitHub 身份验证。

## 添加 Playwright MCP 服务器

现在添加第二个服务器。[Playwright MCP server][playwright-mcp-server] 可为 Copilot 提供可控制的浏览器，正好可用于测试功能。

1. 在 `.vscode/mcp.json` 中的 `github` 条目旁添加 `playwright` 条目：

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

2. 保存文件。

与远程 `github` 服务器不同，`playwright` 是**本地**服务器：VS Code 会通过运行 `npx @playwright/mcp@latest` 在你的机器上启动它。`--headless` 标志会让 Playwright 在没有可见窗口的情况下运行浏览器；由于 codespace 没有桌面显示，因此需要此设置。

> [!NOTE]
> Tailspin Toys 项目已使用 Playwright 进行端到端测试，因此所需浏览器通常已安装。如果 Copilot 报告缺少浏览器，请让它运行 `npx playwright install chromium`，然后重试。

## 启动并信任服务器

VS Code 会按需启动 MCP 服务器。首次需要服务器工具时，VS Code 会启动服务器并询问你是否信任它。

1. 在 `.vscode/mcp.json` 中的 `playwright` 条目上方选择 **Start**，立即启动服务器并确认配置正确。
2. 如果 VS Code 要求确认是否信任服务器，请审查配置并选择信任，以便服务器启动。

## 测试筛选功能

[Playwright MCP server][playwright-mcp-server] 可为 Copilot 提供真实浏览器。智能体可以打开页面、导航、应用筛选并读取结果，而无需你逐步在应用中操作。

在服务器连接且应用运行时，请 Copilot 运行筛选功能：

```text
Using the Playwright MCP server, open a browser to the running app at http://localhost:4321 and verify the new game filtering feature:

1. Go to the games page and note how many games are listed.
2. Apply a category filter and confirm the list updates to only show games in that category.
3. Clear it, then apply a publisher filter and confirm the list updates to that publisher.
4. Combine a category and a publisher filter and confirm the results respect both.

Report what you observe at each step, and call out anything that does not behave as expected.
```

Copilot 会通过 Playwright MCP 服务器启动浏览器，逐步执行操作并报告发现。对照 issue 中的验收标准审查摘要；如果有异常，请发送后续问题或要求修复代码，再创建拉取请求。

> [!NOTE]
> 测试时应用必须运行在 `http://localhost:4321`。如果已停止开发服务器，请先重新启动，然后发送提示。

[playwright-mcp-server]: https://github.com/microsoft/playwright-mcp

## 发布分支并创建拉取请求

确认功能正常后，即可创建拉取请求供团队审查。首先发布 `filtering-vscode` 分支。

1. 在 codespace 中打开 **Source Control** 面板并审查 Copilot 的更改。
2. 选择 **+** 图标暂存更改。
3. 使用 **Sparkle** 按钮生成提交消息。
4. 选择 **Publish** 将分支推送到存储库。

## 创建拉取请求

打开 Copilot Chat，选择 **New Chat**，确保智能体下拉菜单中选择了 **Agent**。请 Copilot 创建 PR：

```plaintext
Find the issue in the repo related to filtering by category and publisher. Create a new pull request for the current branch, and associate it with the correct issue.
```

首次使用 GitHub 工具时可能需要身份验证。随后审查 Copilot 创建的拉取请求，但暂时不要合并。

## 总结和后续步骤

恭喜！本练习中你：

- 了解了 MCP 及 MCP 服务器如何通过新工具扩展 Copilot；
- 添加了 Playwright MCP 服务器；
- 在交付前使用真实浏览器手动测试筛选功能；
- 发布分支并为筛选工作创建了拉取请求。

接下来，[创建自定义智能体][next-lesson]，简化无障碍性审查等专注任务。

## 资源

- [什么是 MCP，为什么备受关注？][mcp-blog-post]
- [Microsoft Playwright MCP Server][playwright-mcp-server]
- [GitHub MCP Server][github-mcp-server]
- [GitHub MCP Registry][mcp-registry]
- [VS Code 中的 MCP 服务器][vscode-mcp-config]

[previous-lesson]: ../2-agent-mode/
[next-lesson]: ../4-custom-agents/
[mcp-blog-post]: https://github.blog/ai-and-ml/llms/what-the-heck-is-mcp-and-why-is-everyone-talking-about-it/
[github-mcp-server]: https://github.com/github/github-mcp-server
[mcp-registry]: https://github.com/mcp
[remote-github-mcp-server]: https://github.blog/changelog/2025-06-12-remote-github-mcp-server-is-now-available-in-public-preview/
[vscode-mcp-config]: https://code.visualstudio.com/docs/agents/reference/mcp-configuration
