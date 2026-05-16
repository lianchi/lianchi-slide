---
name: animations
description: Slidev 动画效果：v-click、v-clicks、过渡动画
---

# 动画效果

## v-click

元素在点击后显示：

```md
<v-click>

这段文字在点击后出现

</v-click>
```

指令形式：`<div v-click>点击后显示</div>`

## v-clicks

容器内的直接子元素逐个显示：

```md
<v-clicks>

- 第一项
- 第二项
- 第三项

</v-clicks>
```

## 点击顺序与范围

```md
<div v-click="3">第三个出现</div>
<div v-click="1">第一个出现</div>
<div v-click="[2, 4]">点击 2 出现，点击 4 隐藏</div>
```

## v-after

与前一个 v-click 同时出现：`<div v-after>同时出现</div>`

## 点击隐藏

```md
<div v-click.hide>点击后隐藏</div>
```

## 代码块点击高亮

````md
```ts {1|2-3|all}
const a = 1
const b = 2
const c = 3
```
````

## 过渡动画

Headmatter 全局设置：`transition: slide-left`

内置效果：`slide-left`、`slide-right`、`slide-up`、`slide-down`、`fade`、`fade-out`、`none`

每页覆盖：在 frontmatter 中设置 `transition`。

## Motion 动画

```md
<div v-motion
  :initial="{ x: -80, opacity: 0 }"
  :enter="{ x: 0, opacity: 1, transition: { delay: 200 } }">
  滑入动画
</div>
```
