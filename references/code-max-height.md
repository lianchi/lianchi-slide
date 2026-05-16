---
name: code-max-height
description: 可滚动代码块
---

# 可滚动代码块

当代码过长时，设置最大高度使其可滚动：

````md
```ts {maxHeight:'100px'}
// 超过 100px 高度时出现滚动条
const a = 1
const b = 2
const c = 3
const d = 4
const e = 5
```
````

## 结合其他功能

````md
```ts {2,3} {maxHeight:'200px', lines:true}
const a = 1
const b = 2
const c = 3
```
````
