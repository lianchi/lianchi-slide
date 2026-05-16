---
name: exporting
description: 将演示文稿导出为 PDF、PPTX、PNG 或 Markdown
---

# 导出幻灯片

将演示文稿导出为 PDF、PPTX、PNG 或 Markdown。

## 浏览器导出

访问 `http://localhost:3030/export`：
- 选择格式和选项
- 预览并下载

## 命令行导出

需要安装 playwright：
```bash
npm install -D playwright-chromium
```

### PDF 导出

```bash
slidev export
slidev export --output my-slides.pdf
```

### PowerPoint 导出

```bash
slidev export --format pptx
```

### PNG 导出

```bash
slidev export --format png
slidev export --format png --range 1-5
```

### Markdown 导出

```bash
slidev export --format md
```

## 导出选项

### 包含点击步骤

将每个点击步骤导出为单独页面：
```bash
slidev export --with-clicks
```

### 暗色模式

```bash
slidev export --dark
```

### 幻灯片范围

```bash
slidev export --range 1,4-7,10
```

### 目录

PDF 带可点击大纲：
```bash
slidev export --with-toc
```

### 超时时间

用于渲染较慢的幻灯片：
```bash
slidev export --timeout 60000
```

### 等待时间

导出前等待：
```bash
slidev export --wait 2000
```

### 等待条件

```bash
slidev export --wait-until networkidle   # 默认
slidev export --wait-until domcontentloaded
slidev export --wait-until load
slidev export --wait-until none
```

### 透明背景

```bash
slidev export --omit-background
```

### 自定义浏览器

```bash
slidev export --executable-path /path/to/chrome
```

## Headmatter 选项

```yaml
---
exportFilename: my-presentation
download: true              # 构建后添加下载按钮
export:
  format: pdf
  timeout: 30000
  withClicks: false
---
```

## 构建含 PDF 下载

在 Headmatter 中启用 `download: true`，构建时会自动生成 PDF 并在页面中添加下载按钮。

也可以跳过生成，直接指向已有 PDF：

```yaml
---
download: 'https://example.com/my-talk.pdf'
---
```

CLI 方式：`slidev build --download`，可附带 `--with-clicks`、`--timeout` 等导出参数。


## 故障排查

### 内容缺失

增加等待时间：
```bash
slidev export --wait 3000 --timeout 60000
```

### 全局图层状态错误

使用 `--per-slide` 或用 `slide-top.vue` 替代 `global-top.vue`。

### Emoji 显示异常

使用系统字体或在服务器上安装 emoji 字体。

### CI/CD 导出

安装 playwright 浏览器：
```bash
npx playwright install chromium
```
