---
name: frontmatter
description: 每页幻灯片的 frontmatter 配置项
---

# 每页 Frontmatter 配置

每页幻灯片独立的配置选项。

## 布局

```yaml
---
layout: center
---
```

可用布局：`default`、`center`、`cover`、`two-cols`、`two-cols-header`、`image`、`image-left`、`image-right`、`iframe`、`iframe-left`、`iframe-right`、`quote`、`section`、`fact`、`statement`、`intro`、`end`、`none`

## 背景

```yaml
---
background: /path/to/image.jpg
backgroundSize: cover
---
```

支持颜色、渐变、图片 URL。

## 类名与样式

```yaml
---
class: text-center my-class
---
```

添加 CSS 类到幻灯片容器。

## 过渡动画

```yaml
---
transition: slide-left
---
```

内置过渡效果：`slide-left`、`slide-right`、`slide-up`、`slide-down`、`fade`、`fade-out`、`none`

自定义过渡：
```yaml
---
transition: my-transition
---
```

指定进入/离开不同效果：
```yaml
---
transition:
  enter: slide-left
  leave: fade
---
```

## 点击计数

```yaml
---
clicks: 5
---
```

手动设置幻灯片的总点击步数。

## 禁用功能

```yaml
---
disabled: true
---
```

跳过该幻灯片。

## 隐藏幻灯片

```yaml
---
hide: true
---
```

在导航中隐藏但仍可访问。

## 拖拽

```yaml
---
dragPos:
  square: 100,200,150,150
---
```

存储可拖拽元素的位置。

## 缩放

```yaml
---
zoom: 0.8
---
```

缩放整个幻灯片。

## 标题

```yaml
---
title: 自定义标题
level: 2
---
```

覆盖自动检测的标题和级别。

## 预加载

```yaml
---
preload: false
---
```

禁用该幻灯片的预加载。

## 路由别名

```yaml
---
routeAlias: intro
---
```

创建幻灯片的路由别名。

## 完整示例

```yaml
---
layout: two-cols
background: '#1a1a2e'
class: text-white
transition: slide-left
clicks: 3
zoom: 0.9
---

# 标题

左侧内容

::right::

右侧内容
```
