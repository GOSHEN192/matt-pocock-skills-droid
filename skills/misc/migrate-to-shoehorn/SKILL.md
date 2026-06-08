---
name: migrate-to-shoehorn
description: 将测试文件中的 `as` 类型断言迁移到 @total-typescript/shoehorn。仅用于测试代码，不用于生产代码。
---

## 为什么用 shoehorn？

`shoehorn` 让你在测试中传递部分数据，同时保持 TypeScript 类型安全。它替代了 `as` 断言。

`as` 在测试中的问题：
- `as Type` 容易被滥用
- 必须手动指定目标类型
- 双 as（`as unknown as Type`）用于故意传入错误数据

## 安装

```bash
npm i @total-typescript/shoehorn
```

## 迁移模式

### 大对象中只用到少数属性

```ts
// Before
getUser({ body: { id: "123" } } as Request);

// After
import { fromPartial } from "@total-typescript/shoehorn";
getUser(fromPartial({ body: { id: "123" } }));
```

### 故意传入错误类型

```ts
// Before
getUser({ body: { id: 123 } } as unknown as Request);

// After
import { fromAny } from "@total-typescript/shoehorn";
getUser(fromAny({ body: { id: 123 } }));
```

## API 速查

| 函数 | 用途 |
| ---- | ---- |
| `fromPartial()` | 传递部分数据，仍类型检查 |
| `fromAny()` | 故意传递错误数据 |
| `fromExact()` | 强制完整对象 |

## 工作流

1. 安装 `@total-typescript/shoehorn`
2. 搜索测试文件中的 `as` 断言
3. 逐个替换：`as Type` → `fromPartial()`，`as unknown as Type` → `fromAny()`
4. 添加 import
5. 运行类型检查验证
