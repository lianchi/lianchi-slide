---
name: layout-global-layers
description: 全局图层
---

# 全局图层

在所有幻灯片上方或下方添加持久内容。

## global-top.vue

在所有幻灯片上方显示：

```vue
<!-- global-top.vue -->
<template>
  <div class="absolute top-0 right-0 p-2 text-sm opacity-50">
    公司 Logo
  </div>
</template>
```

## global-bottom.vue

在所有幻灯片下方显示：

```vue
<!-- global-bottom.vue -->
<template>
  <div class="absolute bottom-0 left-0 right-0 p-2 text-center text-xs opacity-30">
    © 2024 Company
  </div>
</template>
```

## slide-top.vue / slide-bottom.vue

与 global 版本类似，但在导出时每页独立渲染（推荐用于导出场景）。

## 使用导航状态

```vue
<template>
  <div v-if="$nav.currentPage > 1" class="absolute bottom-2 right-2">
    {{ $nav.currentPage }} / {{ $nav.total }}
  </div>
</template>
```

## 注意

- `global-*` 组件在导出时只渲染一次
- 如果导出时全局图层状态有问题，改用 `slide-*` 版本
