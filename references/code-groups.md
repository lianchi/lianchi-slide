---
name: code-groups
description: 代码标签页（Code Groups）
---

# 代码标签页

需要启用 `comark: true`。

## 基本用法

```md
::code-group

```ts [index.ts]
const a = 1
```

```vue [App.vue]
<template>
  <div>Hello</div>
</template>
```

::
```

方括号中的文字会成为标签页标题。

## 结合高亮

```md
::code-group

```ts {2} [TypeScript]
const a = 1
const b = 2
```

```py {1} [Python]
a = 1
b = 2
```

::
```

## 注意

- 需在 headmatter 中设置 `comark: true`
- 代码块之间不能有空行
- 标签名通过 `[标签名]` 指定
