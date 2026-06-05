# 维护工作流

当需要处理非 ingest、非可沉淀 query、非 lint 的结构性维护时，使用本工作流。

## 原则

- 保持 raw sources 不可变。
- 保持 [[wiki/index]] 最新。
- 保持 [[wiki/log]] 只追加。
- 保持 [[wiki/overview]] 简短，并聚焦综合判断。
- 优先更新既有概念页，而不是创建近似重复页面。
- 链接 wiki 页面时优先使用 Obsidian 双链。
- 使用普通 Markdown，确保离开 Obsidian 后仍可阅读。
- 页面正文主语言使用中文。

## 常见维护任务

- 重命名页面并更新入链。
- 将过载页面拆分成更清晰的概念页。
- 合并重复概念页。
- 添加缺失的 index 条目。
- 为孤立页面补充 backlinks。
- 当重复维护模式出现时，更新模板。

## 搜索默认值

v1 不配置 embedding 或外部搜索工具。默认使用：

- [[wiki/index]] 进行目录导航
- [[wiki/log]] 查看近期变更
- `rg` 在 vault 中进行文本搜索

如果 wiki 增长到 index 驱动导航不够用，再先提出本地 Markdown 搜索工具方案，不要直接引入。
