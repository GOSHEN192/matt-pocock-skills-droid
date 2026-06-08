---
name: handoff
description: 将当前对话压缩为交接文档，让另一个 agent 或另一个 Droid 可以继续工作。
---

## 流程

编写交接文档总结当前对话，让一个新的 agent 或 Droid 可以继续工作。

保存到用户操作系统的临时目录（不是当前工作目录）。

在文档中加入"suggested skills"章节，建议应该调用的技能。

不要重复其他工件（PRD、计划、ADR、Issue、commit、diff）中已捕获的内容，通过路径或 URL 引用它们。

隐去任何敏感信息，如 API Key、密码或个人身份信息。

如果用户传入了参数，将其视为对下个 session 重点的描述，相应调整文档。
