---
title: "练习 4 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[自定义智能体][custom-agents-concept]允许你为开发工作流中的特定任务或领域创建专用 AI 助手。通过在存储库的 `.github/agents` 文件夹中定义 Markdown 文件，可以为 Copilot 提供专注的说明、最佳实践、编码模式和领域知识，使其更有效地执行特定类型的工作。

自定义智能体由项目的 `.github/agents` 文件夹中的 Markdown 文件定义，也可在全局 `~/.copilot/agents` 中定义。每个文件包含至少具有 `name` 和 `description` 字段的 YAML frontmatter，随后是定义智能体行为、专长和说明的 Markdown 提示。

### 自定义智能体与智能体技能的区别

自定义智能体和[智能体技能][agent-skills-concept]在逻辑上有所重叠，两者主要通过 Markdown 文件告诉 AI 如何执行操作。最简洁的区分方式是：**自定义智能体**是执行者，**技能**是工具。

自定义智能体拥有独立的上下文窗口，并可在工作中编排技能乃至其他智能体。本实验中，无障碍性自定义智能体会根据无障碍性准则审查并更新站点。

> [!NOTE]
> 编写自定义智能体没有唯一的“正确”方式；与使用 AI 的任何场景一样，需要测试并迭代，以找到适合环境和场景的方案。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

## 场景

Tailspin Toys 致力于确保众筹平台对所有用户均可访问。设计团队希望实现可开关的高对比度模式。

在本练习中，你将：

- 审查现有无障碍性自定义智能体；
- 在 Copilot Chat 中使用该智能体实现高对比度模式。

## 审查无障碍性自定义智能体

1. 返回 codespace，打开终端，并从 `main` 创建无障碍性工作分支：

   ```bash
   git checkout main
   git pull
   git checkout -b accessibility-vscode
   ```

2. 打开 `.github/agents/accessibility.md`。
3. 留意其中必需的 `name` 和 `description` frontmatter 字段。

> [!CAUTION]
> 自定义智能体的 `name` 和 `description` frontmatter 是必需的。

4. 浏览后续部分：
   - 为无障碍性网站生成代码时的核心职责；
   - 无障碍性最佳实践；
   - HTML、CSS 和 JavaScript 示例；
   - 常见陷阱和错误。

## 在 Copilot Chat 中使用自定义智能体

VS Code 会在 Copilot Chat 视图底部的智能体下拉菜单中显示 `.github/agents` 中定义的所有自定义智能体。

> [!TIP]
> **打开 Copilot Chat**
>
> 返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始干净的新对话。

1. 在 Chat 视图的智能体下拉菜单中选择 **Agent**。
2. 在聊天视图底部选择智能体下拉菜单（默认显示 **default**）。
3. 从可用智能体列表中选择 **Accessibility agent**。
4. 向无障碍性智能体发送以下提示：

   ```plaintext
   Add a high-contrast mode to the site. There should be a toggle for high contrast which the user can set, and the setting should persist across page reloads using local storage on the browser.
   ```

5. Copilot Chat 会探索代码库、提出更改并应用编辑。
6. 编辑落地后，**Files changed** 指示器会更新，以显示智能体修改的工作集。

> [!NOTE]
> 此过程可能需要几分钟。Copilot 会编辑现有文件，并根据需要修改 Astro 组件、CSS 和测试。

## 总结和后续步骤

本课介绍了 GitHub Copilot 中用于特定任务和领域的自定义智能体。通过自定义智能体，可将团队的专长和标准编码为可复用资源。

接下来，你将[监控并引导智能体的工作][next-lesson]，审查实时更改，并为同一会话添加浅色模式切换。

## 资源

- [关于自定义智能体][custom-agents]
- [在 IDE 中创建自定义智能体][creating-custom-agents-ide]
- [VS Code 中的自定义智能体][custom-agents-vscode]
- [自定义智能体配置][custom-agents-config]
- [awesome-copilot 中的自定义智能体][awesome-copilot-agents]

[previous-lesson]: ../3-mcp/
[next-lesson]: ../5-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[creating-custom-agents-ide]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents-in-your-ide
[custom-agents-vscode]: https://code.visualstudio.com/docs/copilot/customization/custom-agents
[custom-agents-config]: https://docs.github.com/copilot/reference/custom-agents-configuration
[awesome-copilot-agents]: https://github.com/github/awesome-copilot/tree/main/agents
