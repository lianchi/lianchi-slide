---
name: style-scoped
description: 局部 CSS 样式
---

# 局部 CSS

每页幻灯片的 `<style>` 标签仅作用于当前页：

```md
# 红色标题

<style>
h1 { color: red; }
</style>
```

## :deep() 穿透

```html
<style>
:deep(.slidev-layout) {
  background: #1a1a2e;
}
</style>
```

## 全局样式

在 `style.css` 或 `styles/index.css` 中定义全局样式，影响所有幻灯片。复杂项目优先使用 `styles/index.css`，必要时再由它导入多个 CSS 文件。

## UnoCSS

Slidev 内置 UnoCSS，可直接使用工具类：

```md
<div class="text-3xl font-bold text-blue-500">
  带样式文字
</div>
```
