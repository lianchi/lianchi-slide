---
name: editor-monaco-run
description: 可运行的 Monaco 编辑器
---

# 可运行代码

在 Monaco 编辑器中运行代码并显示输出。

## 用法

````md
```ts {monaco-run}
console.log('Hello, World!')
```
````

## 自动运行

````md
```ts {monaco-run} {autorun:true}
const a = 1 + 2
console.log(a)
```
````

## 隐藏编辑器

````md
```ts {monaco-run} {showEditor:false}
console.log('只显示输出')
```
````

## 支持的输出

- `console.log()` — 文本输出
- `console.warn()` — 警告
- `console.error()` — 错误
- 返回值会自动显示

## 注意

- 代码在浏览器中执行
- 不支持 Node.js API
- 支持 ESM import
