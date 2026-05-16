---
name: diagram-mermaid
description: Mermaid 图表
---

# Mermaid 图表

````md
```mermaid
graph LR
  A[开始] --> B{判断}
  B -->|是| C[执行]
  B -->|否| D[结束]
```
````

支持所有 Mermaid 图表类型：流程图、时序图、类图、甘特图等。

## 主题

```mermaid {theme: 'dark'}
graph LR
  A --> B
```

## 缩放

```mermaid {scale: 0.8}
graph LR
  A --> B
```
