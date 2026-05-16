---
name: syntax-frontmatter-merging
description: Frontmatter 合并规则
---

# Frontmatter 合并

当使用多文件或导入幻灯片时的 frontmatter 合并规则。

## 优先级

1. 每页幻灯片自身的 frontmatter（最高优先级）
2. 被导入文件的 headmatter
3. 主文件的 `defaults` 配置
4. 主文件的 headmatter（最低优先级）

## 示例

主文件：
```yaml
---
defaults:
  layout: default
  transition: fade
---
```

导入文件中的某页：
```yaml
---
layout: center
---
```

结果：`layout: center`（页面覆盖）+ `transition: fade`（从 defaults 继承）

## 注意

- 对象类型配置会深度合并
- 数组和基本类型会直接覆盖
