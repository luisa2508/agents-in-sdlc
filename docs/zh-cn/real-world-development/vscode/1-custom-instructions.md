---
title: "练习 1 - 自定义说明（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置要求][previous-lesson] · [下一课：智能体模式 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或者存在 Copilot 应该了解的背景信息，就需要确保这些上下文可用。[说明文件][instruction-files] 可用于提供代码生成方面的指导。

在本练习中，你将：

- 了解项目专属上下文、编码准则和文档标准如何通过存储库自定义说明及按路径限定范围的说明文件传递给 Copilot；
- 在现有说明生效时生成筛选功能的第一块数据切片（publisher helper）；
- 在 `.github/copilot-instructions.md` 中添加新的全存储库标准；
- 重新运行相同提示，观察生成代码采用新标准；
- 提交说明更新和筛选切片，以便 Copilot 在下一练习中使用更新后的指导。

> [!CAUTION]
> 生成的代码可能与既定标准存在差异。Copilot 具有概率性。本练习的重点是观察更新说明后行为变化的趋势，而不是逐字符匹配输出。

## 说明文件

### 场景

Tailspin Toys 制定了一套开发实践准则和要求，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应通过 TSDoc 文档注释为代码添加文档。
- 应在每个文件顶部添加说明文件用途的注释块。

通过说明文件，可以确保 Copilot 获得所需信息，从而符合这些实践要求。

### 自定义说明

自定义说明可用于向 Copilot 提供上下文和偏好，帮助其理解你的编码风格和需求。你可以指定首选编码约定、库，以及希望在代码中包含的注释类型。既可以为整个存储库创建说明，也可以为特定文件类型创建说明，以提供任务级上下文。

说明文件分为两类：

- `.github/copilot-instructions.md`：针对存储库**每个**请求发送给 Copilot 的单个说明文件。该文件应包含项目级信息，例如技术栈、项目概览、最佳实践和其他全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建，例如 TypeScript、Astro、UI 组件或单元测试。

> [!NOTE]
> 在 IDE 中工作时，说明文件仅用于 Copilot Chat 的代码生成，不用于代码补全或下一次编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级说明以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。

### 管理说明文件的最佳实践

- 将 `copilot-instructions.md` 聚焦于项目级指导，例如项目用途、项目结构和全局编码标准。
- 使用 `*.instructions.md` 为特定文件类型或任务提供具体说明。
- 使用自然语言，保持指导清晰，并提供代码应当和不应当采用何种形式的示例。

> [!TIP]
> 使用 GitHub Copilot 的每个项目都应具备完整的说明文件集合。本项目包含 [UI 更新][ui-instructions]和 [Astro][astro-instructions]等任务的说明。
>
> Copilot 也可以帮助生成说明文件。需要起点时，可参考 [awesome-copilot][awesome-copilot]。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization

## 探索本项目中的自定义说明文件

花一点时间阅读此存储库附带的说明文件：其中包含一个核心 `copilot-instructions.md` 和一组用于各类任务的 `*.instructions.md` 文件。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，留意对项目的简要说明，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。
3. 打开 `.github/instructions` 文件夹并浏览其中针对 Astro、Drizzle、测试等内容的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`，留意顶部的 `applyTo` 字段及其相对于存储库根目录的 glob。
5. 最后打开 `.github/instructions/drizzle.instructions.md`，留意其中链接到的其他说明文件和项目文件。

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 尚未要求代码内文档。接下来的步骤会添加 TSDoc 文档注释和文件注释头规则。

## 为变更创建分支

1. 返回上一练习中的 codespace。
2. 使用以下快捷键打开新终端：<kbd>Control</kbd>+<kbd>`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）。
3. 创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions
   ```

## 在更新说明之前使用 Copilot Chat

> [!TIP]
> **打开 Copilot Chat**
>
> 返回 codespace，打开 Copilot Chat 面板，并选择 **New Chat** 开始干净的新对话。后续步骤会说明模式和模型选择。

1. 关闭上一练习中打开的编辑器标签页。
2. 打开 `src/lib/publishers.ts`，让 Copilot 知道 helper 应位于何处。
3. 在 Chat 视图的智能体下拉菜单中选择 **Agent**。

   ![显示 Chat 视图中的智能体选择器的截图](../../../_images/shared-chat-mode-selector.png)

4. 发送以下提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot 会探索项目并应用代码更新，可能涉及 helper 文件及其测试。
6. 留意生成的 helper 是否缺少 TSDoc 文档注释和文件级注释头。

> [!CAUTION]
> Copilot 具有概率性，即使未明确要求，也可能添加文档注释。如果发生这种情况，仍可以观察更新说明后的一致性改善。

## 添加新的存储库标准

重新打开 `.github/copilot-instructions.md`，找到 **Code formatting requirements** 部分（应位于第 27 行附近）。在现有标准下方添加以下 Markdown 行：

```markdown
- Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
- Before imports or any code, add a comment block to the file that explains its purpose.
```

保存 `copilot-instructions.md`。

## 重新运行提示并观察变化

1. 返回 Copilot Chat 并选择 **New Chat** 清除对话。
2. 再次打开 `src/lib/publishers.ts`。
3. 发送与之前相同的提示：

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 观察生成文件是否以类似注释块开头：

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 观察生成函数是否包含类似的 TSDoc 注释：

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

## 提交说明并推送分支

1. 按 <kbd>Control</kbd>+<kbd>\`</kbd>（Mac）或 <kbd>Ctrl</kbd>+<kbd>\`</kbd>（Windows/Linux）打开新终端。
2. 使用 `git status` 确认说明更新和 helper 更改。
3. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. 推送分支：

   ```bash
   git push -u origin custom-instructions
   ```

## 创建并合并拉取请求

分支推送后，创建拉取请求并将其关联到待办事项中的说明更新 issue。你也可以让 Copilot 完成：

1. 打开 Copilot Chat，并确保已选择 **Agent**。
2. 请 Copilot 查找与说明文件更新相关的 issue，并从当前分支创建 PR：

   ```plaintext
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

3. 需要执行 GitHub 操作时，审查命令并选择 **Allow**。
4. PR 创建后，请 Copilot 合并 PR，并让本地分支返回 `main`：

   ```plaintext
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

## 总结和后续步骤

你已经了解 Copilot 如何从说明文件获取上下文，并使用 VS Code 中的 Copilot Chat：

- 发送代码生成提示并观察现有说明下的结果；
- 添加新的全存储库标准；
- 重新运行提示并观察生成代码；
- 提交说明更新和 helper 基础，以便下一练习继续使用。

接下来将在[智能体模式][next-lesson]中应用这些说明。

## 资源

- [用于 GitHub Copilot 自定义的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [GitHub Copilot 的个人自定义说明][personal-instructions]
- [Awesome Copilot——说明文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
