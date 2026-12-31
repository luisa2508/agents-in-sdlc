---
title: "第 9课 - GitHub Copilot CLI 中的斜杠命令"
description: "探索用于管理上下文、选择模型、共享会话以及可选云委派的斜杠命令。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

与优秀的 CLI 工具一样，GitHub Copilot CLI 提供了许多斜杠命令来进行交互。这些命令可公开高级功能、内部信息和其他配置选项。你已使用过 `/diff`、`/mcp`、`/skills`、`/agent` 和 `/pr`，下面再探索几个实用命令。

在本课中，你将：

- 使用 `/context` 和 `/compact`了解 Copilot 如何管理对话上下文；
- 使用 `/model`查看可用模型；
- 了解 `/share`如何导出或共享会话；
- 探索用于并行工作、工作树和委派给云智能体的可选命令。

## 场景

核心 CLI 工作流已完成。现在来看上下文管理、切换模型、共享会话以及可选委派等其他能力。

## 管理 Copilot CLI 上下文

处理大型或复杂任务时，可能会达到模型的最大上下文窗口。Copilot CLI 会在必要时自动压缩对话，也可通过斜杠命令自行检查或压缩。

1. 返回 Codespace，如未打开 Copilot CLI，请从存储库根目录启动。
2. 输入：

   ```plaintext
   /context
   ```

3. 留意模型、当前令牌使用量，以及上下文如何划分为系统说明、工具、消息和剩余空间。
4. 压缩对话：

   ```plaintext
   /compact
   ```

5. 再次输入 `/context`并比较结果。如果对话本就较短，变化可能不明显。

> [!NOTE]
> 上下文窗口填满时，Copilot CLI 会自动压缩。希望自行选择时机时使用 `/compact`。切换到无关任务并希望重新开始时，使用 `/clear`或 `/new`。

## 选择模型

不同模型各有优势，开发人员也有不同偏好。Copilot CLI 可列出并选择要使用的模型。

1. 输入：

   ```plaintext
   /model
   ```

2. 浏览可用模型及使用信息。
3. 保持当前模型、选择其他模型或按 <kbd>Esc</kbd>关闭列表。

## 共享会话

团队协作和分享经验有助于每个人更好地使用 AI 工具。`/share`可以将会话导出为 Markdown 或 HTML 文件、创建可共享链接或发布 GitHub gist。

1. 输入 `/help`并查看当前安装版本的 `/share`选项。
2. 如需共享会话，请选择适合的目标，例如使用 `/share file`导出本地 Markdown。
3. 发布或发送给他人前审查导出的内容。会话导出可能包含提示、回复和项目细节。

发布链接或 gist 属于可选操作。不要共享团队不打算公开的存储库或对话内容。

## 可选：扩展或委派

核心研讨会已完成。Copilot CLI 还提供适用于大型任务的命令：

- `/fleet`可将独立子任务分配给多个 subagent并行执行；
- `/worktree`可为其他任务创建隔离的 Git worktree；
- `/delegate`可将任务发送给异步工作的 Copilot 云智能体，它可能创建拉取请求。

这些命令属于可选操作，因为它们可能创建额外 worktree 或远程工作。尝试前请先开始一个范围明确的新任务，并通过正常工作流审查结果。若希望深入了解异步智能体工作，可继续学习[云智能体研讨会][cloud-workshop]。

## 总结和后续步骤

通过 Copilot CLI 的斜杠命令，你可以配置工具、共享会话并了解内部运行情况。本课中你：

- 使用 `/context`和 `/compact`了解上下文管理；
- 使用 `/model`探索可用模型；
- 了解 `/share`如何导出或共享会话；
- 探索并行工作、工作树和云委派的可选命令。

还可探索更多 Copilot CLI 功能！现在，通过[回顾所学内容][next-lesson]结束本研讨会。

## 资源

- [Copilot CLI 命令参考][cli-reference]
- [Copilot CLI 上下文管理][context-management]
- [关于 Copilot 云智能体][about-cloud-agent]

[previous-lesson]: ../8-create-pull-request/
[next-lesson]: ../10-review/
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[context-management]: https://docs.github.com/copilot/concepts/agents/copilot-cli/context-management
[about-cloud-agent]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-workshop]: ../../cloud/
