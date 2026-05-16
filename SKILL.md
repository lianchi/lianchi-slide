---
name: lianchi-slide
description: >-
  使用 Slidev 制作幻灯片。当用户请求「制作PPT」「制作幻灯片」「做演示文稿」「生成slides」
  「做一套分享/汇报/课程/路演/研究综述」「把某内容/文档/链接改成HTML/PDF格式的幻灯片」
  「美化、重构、调整已有 slides.md」时触发。支持从一句模糊需求、主题描述、简短材料、
  Markdown 文档或 URL 内容生成可演讲的 Slidev 项目，并构建为 HTML（默认）、PDF 或 PPTX
  格式输出。也支持对已有 Slidev 项目进行迭代修改。
---

# Lianchi Slide

基于 Slidev（Vite + Vue + Markdown）的幻灯片制作技能。核心目标不是生成一个很长的 HTML，
而是生成一套可演讲、可维护、可继续编辑的 Slidev 项目。

## 核心原则

- `slides.md` 只承载演讲路径、页面分隔、标题、短正文、代码块和少量组件调用。
- 如果使用内置主题，尽量不写或少写自定义 CSS，避免破坏内置布局导致溢出或字体过大/过小；如果必须复用结构，按需创建具有实际业务意义的组件。
- 如果经过判断后需要启用模板包，视觉系统由模板包自带的 `styles/index.css` 和 `layouts/` 接管。不要把大段 CSS、完整 HTML 模板或重复页面骨架塞进 `slides.md`。
- 普通 8-14 页演示的 `slides.md` 宜控制在 250-450 行；超过 500 行时必须优先拆出样式、组件或子文档。
- 用户只给模糊主题时，主动补齐受众、场景、叙事角度和默认页数；只有缺少不可替代的事实材料或输出格式会显著影响工作量时才追问。

## 工作流程

### 第一步：判断任务与输出

识别输入类型：

- **简短描述或模糊需求**：如果需要，先通过 Web 搜索获取核心事实与知识点。拿到内容后，**务必先做结构化梳理**，再将其转换为 `slides.md`。绝不能把长篇大论直接塞入单页，必须将其拆解为清晰的演讲短句、列表、代码或图表。
- **已有 Markdown 文档**：将文档内容提炼并转换为符合 Slidev 规范的 Markdown。
- **URL 内容**：先获取 URL 内容，再筛选成演示结构。
- **已有 Slidev 项目**：保留当前结构和依赖，按用户目标修改内容、样式、组件或导出流程。
- **迭代修改**：只改用户指定或明显相关的局部文件。

模糊需求的默认假设：

- 没有指定受众时，按“对主题有兴趣但不一定熟悉细节的专业听众”处理。
- 没有指定用途时，按“5-25 分钟口头分享”处理。
- 没有指定风格时，优先使用 Slidev 内置/官方主题与内置布局；技术和研究内容优先清晰可信，品牌和创意内容可更有表现力。
- 没有给足事实材料时，不编造数据、案例或引文；用占位符或明确标注“待补充”。

默认规模判断：

- 简短主题：默认 6-10 页。
- 常规分享、课程、汇报：默认 8-14 页。
- 复杂技术讲解或研究综述：默认 12-18 页。
- 长文档或资料堆叠：先压缩成提纲；若主题不清，询问重点。

目标导出格式：

- 用户未指定时输出 HTML。
- 用户明确要求 PDF 时再导出 PDF。
- PPTX 只在用户明确要求时导出，因为 Slidev 导出的 PPTX 通常不适合做精细编辑源。

### 第二步：页面与大纲规划

生成 `slides.md` 前，必须先在内部规划好整个演示的**叙事节奏与页面结构**。优秀的幻灯片是设计出来的，不是文字堆砌出来的。

1. **叙事逻辑主线**：
   - 明确整个分享的起点（痛点/背景）、转折（核心机制/新方案）和落点（收益/总结）。
   - 将内容拆解为多个逻辑清晰的小节，不为了凑页数而发散，也不要把复杂的技术原理论述全塞进一页。

2. **为每页分配明确的“页面类型”与“布局（Layout）”**：
   - 规划时就要想好每页采用什么版式。请参考 `references/core-layouts.md` 进行查看。常见的页面映射：
     - **封面/结尾** -> `layout: cover` / `layout: center`
     - **目录/过渡** -> `layout: section` / `layout: statement`
     - **图文/对比** -> `layout: two-cols-header` / `layout: image-right`
     - **大数字/金句** -> `layout: fact` / `layout: quote`
   - 确保整套幻灯片的版式有变化、有呼吸感，不要全是单调的 `layout: default` 纯文本列表。

