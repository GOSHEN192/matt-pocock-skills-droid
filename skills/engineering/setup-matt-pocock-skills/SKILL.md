---
name: setup-matt-pocock-skills
description: 在每个项目中配置 Matt Pocock Skills 所需的上下文。包括 Issue 跟踪系统、分类标签映射、领域文档布局。在首次使用 to-issues、to-prd、triage、diagnose、tdd、improve-codebase-architecture 前运行。
---

## 配置流程

为每个使用这些技能的项目做一次设置：

### 1. 探索

查看当前项目以了解它的起始状态。读取：
- `git remote -v` — 是否是 GitHub 项目？
- `AGENTS.md` — 是否存在？是否已有 Agent skills 章节？
- `CONTEXT.md` 和 `CONTEXT-MAP.md`
- `docs/adr/` 目录
- `docs/agents/` 目录

### 2. 逐一配置三项

**A. Issue 跟踪系统** — GitHub（默认）、GitLab、本地 Markdown、其他

**B. 分类标签** — 五个状态角色对应的实际标签字符串

**C. 领域文档** — 单上下文还是多上下文布局

### 3. 确认和写入

在 AGENTS.md 中添加 `## Agent skills` 区块，创建 `docs/agents/` 下的三个配置文件。
