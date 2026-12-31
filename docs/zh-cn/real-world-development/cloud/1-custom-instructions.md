---
title: "练习 1 - 自定义说明（云智能体）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 上一课：前置要求][previous-lesson] · [下一课：Copilot 云智能体 →][next-lesson]

使用生成式 AI 时，上下文至关重要。如果任务需要按特定方式完成，或者存在 Copilot 应该了解的背景信息，就需要确保这些上下文可用。[说明文件][instruction-files] 可用于提供这类指导，让 Copilot 不仅理解想要完成的操作，还理解应当如何完成。

在本练习中，你将：

- 了解项目专属上下文、编码准则和文档标准如何通过存储库自定义说明及按路径限定范围的说明文件传递给 Copilot；
- 在 `.github/copilot-instructions.md` 中添加一项新的全存储库标准。

> [!NOTE]
> 与 VS Code 和 CLI 练习不同，本练习不会运行“修改前后”的对比提示；Copilot 云智能体异步处理 GitHub issue，因此难以实时并排展示效果。稍后审查云智能体生成的拉取请求时，你将看到说明文件所产生的影响。

## 说明文件

### 场景

优秀的开发团队通常会制定一套开发实践准则和要求。Tailspin Toys 也不例外，包括：

- 数据层始终需要单元测试。
- UI 应采用深色模式并具有现代感。
- 应通过 TSDoc 文档注释为代码添加文档。
- 应在每个文件顶部添加注释块，说明文件用途。

通过说明文件，可以确保 Copilot 获得正确的信息，并按照这些实践要求完成任务。

### 自定义说明

自定义说明可用于向 Copilot 提供上下文和偏好，帮助其理解你的编码风格和需求。这是一项强大的功能，可以引导 Copilot 提供更相关的建议和代码片段。你可以指定首选编码约定、库以及希望在代码中包含的注释类型。既可以为整个存储库创建说明，也可以为特定文件类型创建说明，以提供任务级上下文。

说明文件分为两类：

- `.github/copilot-instructions.md`：针对存储库的**每个**请求发送给 Copilot 的单个说明文件。该文件应包含项目级信息，即发送给 Copilot 的大多数聊天或 CLI 请求都需要的上下文，例如所用技术栈、项目概览、最佳实践和其他全局指导。
- `.github/instructions/*.instructions.md`：可针对特定任务或文件类型创建。例如，可为特定语言（如 TypeScript 或 Astro）提供指导，也可用于创建 UI 组件或新增一组单元测试等任务。

> [!NOTE]
> 在 IDE 中工作时，说明文件仅用于 Copilot Chat 的代码生成，不用于代码补全或下一次编辑建议。
>
> Copilot Chat、Copilot CLI 和 Copilot 云智能体在生成代码时都会使用存储库级说明以及带有 `applyTo` frontmatter 的 `*.instructions.md` 文件。
>
> 此外，Copilot [还支持采用其他标准的说明文件][custom-instructions-support]，包括 `AGENTS.md` 和 `CLAUDE.md` 文件。

### 管理说明文件的最佳实践

关于说明文件创建方法的完整讨论超出了本研讨会的范围。不过，示例项目中的示例展示了一种具有代表性的做法。概括而言：

- 让 `copilot-instructions.md` 聚焦于项目级指导，例如项目用途、项目结构和全局编码标准。
- 使用 `*.instructions.md` 为文件类型（单元测试、Astro 组件、数据层）或特定任务提供具体说明。
- 使用自然语言，保持指导清晰，并提供代码应当和不应当采用何种形式的示例。

正如使用 AI 没有唯一的方式一样，创建说明文件也没有唯一的方法。通过不断试验，你会找到最适合项目的方式。

> [!TIP]
> 使用 GitHub Copilot 的每个项目都应具备完整的说明文件集合。在探索本项目中的说明文件时，你会看到许多任务类型的文件，包括 [UI 更新][ui-instructions]和 [Astro][astro-instructions]。
>
> Copilot 还可以帮助生成说明文件。不同界面公开此功能的方式有所不同（例如，在 VS Code 中选择 **Configure Chat → Generate Agent Instructions**，或在 Copilot CLI 中运行 `/init`）；对应练习会在适当位置说明。
>
> 需要模板或起点？可以探索 [awesome-copilot][awesome-copilot]，其中包含说明文件、自定义智能体和其他资源。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## 探索本项目中的自定义说明文件

