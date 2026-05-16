---
name: code-twoslash
description: TypeScript TwoSlash 类型提示
---

# TypeScript TwoSlash

在代码块中显示 TypeScript 类型信息。

## 启用

在 headmatter 中：
```yaml
---
twoslash: true
---
```

## 用法

````md
```ts twoslash
const a = 1
//    ^? const a: number
```
````

## 类型查询

````md
```ts twoslash
import { ref } from 'vue'
const count = ref(0)
//    ^?
```
````

鼠标悬停在变量上可看到类型。

## 错误标记

````md
```ts twoslash
// @errors: 2322
const a: string = 1
```
````

## 注意

- 需安装 `@slidev/cli` 对应版本
- 首次使用可能较慢（需要编译类型）
