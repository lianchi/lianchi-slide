---
name: syntax-importing-slides
description: 导入外部幻灯片
---

# 导入幻灯片

## 导入整个文件

```md
---
src: ./pages/intro.md
---
```

## 导入指定幻灯片

```md
---
src: ./other.md#2,5-7
---
```

`#2,5-7` 表示导入第 2 页和第 5-7 页。

## 多文件组合

```md
---
title: 我的演示
---

# 封面

---
src: ./chapter1.md
---

---
src: ./chapter2.md
---
```

## Frontmatter 合并

导入的幻灯片会继承主文件的默认 frontmatter。导入文件中的 frontmatter 优先级更高。

## 注意

- 导入路径相对于当前文件
- 导入的文件不需要 headmatter
- 支持递归导入