花一点时间阅读此存储库附带的说明文件：其中包含一个核心 `copilot-instructions.md` 和一组用于各类任务的 `*.instructions.md` 文件。可在编辑器中打开这些文件，也可在 GitHub Web UI 中查看。

1. 打开 `.github/copilot-instructions.md`。
2. 浏览该文件，留意对项目的简要说明，以及 **Agent notes**、**Code standards**、**Scripts** 和 **Repository Structure** 等部分。在 **Code standards** 下，留意嵌套的 **GitHub Actions Workflows** 指导。这些指导适用于任何与 Copilot 的交互。
3. 打开 `.github/instructions` 文件夹并浏览。你会看到其中包含针对 Astro 文件、Drizzle 数据层、测试等内容的说明。
4. 打开 `.github/instructions/unit-tests.instructions.md`。留意顶部的 `applyTo` 字段；它设置一个相对于存储库根目录的 glob，用于确定说明适用于哪些文件。在此示例中，任何 TypeScript 测试文件（例如匹配 `**/*.test.ts` 的文件）都会匹配。
5. 留意其中针对为本项目创建单元测试的说明。
6. 最后，打开 `.github/instructions/drizzle.instructions.md` 并滚动到底部。留意其中链接到其他说明文件（如 `unit-tests.instructions.md`）以及存储库中的现有文件。这样可以将较大的说明集拆分为较小、可复用的文件，并指引 Copilot 在生成代码时参考示例。（这些路径相对于说明文件，而不是存储库根目录。）

> [!NOTE]
> `copilot-instructions.md` 中的 **Code formatting requirements** 部分记录了项目的编码标准，但尚未要求代码内文档。接下来的步骤会添加 TSDoc 文档注释和文件注释头规则。

## 添加新的存储库标准

接下来是本练习中唯一需要进行的编辑：添加一条项目级规则，要求文档以 TSDoc 文档注释和文件级注释头的形式编写到代码中。稍后云智能体处理你分配的 issue 时会读取该规则。

编辑前，请先设置分支（云智能体会从 issue 所指定的分支读取说明，但仍应整洁地提交你的编辑）：

1. 在 codespace 终端中创建并切换到新分支：

   ```bash
   git checkout -b custom-instructions-cloud
   ```

如前所述，`.github/copilot-instructions.md` 用于向 Copilot 提供项目级信息。现在记录存储库编码标准，以改善代码建议。

1. 重新打开 `.github/copilot-instructions.md`。
2. 找到 **Code formatting requirements** 部分，该部分应位于第 27 行附近。留意它如何记录项目的编码标准，但尚未包含代码内文档规则；这正是生成的 helper 缺少文档注释的原因。
3. 在现有标准下方添加以下 Markdown 行，指示 Copilot 添加文件注释头和 TSDoc 文档注释：

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. 保存 `copilot-instructions.md`。

> [!TIP]
> 正如上一课所示，说明文件既可以在存储库级别创建（`.github/copilot-instructions.md`）用于全局指导，也可以创建为 `*.instructions.md` 文件，用于特定语言、文件类型或任务。像刚添加的文档注释规则这类项目级标准，应放在存储库级文件中。

## 提交、推送并合并说明更新

云智能体会从 issue 所指定的分支读取说明文件。分配 issue 时，Copilot 将从 `main` 创建分支，因此说明更改必须合并到 `main`，云智能体才能读取。

1. 暂存并提交：

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. 推送分支：

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. 在 github.com 上创建从 `custom-instructions-cloud` 到 `main` 的拉取请求并合并。随后，云智能体处理下一练习中分配的 issue 时会读取这些说明。

> [!TIP]
> 如果希望在本研讨会中直接在 `main` 上操作，可以跳过分支创建，直接提交到 `main`。保留分支步骤是为了让研讨会贴近真实项目中的处理方式。

## 总结和后续步骤

你已经了解 Copilot 如何从本项目的说明文件中获取上下文，并向 `.github/copilot-instructions.md` 添加了一项新的全存储库标准。之后的练习中，云智能体生成的拉取请求将体现该标准。

接下来，将[把第一个 issue 分配给 Copilot 云智能体][next-lesson]。

## 资源

- [用于 GitHub Copilot 自定义的说明文件][instruction-files]
- [创建自定义说明的最佳实践][instructions-best-practices]
- [编写更好的自定义说明的 5 个技巧][copilot-instructions-five-tips]
- [Awesome Copilot——说明文件及其他资源集合][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/
