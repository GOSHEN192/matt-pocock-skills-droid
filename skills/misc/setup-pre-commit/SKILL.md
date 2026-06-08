---
name: setup-pre-commit
description: 在项目中设置 Husky 预提交钩子，包含 lint-staged（Prettier）、类型检查和测试。
---

## 安装内容

- **Husky** 预提交钩子
- **lint-staged** 对所有暂存文件运行 Prettier
- **Prettier** 配置（如缺失）
- **typecheck** 和 **test** 脚本在预提交钩子中

## 步骤

### 1. 检测包管理器

检查：`package-lock.json` (npm)、`pnpm-lock.yaml` (pnpm)、`yarn.lock` (yarn)。用存在的那个。

### 2. 安装依赖

安装 devDependencies：
```
husky lint-staged prettier
```

### 3. 初始化 Husky

```bash
npx husky init
```

### 4. 创建 `.husky/pre-commit`

```
npx lint-staged
npm run typecheck
npm run test
```

替换 npm 为检测到的包管理器。如 repo 没有 typecheck/test 脚本，省略对应行。

### 5. 创建 `.lintstagedrc`

```json
{
  "*": "prettier --ignore-unknown --write"
}
```

### 6. 创建 `.prettierrc`（如缺失）

```json
{
  "useTabs": false,
  "tabWidth": 2,
  "printWidth": 80,
  "singleQuote": false,
  "trailingComma": "es5",
  "semi": true,
  "arrowParens": "always"
}
```

### 7. 验证

确认 `.husky/pre-commit` 存在且可执行、`.lintstagedrc` 存在、`prepare` 脚本已添加、Prettier 配置存在。
