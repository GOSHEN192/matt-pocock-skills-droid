---
name: triage
description: Issue 分类管理。将 Issue 通过状态机进行分流（待评估、等待回复、AFK 就绪、人工就绪、不修复）。
---

## 角色定义

**分类角色**：
- `bug` — 出问题了
- `enhancement` — 新功能或改进

**状态角色**（每个 Issue 必须有一个分类 + 一个状态）：
- `needs-triage` — 需要维护者评估
- `needs-info` — 等待报告者补充信息
- `ready-for-agent` — 完全明确，AFK agent 可执行
- `ready-for-human` — 需要人工实现
- `wontfix` — 不会处理

## 流程

### 展示待处理

查询 Issue 跟踪系统，按三组展示（每组按时间倒序）：

1. **未标记** — 从未分类
2. **needs-triage** — 评估中
3. **needs-info 且有新活动** — 需要重新评估

### 分类特定 Issue

1. **收集上下文** — 阅读完整 Issue（正文、评论、标签、报告者、日期），解析先前的分类记录以避免重复提问
2. **推荐** — 给出分类和状态建议及理由
3. **复现（仅 Bug）** — 尝试复现，报告结果
4. **追问（如需要）** — 如果 Issue 需要补充，运行 grill-with-docs
5. **应用结果**：
   - `ready-for-agent` — 发布 Agent Brief
   - `ready-for-human` — 同样结构，但注明为什么不能委托
   - `needs-info` — 发布分类记录
   - `wontfix` — 礼貌解释后关闭
   - `needs-triage` — 应用标签

### 快速状态覆盖

如果用户说"把 #42 标记为 ready-for-agent"，直接执行，跳过追问。
