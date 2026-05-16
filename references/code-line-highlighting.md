---
name: code-line-highlighting
description: 代码行高亮与点击式高亮
---

# 代码行高亮

## 静态行高亮

````md
```ts {2,3}
const a = 1
const b = 2  // 高亮
const c = 3  // 高亮
```
````

## 行范围

````md
```ts {1-3,5}
// 第 1-3 行和第 5 行高亮
```
````

## 点击式高亮

````md
```ts {1|2-3|all}
const a = 1    // 第 1 次点击
const b = 2    // 第 2 次点击
const c = 3    // 第 2 次点击
```              // 第 3 次点击：全部高亮
````

## 隐藏未高亮行

````md
```ts {hide|2|all}
const a = 1
const b = 2
const c = 3
```
````

初始只显示高亮行，其余折叠。

## 结合行号

````md
```ts {2,3} {lines:true}
const a = 1
const b = 2
const c = 3
```
````
