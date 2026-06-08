---
name: scaffold-exercises
description: 创建编程练习目录结构，包含章节、题目、解决方案和讲解文件。
---

## 目录命名

- **章节**: `XX-section-name/` 在 `exercises/` 下（如 `01-retrieval-skill-building`）
- **练习**: `XX.YY-exercise-name/` 在章节内（如 `01.03-retrieval-with-bm25`）
- 名称使用短横线式（小写、连字符）

## 练习变体

每个练习至少需要一个子目录：
- `problem/` — 学生工作区，含 TODOs
- `solution/` — 参考实现
- `explainer/` — 概念材料，无 TODOs

## 必需文件

每个子目录需要一个 `readme.md`：
- 不能为空
- 不能有断链

如果子目录包含代码，还需要 `main.ts`（>1 行）。但 stub 场景下只有 readme 也可以。

## 工作流

1. 解析计划 — 提取章节名、练习名、变体类型
2. 创建目录
3. 创建 stub readme
4. 如有 lint 工具，运行验证
5. 修复错误直到通过