3. **控制信息密度（极简原则）**：
   - 每页**只表达一个核心判断句或动作句**，标题不超过 30 个中文字符。
   - 正文原则上**不超过 150 个中文字符**。绝对禁止大段文字！将长段落拆解为简短的要点列表（Bullet points）、对比表格或流程图。
   - 演讲时需要口述的补充信息，必须写在每页底部的 `<!-- 备注内容 -->` 中供演讲者视图使用，而不是挤在幻灯片页面上。

4. **利用 Slidev 的高级表现力**：
   - 在动笔前，**务必阅读并参考本 SKILL 末尾列出的 `references/` 核心文档**（特别是布局 `core-layouts`、内置组件 `core-components`、动画 `core-animations`、代码展示和图表等）。
   - 基于内容主题选择表现手法，比如涉及代码演进优先用 `magic-move`，步骤讲解用 `v-click`，复杂逻辑用 `mermaid`。尽可能利用 Slidev 优秀的 Web 原生表现力，避免产出死板的纯文本 PPT。

### 第三步：优先内置主题，按需启用模板包

#### 使用内置/官方主题

如果不指定风格，默认使用 Slidev 内置/官方主题与内置布局（如 `default`、`seriph` 等），以满足可讲述性。**注意：此时严禁随意生成 `styles/index.css` 去覆盖默认样式**（特别是调整字号、边距等），这往往会导致排版溢出或不协调。如果用户有要求，你可以增加少量必要的 css 样式或自定义 vue 组件以支撑业务需要，但要克制。

#### 使用模板包

当用户明确提出以下任一条件时，**必须启用 `template-packs`，并从模板库中匹配合适的模板，严禁自行从零捏造大段 CSS 样式**：

- 明确指定某个模板包（例如 `capsule`、`studio`）。
- 提出了特定的视觉风格要求（如“专业权威感”、“极简设计”、“科技感”等）。
- 明确要求强品牌化。
- 已有项目本身就是基于模板包资产演进。

启用模板包时，再阅读 `references/template-packs.md` 并复制资产：

```text
assets/template-packs/<slug>/styles/index.css -> styles/index.css
assets/template-packs/<slug>/layouts/*        -> layouts/
assets/template-packs/<slug>/components/*     -> components/
assets/template-packs/<slug>/sample.slides.md -> 作为 slides.md 的结构参考
```

选择模板包时看三个维度：

- **内容类型**：技术分享、商业汇报、研究综述、课程教学、产品发布。
- **页面能力**：是否支持数据页、对比页、代码页、流程页、引用页、结尾页。
- **情绪基调**：专业、权威、学术、活泼、海报感、复古等。

选择后至少查看该模板包的 `manifest.json` 和 `sample.slides.md`，重点关注 `manifest.json` 中的 `layouts` 和 `components` 数组——前者决定 `slides.md` 中每页的 `layout: xxx` 可选值，后者决定正文中可调用的组件名；
只把样例当结构参考，不复用样例文案。

