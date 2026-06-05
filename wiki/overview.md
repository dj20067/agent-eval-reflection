# Agent Eval & Reflection 总览

本页保存 vault 的当前综合判断。它应保持简洁，并链接到更细的概念页、来源页、实体页和问题页。

## 范围

这个 wiki 用来积累和组织关于 agent 系统评估，以及通过 reflection 机制改进行为的知识。

主要关注：

- [[wiki/concepts/agent-evaluation|Agent Evaluation]]
- [[wiki/concepts/reflection-loops|Reflection Loops]]
- [[wiki/concepts/rubrics|Rubrics]]
- [[wiki/concepts/trajectories|Trajectories]]
- [[wiki/concepts/failure-modes|Failure Modes]]
- [[wiki/concepts/experiments|Experiments]]

## 当前综合判断

目前尚未 ingest 任何来源。初始结构先假设：有价值的 agent evaluation 工作需要连接以下几层：

- 让 agent 质量可观察的评估维度
- 把评估维度转成可复用判断的 rubrics
- 保存 agent 实际行为证据的 trajectories
- 尝试改进后续行为的 reflection loops
- 解释运行出错原因的 failure-mode analysis
- 检验某项改变是否真的带来改进的 experiments

## 开放问题

- 哪些 agent 任务应被视作标准评估场景？
- 什么证据足以说明 reflection 带来了可靠改进？
- 如何总结 trajectory，同时不掩盖关键错误？
- 某次失败应归因于模型能力、工具使用、提示设计、上下文管理，还是评估设计？
- 早期实验所需的最小 rubric 应包含什么？

## 维护说明

ingest 来源后，只把稳定的综合判断更新到本页。特定来源笔记放在 `wiki/sources/`，具体调查和可沉淀问答放在 `wiki/questions/`。
