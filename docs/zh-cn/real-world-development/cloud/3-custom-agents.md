---
title: "练习 3 - 自定义智能体"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

## 什么是自定义智能体？

[自定义智能体][custom-agents-concept]是为开发工作流中的特定任务或领域量身定制的专用 AI 助手。通过在 `.github/agents` 文件夹中定义 Markdown 文件，可向 Copilot 提供专注说明、最佳实践、编码模式和领域知识。

每个自定义智能体文件至少包含 `name` 和 `description` frontmatter 字段，并在后续 Markdown 中定义智能体的行为、专长和说明。

### 自定义智能体与智能体技能

自定义智能体和[智能体技能][agent-skills-concept]都会主要通过 Markdown 指导 AI。简洁的区分是：**自定义智能体**是执行者，**技能**是工具。

在本实验中，无障碍性自定义智能体会依据无障碍性准则审查并更新站点。

> [!NOTE]
> 编写自定义智能体没有唯一正确方式。应测试并迭代，以找到适合环境和场景的方案。

[custom-agents-concept]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[agent-skills-concept]: https://docs.github.com/copilot/concepts/agents/about-agent-skills

你将了解：

- 自定义智能体如何定义；
- 如何将任务分配给自定义智能体。

## 场景

Tailspin Toys 致力于确保众筹平台对所有用户均可访问。设计团队希望实现可切换的高对比度模式。

## 审查无障碍性自定义智能体

返回 codespace并审查无障碍性自定义智能体：

1. 打开 `.github/agents/accessibility.md`。
2. 留意包含 `name` 和 `description` 字段的 YAML frontmatter。

> [!CAUTION]
> 自定义智能体必须包含 `name` 和 `description` frontmatter。

3. 浏览后续章节，确认其中包括：
   - 为无障碍性网站生成代码时的核心职责；
   - 无障碍性最佳实践；
   - HTML、CSS 和 JavaScript 示例；
   - 常见陷阱和错误。

## 创建并分配 issue

任务控制中心是管理环境中智能体的中央位置，可分配任务、监控进度并重定向或补充指导。

1. 导航到存储库。
2. 选择 **Issues**，再选择 **New issue**。
3. 选择 **Blank issue**。
4. 将 **Title** 设置为 `Add high contrast mode to website`。
5. 将 **Description** 设置为：

   ```plaintext
   We need a high contrast mode for the site. There should be a toggle for high contrast which the user can set. It should store the setting in local storage on the browser.
   ```

6. 选择 **Create**。
7. 在右侧选择 **Assign to Copilot**。
8. 从自定义智能体列表中选择 **Accessibility agent**。

   ![云智能体分配界面，突出显示自定义智能体和 Accessibility](../../../_images/ex5-select-custom-agent.png)

9. 选择 **Assign**。

## 总结和后续步骤

本课介绍了 GitHub Copilot 中的自定义智能体：它们是为特定任务和领域定制的专用 AI 助手。通过自定义智能体，可以将团队专长和标准编码为可复用资源。

接下来，[监控并引导智能体会话][next-lesson]。

## 资源

- [关于自定义智能体][custom-agents]
- [为组织准备自定义智能体][org-custom-agents]
- [为企业准备自定义智能体][enterprise-custom-agents]

---

| [← 上一课：GitHub Copilot 云智能体][previous-lesson] | [下一课：监控和管理智能体 →][next-lesson] |
|:--|--:|

[previous-lesson]: ../2-cloud-agent/
[next-lesson]: ../4-managing-agents/
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents
[org-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-organization/prepare-for-custom-agents
[enterprise-custom-agents]: https://docs.github.com/copilot/how-tos/administer-copilot/manage-for-enterprise/manage-agents/prepare-for-custom-agents
