---
name: code-magic-move
description: 代码变形动画（Magic Move）
---

# 代码变形动画

在代码块之间创建平滑过渡动画。

## 基本用法

`````md
````md magic-move
```ts
const a = 1
const b = 2
```
```ts
const a = 1
const b = 2
const c = 3  // 新增行
```
````
`````

## 多步骤

`````md
````md magic-move
```ts
// 步骤 1
const count = 0
```
```ts
// 步骤 2
const count = ref(0)
```
```ts
// 步骤 3
const count = ref(0)
const double = computed(() => count.value * 2)
```
````
`````

## 跨语言

`````md
````md magic-move
```js
const hello = 'world'
```
```ts
const hello: string = 'world'
```
````
`````

## 注意事项

- 使用四个反引号包裹，语言标记为 `md magic-move`
- 每个代码块之间自动创建过渡动画
- 匹配基于代码内容相似度
