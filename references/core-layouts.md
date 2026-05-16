---
name: layouts
description: Slidev 内置幻灯片布局
---

# 内置布局

## cover 封面

```yaml
---
layout: cover
background: /image.jpg
---
```

用于标题页/封面页。内容居中显示。

## center 居中

```yaml
---
layout: center
---
```

内容水平和垂直居中。

## default 默认

标准布局，内容从左上角开始。

## two-cols 双栏

```yaml
---
layout: two-cols
---

# 左侧标题

左侧内容

::right::

右侧内容
```

## two-cols-header 带标题双栏

```yaml
---
layout: two-cols-header
---

# 跨栏标题

::left::
左侧内容

::right::
右侧内容
```

## image 图片

```yaml
---
layout: image
image: /photo.jpg
---
```

全屏图片背景，内容叠加其上。

## image-left / image-right 图文

```yaml
---
layout: image-left
image: /photo.jpg
---
```

图片占一侧，文字占另一侧。

## iframe / iframe-left / iframe-right 嵌入

```yaml
---
layout: iframe
url: https://sli.dev
---
```

嵌入网页。`iframe-left`/`iframe-right` 为半屏嵌入。

## quote 引用

```yaml
---
layout: quote
---

"引用文字"

— 作者
```

## section 章节

```yaml
---
layout: section
---

# 第二部分
```

章节分隔页，大标题居中。

## fact / statement 数据/声明

```yaml
---
layout: fact
---

# 100%
覆盖率
```

用于展示关键数据或声明。

## intro 介绍

```yaml
---
layout: intro
---

# 演讲者名
## 职位 @ 公司
```

## end 结束

```yaml
---
layout: end
---

# 谢谢！
```

## none 无布局

```yaml
---
layout: none
---
```

完全空白，适合自定义布局。

## 自定义布局

在 `layouts/` 目录中创建 Vue 组件即可覆盖或新增布局。
