# Query 工作流

当需要基于维护中的 wiki 回答问题时，使用本工作流。

## 步骤

1. 阅读 [[AGENTS]] 和 [[wiki/index]]。
2. 通过 index 找到相关页面。
3. 如果 index 不足，使用 `rg` 搜索 wiki。
4. 回答前先阅读相关 wiki 页面。
5. 以 wiki 为主要依据回答，并引用页面链接。
6. 如果答案值得长期保存，使用 [[templates/query-note]] 在 `wiki/questions/` 中创建或更新页面。
7. 如果创建或实质性更新了可沉淀问题页，应更新 [[wiki/index]]，并在 [[wiki/log]] 追加记录，格式为 `## [YYYY-MM-DD] query | 问题标题`。

## 输出标准

回答应尽量简洁，并区分：

- wiki 中已有的确认性综合判断
- 基于现有页面的推断
- 缺失证据或开放问题

尚未 ingest 来源时，不要编造带来源背书的断言。
