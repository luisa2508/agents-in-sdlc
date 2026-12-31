---
title: "练习 4 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

在前几项练习中，你已请 Copilot 云智能体执行三项改善用户体验和添加功能的任务。虽然云智能体为异步自治工作而设计，但监控任务仍然非常重要。

GitHub.com 上的[智能体页面][agents-page]等工具可用于管理分配给云智能体的任务。在此任务控制中心，你可以查看所有具有未合并拉取请求的智能体任务、研究已执行的操作，甚至引导进行中的会话。

在本课中，你将：

- 浏览智能体页面以监控云智能体任务；
- 引导进行中的会话以请求其他功能。

## 场景

分配智能体创建高对比度模式后，团队认为同时添加浅色模式会很有帮助。由于现有工作已涉及更新站点样式和切换功能，纳入浅色模式是合乎逻辑的。你将引导智能体同时添加浅色模式和高对比度模式。

## 审查 Copilot 云智能体任务

1. 导航到 [Copilot 智能体页面](https://github.com/copilot/agents)。
2. 留意主面板和左侧面板中的任务列表，其中应包括：
   - 更新代码库文档；
   - 生成用于修改游戏的 API；
   - 为网站添加高对比度模式。
3. 选择一个正在运行的任务，审查 Copilot 已执行的操作，例如：
   - 从存储库检出代码；
   - 创建 Copilot 工作环境；
   - 设置 MCP 服务器；
   - 执行完成任务所需的步骤。

> [!NOTE]
> 列出的具体步骤取决于 Copilot 工作状态和采用的方法。

4. 留意右侧显示的拉取请求（PR）面板，可在其中查看 PR 和已更改文件。

## 引导云智能体

既然已经看到活动任务，现在请 Copilot 在实现高对比度模式时同步添加浅色模式切换。

1. 选择与添加高对比度模式相关的会话；标题可能因 Copilot 使用的名称或工作状态而异。

   ![任务控制中心中的无障碍性会话](../../../_images/ex6-accessibility-session.png)

2. 等待会话显示已完成设置并开始工作。
3. 在 **Steer active session while Copilot is working** 对话框中发送：

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![智能体页面中突出显示引导对话框的截图](../../../_images/ex6-steer-cloud-agent-task.png)

4. 按 <kbd>Enter</kbd>发送提示。
5. 留意 Copilot 如何确认并将该请求纳入工作流程。

## 让 Copilot 完成工作

Copilot 会继续处理更新后的任务，并将新请求纳入工作流程。此过程可能需要几分钟。

## 总结和后续步骤

本课介绍了 Copilot 智能体页面，即监控和引导 GitHub Copilot 云智能体任务的任务控制中心。你可以跟踪活动和已完成任务、审查工作并重定向进行中的任务。

接下来，[迭代审查 Copilot 创建的拉取请求][next-lesson]。

## 资源

- [Copilot 智能体页面][agents-page]
- [关于自定义智能体][custom-agents]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
