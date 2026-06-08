---
name: to-prd
description: 将当前对话上下文转化为 PRD（产品需求文档）。不追问用户，直接综合已有信息输出结构化 PRD 并发布到 Issue 跟踪系统。
---

## 流程

### 1. 探索代码库

如果还没探索过，先了解代码库当前状态。在整个 PRD 中使用项目的 CONTEXT.md 领域词汇，尊重相关 ADR。

### 2. 模块设计

画出需要构建或修改的主要模块。主动寻找可以提取为深度模块（小接口、大功能、可独立测试）的机会。与用户确认模块划分是否符合预期，以及哪些模块需要写测试。

### 3. 输出 PRD

使用以下模板编写 PRD：

```markdown
## Problem Statement

用户面临的问题，从用户视角描述。

## Solution

解决方案，从用户视角描述。

## User Stories

一个编号列表。每个故事格式：
1. As a <角色>, I want <功能>, so that <收益>

## Implementation Decisions

- 要构建/修改的模块
- 模块的接口定义
- 技术澄清
- 架构决策
- Schema 变更
- API 契约

不要包含具体文件路径或代码片段。

## Testing Decisions

- 好测试的定义（只测外部行为，不测实现细节）
- 哪些模块会被测试
- 测试的参考先例（代码库中现有的类似测试）

## Out of Scope

本次范围外的事项。

## Further Notes

其他说明。
```
