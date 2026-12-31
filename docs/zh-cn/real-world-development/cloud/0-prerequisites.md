---
title: "练习 0：前置要求"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

开始 Copilot 云智能体练习之前，需要准备好所需环境。你将创建 Tailspin Toys 存储库的副本，并启动一个可以用来编辑说明文件、审查云智能体所做工作的 [codespace][codespaces]。

## 设置实验存储库

要创建用于编写代码的存储库副本，请根据[模板][template-repository]创建实例。新实例将包含实验所需的全部文件，并可在完成练习时使用。

1. 在新浏览器窗口中，导航到 [Tailspin Toys 模板][tailspin-template]。
2. 在实验存储库页面上，选择 **Use this template** 按钮，创建存储库副本，然后选择 **Create a new repository**。

    ![Use this template 按钮](../../../_images/ex0-use-template.png)

3. 如果你正在参加由 GitHub 或 Microsoft 主导的研讨会，请按照导师提供的说明操作。否则，请在你有权访问 GitHub Copilot 的组织中创建新存储库。

    ![输入存储库模板设置](../../../_images/ex0-repository-settings.png)

4. 记下所创建的存储库路径（**organization-or-user-name/repository-name**），稍后实验中会用到它。

## 创建 codespace

接下来，使用 codespace 完成实验练习。

[GitHub Codespaces][codespaces] 是一种基于云的开发环境，可让你直接在浏览器中编写、运行和调试代码。它提供功能完整的 IDE，并支持多种编程语言、扩展和工具。

1. 导航到新创建的存储库。
2. 选择绿色的 **Code** 按钮。

    ![选择 Code 按钮](../../../_images/ex0-code-button.png)

3. 选择 **Codespaces** 选项卡，然后选择 **+** 按钮创建新的 Codespace。

    ![创建 codespace](../../../_images/ex0-create-codespace.png)

创建 codespace 可能需要几分钟，但仍然比手动安装所有服务快得多。在等待期间，你可以探索 GitHub Copilot 的其他功能，接下来将介绍这些功能。

> [!CAUTION]
> 后续练习中会再次使用此 codespace。目前请将其保留在浏览器标签页中。

> [!NOTE]
> 本研讨会可在 codespace 或本地 [dev container][dev-containers] 中运行。两者都能确保环境具备顺利完成练习所需的前置条件。如果希望在本地运行，请在 VS Code 中打开克隆的存储库，并在提示时选择 **Reopen in Container**；VS Code 将构建与 codespace 相同的 dev container。

[codespaces]: https://github.com/features/codespaces
[dev-containers]: https://code.visualstudio.com/docs/devcontainers/containers

## 总结

恭喜，你已创建实验存储库的副本，并开始创建 codespace；后续练习中会与 Copilot 云智能体协作使用该环境。

## 下一步

现在继续添加云智能体遵循的自定义说明：[练习 1 - 自定义说明][next-lesson]。

## 资源

- [GitHub Codespaces 概述][codespaces]
- [通过模板创建存储库][template-repository]
- [Codespaces 入门][codespaces-quickstart]

[tailspin-template]: https://github.com/github-samples/tailspin-toys
[template-repository]: https://docs.github.com/repositories/creating-and-managing-repositories/creating-a-template-repository
[codespaces-quickstart]: https://docs.github.com/codespaces/getting-started/quickstart
[next-lesson]: ../1-custom-instructions/
