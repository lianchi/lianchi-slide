---
name: syntax
description: Slidev 演示文稿的核心 Markdown 语法
---

# Slidev Markdown 语法

Slidev 演示文稿的核心 Markdown 语法参考。

## 幻灯片分隔

使用 `---` 分隔幻灯片，前后需有空行：

```md
# 第一页

内容

---

# 第二页

更多内容
```

## Headmatter（全局配置）

第一个 frontmatter 块用于配置整个演示文稿：

```md
---
theme: default
title: 我的演示
lineNumbers: true
---

# 第一页
```

## 每页 Frontmatter

每页幻灯片可以有独立的 frontmatter：

```md
---
layout: center
background: /image.jpg
class: text-white
---

# 居中的幻灯片
```

## 演讲者备注

幻灯片末尾的 HTML 注释会成为演讲者备注：

```md
# 我的幻灯片

内容在此

<!--
这是演讲者备注。
- 记得提到 X
- 演示该功能
-->
```

## 代码块

标准 Markdown 代码块，使用 Shiki 语法高亮：

````md
```ts
const hello = 'world'
```
````

附加功能：
````md
```ts {2,3}              // 行高亮
```ts {1|2-3|all}        // 点击式高亮
```ts {monaco}           // Monaco 编辑器
```ts {monaco-run}       // 可运行代码
```ts twoslash           // TypeScript 类型提示
```
````

## LaTeX 公式

行内公式：`$E = mc^2$`

块级公式：
```md
$$
\frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$
```

## 图表

Mermaid：
````md
```mermaid
graph LR
  A --> B --> C
```
````

PlantUML：
````md
```plantuml
@startuml
Alice -> Bob : Hello
@enduml
```
````

## Comark 语法

启用 `comark: true` 后可使用：

```md
[带样式文本]{style="color:red"}
![](/image.png){width=500px}
::component{prop="value"}
```

## 局部 CSS

样式仅作用于当前幻灯片：

```md
# 红色标题

<style>
h1 { color: red; }
</style>
```

## 导入幻灯片

```md
---
src: ./pages/intro.md
---
```

导入指定幻灯片：
```md
---
src: ./other.md#2,5-7
---
```
