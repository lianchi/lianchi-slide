---
name: layout-transform
description: Transform 元素缩放
---

# Transform 组件

缩放或变换特定内容：

```md
<Transform :scale="0.5">

# 缩小的标题

这些内容被缩放到 50%

</Transform>
```

## 属性

| 属性 | 类型 | 说明 |
|------|------|------|
| `scale` | number | 缩放比例 |
| `rotate` | number | 旋转角度（度） |
| `translate-x` | number | X 轴偏移 |
| `translate-y` | number | Y 轴偏移 |
| `origin` | string | 变换原点 |

## 组合使用

```md
<Transform :scale="0.8" :rotate="5" origin="top left">
  旋转并缩小的内容
</Transform>
```
