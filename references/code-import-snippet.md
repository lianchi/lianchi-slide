---
name: code-import-snippet
description: 从外部文件导入代码片段
---

# 导入代码片段

## 基本用法

```md
<<< @/snippets/hello.ts
```

`@` 指向项目根目录。

## 指定行范围

```md
<<< @/snippets/hello.ts#2-5
```

## 指定语言

```md
<<< @/snippets/hello.ts ts
```

## 结合高亮

```md
<<< @/snippets/hello.ts ts {2,3}
```

## 文件路径

- `@/` — 项目根目录
- `./` — 当前文件相对路径
- 支持绝对路径

## Monaco 编辑

```md
<<< @/snippets/hello.ts {monaco}
```

## 可写 Monaco

```md
<<< @/snippets/hello.ts {monaco-write}
```

修改会同步到源文件（开发模式）。
