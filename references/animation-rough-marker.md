---
name: animation-rough-marker
description: 手绘风格标记（Rough Marker）
---

# 手绘标记

使用 `v-mark` 指令添加手绘风格的标记效果。

## 基本用法

```md
<span v-mark.underline>下划线文字</span>
<span v-mark.circle>圆圈标记</span>
<span v-mark.highlight>高亮文字</span>
<span v-mark.strike-through>删除线</span>
<span v-mark.crossed-off>叉掉</span>
<span v-mark.box>方框</span>
```

## 指定颜色

```md
<span v-mark.underline.red>红色下划线</span>
<span v-mark.circle.blue>蓝色圆圈</span>
```

## 配合 v-click

```md
<span v-mark.underline="3">第 3 次点击时出现下划线</span>
```

## 自定义样式

```md
<span v-mark="{ type: 'underline', color: '#f43f5e', strokeWidth: 3 }">
  自定义标记
</span>
```
