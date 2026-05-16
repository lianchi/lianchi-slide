---
name: diagram-latex
description: LaTeX 数学公式
---

# LaTeX 公式

## 行内公式

```md
质能方程 $E = mc^2$ 由爱因斯坦提出。
```

## 块级公式

```md
$$
\frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$
```

## 化学公式

使用 mhchem 扩展：
```md
$$\ce{H2O -> H2 + O2}$$
```

## 注意

- 基于 KaTeX 渲染
- 支持大部分 LaTeX 数学语法
- 块级公式前后需有空行
