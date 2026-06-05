# Reflection Loops

Reflection loops 指 agent 检查自身既有行为、识别问题，并调整策略或输出的机制。

## 相关页面

- [[wiki/overview]]
- [[wiki/concepts/agent-evaluation|Agent Evaluation]]
- [[wiki/concepts/trajectories|Trajectories]]
- [[wiki/concepts/failure-modes|Failure Modes]]
- [[wiki/concepts/experiments|Experiments]]

## 当前笔记

Reflection 可以发生在任务中、任务后，或跨多次运行发生。主要风险是把看起来合理的自我批评误认为真实的行为改进。

Reflection loops 应通过它们对后续结果的影响来评估，而不是只看 reflection 文本是否有说服力。

## 开放问题

- 哪些信号应触发 reflection？
- Reflection loop 应检查 trajectory 的哪些部分？
- 反思得出的经验应如何保存，才能帮助后续运行，同时避免形成过期规则？

## 来源

尚未 ingest 来源。
