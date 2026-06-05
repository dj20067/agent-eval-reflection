# Trajectories

Trajectories 是 agent 在一次运行中的逐步行为记录。

## 相关页面

- [[wiki/overview]]
- [[wiki/concepts/agent-evaluation|Agent Evaluation]]
- [[wiki/concepts/reflection-loops|Reflection Loops]]
- [[wiki/concepts/rubrics|Rubrics]]
- [[wiki/concepts/failure-modes|Failure Modes]]

## 当前笔记

Trajectory 证据可以包括 prompts、工具调用、观察结果、中间推理摘要、编辑、测试、错误、重试和最终输出。Trajectory 的价值在于保留最终输出无法呈现的过程证据。

## 开放问题

- 哪些 trajectory 字段对评估是必要的？
- 如何压缩长 trace，同时不丢失失败证据？
- 哪些 trajectory 事件应被索引，以便后续对比？

## 来源

尚未 ingest 来源。