**注意：资产适配与排版规范：**
1. **防溢出提示**：虽然模板包的标题（`h1`、`h2`）字号已预先优化过，但在生成 `slides.md` 时仍应精简标题长度。如果标题仍然很长且容易导致内容溢出，允许在 `styles/index.css` 中追加极少量 CSS 覆盖字号设置。
2. **布局清理**：如果你在实例化后发现仍有干扰正文的固定 Label 或装饰，可以手动在 `layouts/*.vue` 中将其移除。
3. **严守 Markdown 语法细节**：在 `slides.md` 中编写代码块（```` ``` ````）时，**必须确保代码块与其上一行文本之间至少有一个空行**，否则会导致 Slidev 渲染异常。
4. 如果用户提出了特殊设计意图，在确保不破坏整体布局的前提下，再按用户要求谨慎添加局部样式。

#### 自定义样式系统

当用户明确描述了一套视觉风格，但**既不属于 Slidev 内置/官方主题，也无法从现有模板包中匹配**时（例如"仿 Apple 发布会风格""极简主义铅笔手绘感"等），允许从零编写自定义样式系统。

遵循与模板包相同的三层分离：`styles/index.css`（母版）、`layouts/*.vue`（布局结构）、`slides.md` 正文（内容），不要把大段 CSS 直接塞进 `slides.md` 的 `<style>` 标签。可以参考 `assets/template-packs/` 中的任一实际模板包的文件作为起点改写。

**`styles/index.css` 必须按以下四段式顺序编写：**

1. **字体导入**：`@import url("https://fonts.googleapis.com/...")`
2. **CSS 变量**：统一用 `--theme-*` 前缀（`--theme-bg`、`--theme-fg`、`--theme-primary`、`--theme-accent`、`--theme-surface`、`--theme-muted`、`--theme-display`、`--theme-body`、`--theme-mono`）。
3. **全局基底**：`.slidev-layout { position: relative; padding: 0 !important; overflow: hidden; background: ...; color: ...; }` 以及按需挂在 `::before`/`::after` 上的特色背景装饰。
4. **Markdown 元素全覆盖**（缺失会导致样式断裂）：必须为 `h1`/`h2`/`h3`（含 `margin`、`line-height`）、`p`、`strong`、`em`、`ul`/`ol`/`li`/`li::marker`、`blockquote` + `blockquote p`（需重置 `max-width: none; margin: 0`）、行内 `code`、`.slidev-layout pre`、`.slidev-layout pre code`（重置背景为 `transparent`）逐一定义颜色和字号。

**`layouts/` 至少提供 `cover.vue`、`default.vue`、`center.vue` 三个文件。** 每个 layout 的根元素必须设：

```css
position: relative;
z-index: 1;      /* 盖住母版 ::before/::after 装饰层 */
height: 100%;
padding: 48px 60px;  /* 整套风格统一使用相同的基础 padding */
```

编写时必须注意以下关键禁忌：

- **禁用 `vw`/`vh` 做字号或尺寸**：Slidev 先解析 `vw/vh` 再 `transform: scale()` 放大画布，会造成二次放大溢出，一律改用 `px`/`%`/`em`（参考：`10vw ≈ 98px`，`10vh ≈ 55px`）。
- **`background`/`color` 加 `!important`**：防止深色模式下 Slidev 注入 `.dark` 类污染自定义背景。
- **`p` 的 `max-width` 不在母版里设**：由各 layout 通过 `:deep(p)` 按需设置。
- **`::before`/`::after` 装饰层设 `z-index: 0`，layout 根元素设 `z-index: 1`**：确保内容永远在装饰层之上。
- **极端排版效果（如海报大字、全大写）下放到 layout 的 `<style scoped>`**：避免全局污染所有页面。

### 第四步：项目结构

新建项目文件夹命名为 `slides-<topic>`。推荐结构：

```text
slides-<topic>/
  slides.md
  package.json
  styles/
    index.css        # 【仅在使用 template-pack 复制样式或有明确自定义样式需求时创建，默认主题无需创建】
  components/
    # 【仅当幻灯片中确实需要特定交互或复杂结构（如 Timeline.vue, DataCard.vue 等）时才创建有意义的组件。绝不要创建雷同且无意义的占位组件】
  snippets/
    example.ts
```

`slides.md` headmatter 示例：

```yaml
---
theme: default # 或 seriph 等内置/官方主题
title: 演示标题
transition: fade
highlighter: shiki
lineNumbers: true
aspectRatio: 16/9
---
```

全局样式写在 `styles/index.css`，Slidev 会自动加载。对于内置主题，一般不需要 `index.css`。只有极少量、一次性的页面样式才放在单页 `<style>` 中。

### 第五步：初始化与构建

前置检查：

- `node -v` 必须 >= 20.12.0。
- 包管理器优先级：`pnpm` > `yarn` > `npm`，使用实际检测到的工具替换命令。

初始化：

```bash
npm init -y
npm i -D @slidev/cli @slidev/theme-default
```

如果明确选择了其他内置/官方主题，例如 `seriph`，再安装对应主题包，例如 `@slidev/theme-seriph`。

`package.json` scripts：

```json
{
  "scripts": {
    "dev": "slidev slides.md",
    "build": "slidev build slides.md --out dist",
    "export": "slidev export slides.md"
  }
}
```

构建：

- HTML：`npm run build`
- PDF：安装 `playwright-chromium` 后执行 `npx slidev export slides.md --output slides.pdf`
- PPTX：`npx slidev export slides.md --format pptx --output slides.pptx`

### 第六步：交付前 QA

生成 `slides.md` 不是结束。交付前必须检查：

- 内容：每页只有一个中心，标题是判断句或动作句。
- 密度：没有长段落，没有像文档一样密集的页面。
- 结构：重复排版已组件化，`slides.md` 没有大段 CSS。
- 视觉：标题层级、代码字号、颜色对比、留白都正常，确保没有内容溢出，没有样式紊乱。
- 节奏：`v-click` 符合演讲呼吸，不为炫技而添加动画。
- 构建检查：确保 `package.json` 和相关依赖结构正确。**切勿主动运行 `npm run dev` 或在后台启动服务**，避免占用系统资源和阻断对话。

交付时，**仅用文字告诉用户**如何本地启动预览（如执行 `npm run dev`）。最好是生成 README.md 文档，作为使用说明。

## 参考文档

### 模板与资产

| 主题   | 说明                               | 参考                                           |
| ------ | ---------------------------------- | ---------------------------------------------- |
| 模板包 | 资产化模板包的选择、复制和扩展方式 | [template-packs](references/template-packs.md) |

### Slidev 核心

| 主题     | 说明                                  | 参考                                               |
| -------- | ------------------------------------- | -------------------------------------------------- |
| 核心语法 | 幻灯片分隔、frontmatter、备注、代码块 | [core-syntax](references/core-syntax.md)           |
| 动画效果 | v-click、v-clicks、过渡动画           | [core-animations](references/core-animations.md)   |
| 全局配置 | Headmatter 全局配置项                 | [core-headmatter](references/core-headmatter.md)   |
| 页面配置 | 每页 Frontmatter 配置项               | [core-frontmatter](references/core-frontmatter.md) |
| CLI 命令 | dev、build、export 等命令             | [core-cli](references/core-cli.md)                 |
| 内置组件 | 内置 Vue 组件                         | [core-components](references/core-components.md)   |
| 布局系统 | 内置幻灯片布局                        | [core-layouts](references/core-layouts.md)         |
| 导出     | PDF、PPTX、PNG 导出选项               | [core-exporting](references/core-exporting.md)     |
| 部署托管 | 构建与部署到各平台                    | [core-hosting](references/core-hosting.md)         |

### 常用功能

#### 代码展示

| 功能            | 用法                                  | 参考文档                                                       |
| --------------- | ------------------------------------- | -------------------------------------------------------------- |
| 行高亮          | `` ```ts {2,3} ``                     | [code-line-highlighting](references/code-line-highlighting.md) |
| 点击式高亮      | `` ```ts {1                           | 2-3                                                            | all} `` | [code-line-highlighting](references/code-line-highlighting.md) |
| 行号            | `lineNumbers: true` 或 `{lines:true}` | [code-line-numbers](references/code-line-numbers.md)           |
| 可滚动代码      | `{maxHeight:'100px'}`                 | [code-max-height](references/code-max-height.md)               |
| 代码标签页      | `::code-group`（需 `comark: true`）   | [code-groups](references/code-groups.md)                       |
| Monaco 编辑器   | `` ```ts {monaco} ``                  | [editor-monaco](references/editor-monaco.md)                   |
| 运行代码        | `` ```ts {monaco-run} ``              | [editor-monaco-run](references/editor-monaco-run.md)           |
| 代码动画        | ````md magic-move ````                | [code-magic-move](references/code-magic-move.md)               |
| TypeScript 类型 | `` ```ts twoslash ``                  | [code-twoslash](references/code-twoslash.md)                   |
| 导入代码片段    | `<<< @/snippets/file.js`              | [code-import-snippet](references/code-import-snippet.md)       |

