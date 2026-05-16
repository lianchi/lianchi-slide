---
name: syntax-comark
description: Comark 增强语法
---

# Comark 语法

启用后支持属性语法和组件语法。

## 启用

```yaml
---
comark: true
---
```

## 行内属性

```md
[红色文字]{style="color:red"}
[加粗蓝字]{.font-bold style="color:blue"}
```

## 图片属性

```md
![](/image.png){width=500px}
![](/photo.jpg){.rounded-xl .shadow-lg}
```

## 组件语法

```md
::component-name{prop="value"}
内容
::
```

## 代码标签页

需要 comark 启用：

```md
::code-group

```ts [TypeScript]
const a: number = 1
```

```py [Python]
a: int = 1
```

::
```
