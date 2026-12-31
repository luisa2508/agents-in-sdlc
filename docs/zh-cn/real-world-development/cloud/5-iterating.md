---
title: "练习 5：迭代 GitHub Copilot 的工作"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

## 审查工作

在本实验中，你已使用 GitHub Copilot 完成多项改善用户体验和添加功能的任务，包括添加代码文档、构建相关游戏功能，以及实现高对比度和浅色模式切换。现在审查代码更改，并在必要时向 Copilot 提供反馈。

> [!NOTE]
> 软件设计和 DevOps 的基本原则不会因生成式 AI 而改变。始终应审查生成的代码并遵循正常的 DevOps 流程。

## 安全与 Copilot 云智能体

由于云智能体异步且无需监督地执行任务，因此会施加安全限制：

- Copilot 对存储库仅具有读取权限，只能向其使用的分支写入。
- 云智能体在 GitHub Actions 中运行，并创建独立的临时环境。
- GitHub Actions 工作流运行前需要人工批准。
- 默认情况下，[对外部资源的访问受到限制][agent-firewall]，包括 MCP 服务器。

## 审查生成的文档

1. 返回 github.com 上的存储库。
2. 在 **Pull Requests** 中打开 Copilot 创建的文档拉取请求。
3. 如果 PR 标记为 **[WIP]**，等待 Copilot 完成。
4. 打开 **Files changed**，审查新建的 TSDoc 注释、TypeScript 约定和文件注释头。
5. 在 **Conversation** 中，如果工作流正在等待批准，选择 **Approve and run workflows**。

> [!NOTE]
> 防火墙可能阻止 Copilot 访问外部资源；这是预期行为。如需调整，可[配置或禁用云智能体防火墙][agent-firewall]。

## 请求 Copilot 修改

可在 PR 评论中使用 `@copilot` 标签或内联评论请求调整，例如：

- 在每个代码文件顶部添加简要说明。
- 为 TypeScript 和 Astro 文件添加 TSDoc 注释。
- 创建描述 Astro 应用结构的 README。

选择 **View Session** 可查看 Copilot 如何响应并创建新提交。满意后，将 PR 从草稿状态转换为可审查状态并合并到 `main`。

## 审查相关游戏功能

1. 返回存储库并打开与“在游戏详情页显示相关游戏”相关的 PR。
2. 审查 **Files changed**。
3. 根据需要批准工作流并运行检查。
4. 如需手动测试，可获取并切换到 Copilot 创建的分支：

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

可继续在 PR 评论中请 Copilot 调整相关游戏数量或补充注释。

## 审查无障碍性功能

最后审查自定义无障碍性智能体实现的高对比度模式和浅色模式：

1. 打开相应 PR 并审查 **Files changed**。
2. 特别检查：
   - 模式切换 UI；
   - 使用 local storage 持久化用户偏好；
   - 高对比度和浅色模式的 CSS；
   - ARIA 属性、键盘导航等无障碍性属性；
   - 模式切换逻辑。
3. 审查并批准所需工作流。

如果发现无障碍性问题，可在评论中使用 `@copilot` 请求改进。

## 可选练习：继续委派

使用真实待办事项构建委派习惯，例如：

- 在游戏详情页创建支持者兴趣表单；
- 在游戏列表页实现分页；
- 为数据访问 helper 添加输入验证和错误处理。

## 总结

你已完成云智能体练习。在这些课程中，你：

- 检查了存储库附带的自定义说明；
- 将 issue 分配给 Copilot 云智能体；
- 创建并使用无障碍性自定义智能体；
- 使用 Copilot 智能体页面监控并引导会话；
- 审查并迭代云智能体的拉取请求。

## 审查和后续步骤

你已完成 Cloud agent 练习。其他练习可补充本次内容：

- [VS Code 练习](../../vscode/)：直接在 IDE 中探索 Copilot Chat 智能体模式和 MCP 集成；
- [CLI 练习](../../cli/)：使用 Plan 和 Autopilot、智能体技能、自定义 QA 智能体、Playwright MCP 和 Agent Merge 完成经审查的更改。

在自己的存储库中可尝试：

- 将重构或测试覆盖率 issue 分配给云智能体；
- 为其他领域创建自定义智能体；
- 为其他技术栈设置 `copilot-setup-steps.yml`。

## 资源

- [GitHub Copilot][github-copilot]
- [关于 Copilot 智能体][copilot-agents]
- [将 GitHub issue 分配给 Copilot][assign-issue]
- [Copilot 云智能体设置工作流最佳实践][cloud-agent-best-practices]
- [配置 Copilot 云智能体防火墙][agent-firewall]

---

| [← 上一课：管理智能体][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/
