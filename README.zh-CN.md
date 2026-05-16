# lianchi-slide

[English README](README.md)

`lianchi-slide` 是一个用于制作 Slidev 幻灯片的 Agent Skill。

它的目标不是生成很长、很难维护的一次性 HTML，而是把演示文稿做成一个可预览、可构建、可导出、可继续修改的小型 Slidev 项目：用 Markdown 承载内容，用 Vue 扩展表现力，用模板包提供视觉差异化。

## 它解决什么问题

传统 PPTX 文件可以编辑，但对代码演示、版本管理和 AI 迭代不够友好。纯 HTML 幻灯片视觉上限很高，但源码常常过长，结构和样式混在一起，后续很难精确修改。

`lianchi-slide` 选择使用 [Slidev](https://sli.dev/) 作为核心引擎：`slides.md` 保持简洁、可读、适合 Git 管理；Slidev 负责代码高亮、点击动画、演讲者备注、图表、公式、布局、Vue 组件和导出部署能力。

简单说：Markdown 负责“好改”，Web 负责“好看”。

## 能做什么

这个 skill 支持几类输入：

- 只有一个简短主题，例如“做一个介绍 Vue Vapor Mode 的 PPT”；
- 已有 Markdown 文档，希望转成演示文稿；
- 一个 URL，希望把网页内容整理成 slides；
- 已有 `slides.md` 或 Slidev 项目，希望局部修改、美化或重构。

它尤其适合技术分享、开源项目介绍、框架和工具链讲解、工程实践复盘、API 设计说明、开发者产品演示、研究综述和内部培训。

用户未指定格式时，默认输出 HTML；用户明确要求时，再导出 PDF 或 PPTX。

## 用法示例

在支持 Agent Skill 的环境中，直接让代理使用 `lianchi-slide` 即可：

```text
用 lianchi-slide 做一个 12 页左右的 Vue Vapor Mode 技术分享。
受众是前端工程师，重点讲心智模型和取舍。
```

```text
把这篇 Markdown 文档转成 Slidev 演示文稿。
适合 20 分钟内部分享，保留讲稿备注。
```

```text
根据这个 URL 做一套 slides。
风格要专业、偏研究汇报，默认导出 HTML。
```

```text
调整现有 slides.md。
减少每页文字密度，优化章节过渡，并补充必要的 speaker notes。
```

如果你需要特殊视觉风格，也可以直接说明：

```text
做一个 Java Spark Structured Streaming 的技术培训 PPT。
受众是后端工程师，重点讲 micro-batch、watermark 和 checkpoint。
视觉上要有专业感和权威感。
```

## 工作方式

`lianchi-slide` 本质上是一份面向 Agent 的演示文稿工作流。

它通常会按以下顺序工作：

1. 判断输入类型：主题、Markdown、URL，还是已有 Slidev 项目。
2. 在信息不足时补齐默认假设：受众、用途、叙事角度和页数。
3. 先规划整套演示的叙事节奏和页面结构，再生成 `slides.md`。
4. 控制每页信息密度，每页只表达一个核心判断或动作。
5. 对代码、流程、对比和复杂逻辑，优先使用 Slidev 原生能力。
6. 根据需求选择视觉路线：默认使用内置主题；有明确风格时匹配模板包；现有模板无法覆盖时，再搭建自定义样式系统。
7. 交付前检查内容密度、排版溢出、视觉层级、动画节奏和构建配置。

## 模板包

`lianchi-slide` 内置了 30+ 套模板包，位于：

```text
assets/template-packs/
```

每个模板包通常包含：

- `styles/index.css`：整套视觉系统；
- `layouts/*.vue`：页面布局；
- `components/*.vue`：可复用的幻灯片组件；
- `sample.slides.md`：结构示例；
- `manifest.json`：声明可用布局和组件。

启用模板包时，Agent 会将对应的样式、布局和组件复制到生成的 Slidev 项目中。这样 `slides.md` 仍然保持干净，只承载内容、页面分隔、短文本、代码块和少量组件调用。

## 项目结构

生成的演示项目通常采用这样的结构：

```text
slides-<topic>/
  slides.md
  package.json
  styles/
    index.css
  layouts/
  components/
  snippets/
```

如果只是使用 Slidev 内置主题，通常不需要 `styles/`、`layouts/` 和 `components/`。

## 本地开发

生成的 Slidev 项目一般会包含类似脚本：

```json
{
  "scripts": {
    "dev": "slidev slides.md",
    "build": "slidev build slides.md --out dist",
    "export": "slidev export slides.md"
  }
}
```

常用命令：

```bash
npm run dev
npm run build
npx slidev export slides.md --output slides.pdf
npx slidev export slides.md --format pptx --output slides.pptx
```

建议使用 Node.js `20.12.0` 或更高版本。

## 仓库结构

```text
.
├── SKILL.md
├── assets/
│   └── template-packs/
├── references/
├── README.md
└── README.zh-CN.md
```

其中：

- `SKILL.md` 是 Agent Skill 的核心说明；
- `references/` 是 Slidev 常用能力的简明参考；
- `assets/template-packs/` 是可复用的视觉模板库。

## 致谢

`lianchi-slide` 基于 [Slidev](https://sli.dev/) 构建。Slidev 以 Markdown、Vite 和 Vue 为基础，为技术演示提供了非常好的表达空间。大大的感谢！

模板包思路参考了 Web 幻灯片模板生态，也受到 [zarazhangrui/beautiful-html-templates](https://github.com/zarazhangrui/beautiful-html-templates) 的启发。