#### 图表与公式

| 功能          | 用法                      | 参考文档                                           |
| ------------- | ------------------------- | -------------------------------------------------- |
| Mermaid 图表  | `` ```mermaid ``          | [diagram-mermaid](references/diagram-mermaid.md)   |
| PlantUML 图表 | `` ```plantuml ``         | [diagram-plantuml](references/diagram-plantuml.md) |
| LaTeX 公式    | `$inline$` 或 `$$block$$` | [diagram-latex](references/diagram-latex.md)       |

#### 布局与样式

| 功能       | 用法                                  | 参考文档                                                   |
| ---------- | ------------------------------------- | ---------------------------------------------------------- |
| 画布尺寸   | `canvasWidth`、`aspectRatio`          | [layout-canvas-size](references/layout-canvas-size.md)     |
| 缩放幻灯片 | `zoom: 0.8`                           | [layout-zoom](references/layout-zoom.md)                   |
| 缩放元素   | `<Transform :scale="0.5">`            | [layout-transform](references/layout-transform.md)         |
| 布局插槽   | `::right::`、`::default::`            | [layout-slots](references/layout-slots.md)                 |
| 局部 CSS   | `<style>` 标签                        | [style-scoped](references/style-scoped.md)                 |
| 全局图层   | `global-top.vue`、`global-bottom.vue` | [layout-global-layers](references/layout-global-layers.md) |
| 图标       | `<mdi-icon-name />`                   | [style-icons](references/style-icons.md)                   |

#### 动画与交互

| 功能     | 用法                                | 参考文档                                                       |
| -------- | ----------------------------------- | -------------------------------------------------------------- |
| 点击动画 | `v-click`、`<v-clicks>`             | [core-animations](references/core-animations.md)               |
| 手绘标记 | `v-mark.underline`、`v-mark.circle` | [animation-rough-marker](references/animation-rough-marker.md) |

#### 语法扩展

| 功能             | 用法                                   | 参考文档                                                               |
| ---------------- | -------------------------------------- | ---------------------------------------------------------------------- |
| Comark 语法      | `comark: true` + `{style="color:red"}` | [syntax-comark](references/syntax-comark.md)                           |
| 导入幻灯片       | `src: ./other.md`                      | [syntax-importing-slides](references/syntax-importing-slides.md)       |
| 合并 frontmatter | 主文件优先                             | [syntax-frontmatter-merging](references/syntax-frontmatter-merging.md) |
