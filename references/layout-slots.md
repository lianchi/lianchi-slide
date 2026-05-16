---
name: layout-slots
description: 布局插槽
---

# 布局插槽

使用 `::slot-name::` 语法将内容分配到布局的不同区域。

## 双栏布局

```md
---
layout: two-cols
---

# 左侧内容

这些在左栏显示

::right::

# 右侧内容

这些在右栏显示
```

## 带标题双栏

```md
---
layout: two-cols-header
---

# 跨栏标题

::left::

左侧内容

::right::

右侧内容
```

## 默认插槽

`::default::` 指向默认内容区域：

```md
---
layout: my-layout
---

::default::

主内容

::sidebar::

侧边栏内容
```

## 自定义布局

在 `layouts/` 中创建 Vue 组件，使用 `<slot>` 定义插槽。
