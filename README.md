# Matt Pocock Skills for Factory Droid

> 16 个结构化软件工程技能，覆盖需求对齐（grill）、TDD 开发、结构化调试、架构改进、Issue 管理、PRD 生成等核心工作流。

这是 Matt Pocock 工程方法论的 **Factory Droid 适配版**。将这套方法论以 Droid Skill 的形式打包，方便在任何 Droid 会话中调用。

## 核心原则

- **先对齐，再编码**：任何变更前先执行 grill 流程，确保需求理解一致
- **TDD 垂直切片**：一个测试一个实现，逐层推进
- **共享语言**：维护 CONTEXT.md 领域词汇表，保证术语一致性
- **结构化调试**：构建可复现的反馈回路，生成可证伪的假设
- **深度模块**：小接口封装大功能，定期深化架构
- **记录决策**：重要的架构决策记录为 ADR

## 安装

将本仓库的 `skills/` 目录和根目录的 `AGENTS.md` 文件复制到你的 `~/.factory/droids/<your-droid>/` 目录，或作为 Droid 的 Skills 集合加载。

```
~/.factory/droids/your-droid-name/
├── AGENTS.md                    # Droid 注册文件
└── skills/
    ├── engineering/             # 11 个工程技能
    ├── misc/                    # 4 个杂项技能
    └── productivity/            # 3 个生产力技能
```

## 技能清单

### 🔧 Engineering（11 个）

| Skill | 说明 |
|-------|------|
| `grill-me` | 需求追问：执行前对齐计划 |
| `grill-with-docs` | 需求追问 + 共享语言（带 CONTEXT.md 验证） |
| `tdd` | 测试驱动开发（垂直切片，曳光弹模式） |
| `diagnose` | 结构化调试（六阶段） |
| `improve-codebase-architecture` | 架构改进（深度模块 vs 浅模块） |
| `to-prd` | 对话上下文 → PRD |
| `to-issues` | PRD → 垂直切片 Issue |
| `prototype` | 原型制作（逻辑/UI 两条路线） |
| `triage` | Issue 分类（状态机） |
| `zoom-out` | 全局视角（不熟悉代码时） |
| `setup-matt-pocock-skills` | 项目配置向导 |

### 🛠️ Misc（4 个）

| Skill | 说明 |
|-------|------|
| `git-guardrails` | 阻止危险 Git 命令 |
| `migrate-to-shoehorn` | 迁移 as 断言到 @total-typescript/shoehorn |
| `scaffold-exercises` | 创建练习目录结构 |
| `setup-pre-commit` | 配置 Husky + Prettier |

### ⚡ Productivity（3 个）

| Skill | 说明 |
|-------|------|
| `caveman` | 极简模式（去冠词、填充词） |
| `handoff` | 交接文档生成 |
| `write-a-skill` | 创建新技能的模板 |

## 工作流串联

| 场景 | 推荐 Skill 链 |
|------|---------------|
| 新功能 | `grill-me` → `grill-with-docs` → `tdd` → `to-prd` / `to-issues` |
| 修 Bug | `diagnose` → 修复 → 回归测试 → `improve-codebase-architecture` |
| 重构 | `improve-codebase-architecture` → `grill` → `tdd` |
| 管理 | `triage` → `to-issues` → AFK agent 接力 |

## 项目文件约定

启用此技能集后，建议在项目根目录建立：

```
/
├── CONTEXT.md           # 领域词汇表
├── docs/adr/            # 架构决策记录
├── AGENTS.md            # 项目级 Agent 配置
└── docs/agents/         # Agent 配置（setup 后生成）
```

## 使用方法

在 Factory Droid 会话中直接描述你的需求，Droid 会根据 `AGENTS.md` 的指引调用对应技能。

例如：
- "帮我做用户登录功能" → 触发 `grill-me`
- "这个 Bug 找不到原因" → 触发 `diagnose`
- "我想重构认证模块" → 触发 `improve-codebase-architecture`

## 致谢

方法论源自 [Matt Pocock](https://totaltypescript.com/) 的工程实践。本仓库是 Factory Droid 平台的格式适配。

## License

MIT
