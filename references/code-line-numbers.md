---
name: code-line-numbers
description: 代码块显示行号
---

# 代码行号

## 全局启用

在 headmatter 中设置：
```yaml
---
lineNumbers: true
---
```

## 单个代码块启用

````md
```ts {lines:true}
const a = 1
const b = 2
```
````

## 指定起始行号

````md
```ts {lines:true, startLine:5}
// 从第 5 行开始编号
const a = 1
```
````

## 结合行高亮

````md
```ts {2,3} {lines:true}
const a = 1
const b = 2  // 高亮且带行号
const c = 3  // 高亮且带行号
```
````
