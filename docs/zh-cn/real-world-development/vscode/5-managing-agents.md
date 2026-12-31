---
title: "练习 5 - 监控和管理智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← 上一课：自定义智能体][previous-lesson] |
|:--|

在 GitHub Copilot 智能体模式中，Copilot 会自主探索代码库、提出更改、编辑文件并运行命令。由于工作实时在本机进行，VS Code 中的 Copilot Chat 会逐步显示每次工具调用和文件编辑。你可以在编辑器中审查每个差异、接受或拒绝单个更改，并通过后续提示引导对话以完善工作。

在本练习中，你将：

- 实时监控无障碍性智能体的工作；
- 审查并接受提议的文件编辑；
- 在会话进行中引导智能体在高对比度模式旁添加浅色模式切换。

## 场景

你在[练习 4][previous-lesson]中使用的无障碍性自定义智能体正在实现高对比度模式。工作进行期间，设计团队提出了额外要求：希望为不喜欢默认深色主题的用户提供浅色模式切换。无需重新开始对话，可继续引导现有会话扩展工作。

## 监控 Copilot 的进度

Copilot Chat 会显示智能体执行的每一步，包括读取的文件、运行的命令和提议的编辑。

1. 返回练习 4 中的 Copilot Chat 视图。
2. 智能体工作时，滚动聊天记录查看每次工具调用。
3. 智能体提议文件编辑时，差异会内联显示：
   - 选择 **Keep** 接受更改。
   - 选择 **Undo** 撤销更改，让智能体重新尝试。
4. 在聊天顶部打开 **Files changed** 指示器，查看本次会话修改的完整工作集。

> [!NOTE]
> 如果工具调用需要权限（例如运行终端命令），智能体会暂停并显示 **Allow** 提示。只批准你认可的命令。

5. 等待智能体完成高对比度模式实现，并查看总结其更改的最终消息。

## 引导智能体添加浅色模式

高对比度模式就绪后，在同一对话中添加浅色模式切换。由于继续使用同一聊天会话，智能体会保留此前的上下文，包括修改的组件、使用的样式方式和 local-storage 模式。

1. 在 Copilot Chat 输入框中发送以下后续提示：

   ```plaintext
   Nice work! Now add a light-mode toggle alongside the high-contrast toggle. Light mode should follow the same pattern — persist via local storage and be accessible from the same area of the UI. The user should be able to enable high-contrast and light mode independently.
   ```

2. 智能体会从当前状态继续，探索已完成的更改并提议浅色模式改动。
3. 审查每个新编辑；可对每个差异选择 **Keep** 或 **Undo**。
4. 如果智能体朝不希望的方向修改，可使用聊天输入框旁的 **Stop** 按钮停止，然后发送澄清提示。

> [!TIP]
> 引导进行中的会话比重新开始更快。可使用后续提示请求调整、纠正方向或扩展范围，例如要求使用 CSS 变量、不要重复选择器，或将浅色模式集成到现有设置面板。

## 审查工作集

提交前快速检查智能体修改的全部内容。

1. 在 VS Code 中打开 **Source Control** 视图。
2. 审查完整的更改文件列表，确认包含 Astro 组件、样式和相关测试。
3. 打开部分修改文件并逐项检查差异；确认已采用自定义智能体的无障碍性模式，包括 ARIA 属性、键盘导航、语义化 HTML 和 local-storage 持久化。
4. 满意后，在 Source Control 面板暂存并提交更改；将在[下一课][next-lesson]发布。

## 总结和后续步骤

你使用 Copilot Chat 智能体模式监控并引导进行中的会话：审查每个文件编辑、接受或拒绝更改，并通过后续提示扩展工作而不丢失上下文。

本课中你了解了：

- 实时监控智能体工作；
- 接受或拒绝单个文件编辑；
- 使用后续提示在会话中途引导智能体。

在[下一课][next-lesson]中，你将把无障碍性工作发布为拉取请求，并审查本地自定义智能体在实验中产生的更改。

## 资源

- [VS Code 中的 Copilot Chat][copilot-chat-vscode]
- [使用智能体模式][agent-mode]

---

| [← 上一课：自定义智能体][previous-lesson] | [下一课：迭代 Copilot 的工作 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../4-custom-agents/
[next-lesson]: ../6-iterating/
[copilot-chat-vscode]: https://code.visualstudio.com/docs/copilot/chat/copilot-chat
[agent-mode]: https://code.visualstudio.com/docs/copilot/chat/chat-agent-mode
