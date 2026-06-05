# Agent Eval & Reflection Wiki

这是一个由 LLM 维护的 Obsidian wiki，用来长期积累和整理关于 agent 评估、反思循环、实验设计、轨迹分析、评分规则和失败模式的知识。

本 vault 采用三层结构：

- **原始资料**放在 [[raw/README|raw]]。这里保存不可变输入，例如文章、论文、笔记、访谈、实验记录、截图和数据文件。
- **Wiki 页面**放在 [[wiki/index]]。这里保存经过整理和持续更新的综合知识，包括来源摘要、概念页、实体页、问题页、对比和阶段性结论。
- **Agent 工作规范**写在 [[AGENTS]] 和 [[workflows/maintenance]]。它规定 LLM agent 如何 ingest 资料、回答问题、检查 wiki 健康度，并持续维护知识库。

## 从这里开始

- 阅读 [[wiki/overview]] 了解当前综合判断。
- 阅读 [[wiki/index]] 按分类查找页面。
- 阅读 [[wiki/log]] 查看最近发生了什么维护操作。
- 把新资料放入 `raw/inbox/` 后，请 agent 执行 [[workflows/ingest]] 工作流。

## 当前状态

这个 vault 已完成初始骨架搭建，但还没有 ingest 任何原始资料。现有概念页只是 Agent Eval & Reflection 主题下的起始占位。
