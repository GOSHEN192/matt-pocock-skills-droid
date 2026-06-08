---
name: git-guardrails
description: 设置 Git 安全防护。阻止危险 Git 命令（push、reset --hard、clean、branch -D 等）在 Factory Droid 中执行。
---

## 防护内容

- `git push`（所有变体，包括 `--force`）
- `git reset --hard`
- `git clean -f` / `git clean -fd`
- `git branch -D`
- `git checkout .` / `git restore .`

被阻止时，Droid 会看到一条消息，告知它没有执行这些命令的权限。

## 安装步骤

### 1. 询问范围

问用户：仅本项目的 AGENTS.md 中设置规则，还是全局？

### 2. 复制脚本

将 `scripts/block-dangerous-git.sh` 复制到目标位置（取决于选项）。

### 3. 在 AGENTS.md 中添加规则

在 AGENTS.md 中增加指令，告知 Droid 不允许执行这些命令。
