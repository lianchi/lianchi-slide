---
name: editor-monaco
description: Monaco 编辑器嵌入
---

# Monaco 编辑器

在幻灯片中嵌入 VS Code 编辑器。

## 用法

````md
```ts {monaco}
const a = 1
console.log(a)
```
````

## 配置

在 headmatter 中启用：
```yaml
---
monaco: true    # 'true' | 'dev' | 'build'
---
```

- `true` — 始终启用
- `dev` — 仅开发模式
- `build` — 仅构建模式

## 差异编辑器

````md
```ts {monaco-diff}
const a = 1
~~~
const a = 2
```
````

`~~~` 分隔原始代码和修改后代码。

## 类型支持

```yaml
---
monacoTypesSource: local    # 'local' | 'cdn' | 'none'
---
```
