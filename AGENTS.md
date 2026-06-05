# AGENTS.md

这是维护本 Obsidian vault 的 LLM agent 操作契约。

本 vault 是面向 **Agent Eval & Reflection** 的 LLM 维护型 wiki。`raw/` 中的原始资料是证据层，`wiki/` 中的页面是持续维护的综合知识层。

## 分层规则

- `raw/` 是只读原始资料。除非用户明确要求，不要编辑、重命名、就地总结或重新整理用户放入的原始文件。
- `wiki/` 是 agent 维护的知识层。ingest 资料、沉淀可复用问题答案、执行 lint 或维护综合判断时，可以创建和更新这里的页面。
- `templates/` 保存页面模板。模板应保持通用、可复用。
- `workflows/` 保存操作流程。只有当维护约定发生变化时才更新 workflow。
- `wiki/log.md` 是追加式日志。每次 ingest、可沉淀 query、lint 或结构维护，都要追加一条带日期的新记录。
- `wiki/index.md` 是导航真相源。新增、重命名、删除或实质性改造 wiki 页面时，都要同步更新 index。

## 链接约定

- 使用 Obsidian 双链，必要时可以带路径和显示标签。
- 文件名优先使用稳定、描述性的英文小写短横线形式，便于 shell 搜索和跨工具兼容。
- 每个 wiki 页面都应至少链接回一个上层页面，例如 [[wiki/index]] 或 [[wiki/overview]]。
- 如果某个概念反复出现，应创建或更新对应概念页，而不是让信息散落在多个笔记中。
- 页面正文主语言使用中文；只有文件名、命令、专有名词和必要术语保留英文。

## 原始资料处理

- 把 raw sources 当作证据，而不是 wiki 本身。
- 每份已 ingest 的资料，都要在 `wiki/sources/` 中创建一篇来源摘要。
- 在 [[wiki/index]] 的「来源」部分登记来源摘要。
- 如果新资料与既有判断矛盾，应更新相关 wiki 页面，并在正文中明确标注矛盾或张力。
- 如果图片或附件对理解有帮助，应引用其 `raw/assets/` 本地路径，并说明它提供了什么额外信息。

## 页面要求

每个维护中的 wiki 页面都应包含：

- 简短的用途或定义
- 相关页面链接
- 当前综合判断或工作笔记
- 未解决问题
- 有来源支撑的断言应给出来源引用

不要在早期阶段设计过重 schema。页面应优先保证 Obsidian 中可读、容易更新。

## 核心工作流

- 用 [[workflows/ingest]] 处理新资料。
- 用 [[workflows/query]] 回答 wiki 内问题。
- 用 [[workflows/lint]] 做健康检查。
- 用 [[workflows/maintenance]] 处理日常维护。

## 当前默认值

- v1 不配置 embedding 或外部搜索系统。
- 使用 `rg`、[[wiki/index]] 和 [[wiki/log]] 导航。
- 目前还没有 ingest 任何原始资料。
- 值得长期保存的回答应写入 `wiki/questions/` 并登记到 index。
