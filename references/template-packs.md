# Slidev 模板包

模板包是可复制到 Slidev 项目中的视觉资产，包含样式、布局和组件。默认情况下优先使用 Slidev 内置/官方主题；只有当用户明确要求特定视觉风格或指定某个模板包时，才启用模板包。

## 使用规则

从模板包复制资产到目标项目：

```text
assets/template-packs/<slug>/styles/index.css -> styles/index.css
assets/template-packs/<slug>/layouts/*        -> layouts/
assets/template-packs/<slug>/components/*     -> components/
assets/template-packs/<slug>/sample.slides.md -> 作为 slides.md 的结构参考
```

`slides.md` 中只写内容和组件调用，不要把模板里的完整 CSS 或 HTML 写回 `slides.md`。

## 当前模板包

| slug | 氛围与视觉 | 适用内容 | 资产路径 |
| ---- | ---------- | -------- | -------- |
| `8-bit-orbit` | 复古科技、俏皮、赛博朋克、活力；深色 CRT 网格、像素边框、霓虹粉/青/黄、星场和轨道图形 | 游戏、Web3、黑客松、复古数字感技术分享 | `assets/template-packs/8-bit-orbit/` |
| `biennale-yellow` | 杂志排版、氛围感、温暖、文化机构、海报感；暖羊皮纸底、太阳黄大色块、Instrument Serif 巨型标题、展览信息栏 | 艺术双年展、博物馆计划、展览介绍、设计会议手册 | `assets/template-packs/biennale-yellow/` |
| `block-frame` | 醒目、俏皮、图形化、清新；新粗野主义粗边框、彩色标签、硬阴影、点阵背景和倾斜装饰块 | 独立 SaaS 发布、创意机构展示、品牌重塑、非传统技术汇报 | `assets/template-packs/block-frame/` |
| `blue-professional` | 专业、现代、沉稳、可信赖；米色底、钴蓝强调、咨询式页眉、指标卡、dashboard 和条形进度 | B2B SaaS 推介、咨询交付、顾问更新、投资者报告、研究综述 | `assets/template-packs/blue-professional/` |
| `bold-poster` | 醒目、杂志排版、张扬、自信；Shrikhand 巨型标题、红黑撞色、倾斜文字、海报式 statement 和 summary highlight | 品牌宣言、创始人愿景、文化推介、强观点主题演讲 | `assets/template-packs/bold-poster/` |
| `broadside` | 杂志排版、戏剧性、张扬、报纸感；橙色环境页、超大窄体标题、黑底/橙底切换、报纸式分栏和编号 | 品牌宣言、设计演讲、中英双语幻灯片、强对比商业报告 | `assets/template-packs/broadside/` |
| `capsule` | 俏皮、现代、温暖、清新、有趣；Y2K 胶囊形状、Bodoni 标题、彩色 pill、柔和渐变和模块化圆角卡片 | 生活方式品牌、创作者作品集、DTC 发布、轻量技术演示 | `assets/template-packs/capsule/` |
| `cartesian` | 安静、考究、优雅、温暖极简；温暖纸色、Playfair Display 衬线、几何圆弧、坐标式分栏和克制注释 | 投资理念、白皮书、研究长文、画廊和文化类幻灯片 | `assets/template-packs/cartesian/` |
| `cobalt-grid` | 编辑排版、设计研究、现代主义、单色调；象牙纸底、钴蓝网格、Newsreader 斜体大标题、细 hairline 和 QR 像素块 | 设计研究简报、艺术出版物、趋势报告、建筑和学术演讲 | `assets/template-packs/cobalt-grid/` |
| `coral` | 醒目、温暖、现代、自信；上下切分的封面、珊瑚红和米色对撞、Bebas Neue 大标题、zigzag 装饰层 | 时尚、美容、生活方式品牌、创意机构凭证、温暖的技术或研究幻灯片 | `assets/template-packs/coral/` |
| `creative-mode` | 创意、自信、俏皮、设计导向；奶油纸底、粗黑边、Archivo Black 超大标题、粉绿橙黄撞色、开关海报、等距堆叠和四格统计 | 创意机构推介、设计工作室作品展示、广告提案、艺术指导评审、需要用视觉品味压住场面的技术或业务汇报 | `assets/template-packs/creative-mode/` |
| `daisy-days` | 欢快、俏皮、温暖、阳光、治愈；奶油底、Fredoka One 圆润标题、粗描边圆角卡片、雏菊和星星装饰、粉绿黄蓝的柔体彩色块 | 教育内容、儿童和家庭主题、社区工作坊、创作者作品集、需要降低距离感的内部启动会 | `assets/template-packs/daisy-days/` |
| `editorial-tri-tone` | 杂志排版、温暖、刻意、氛围感；粉、黄、酒红三色纪律，Bricolage Grotesque 粗标题，Instrument Serif 斜体点睛，胶囊词组、对半宣言页、超大统计数字和杂志卡片网格 | 时尚品牌幻灯片、生活方式媒体、艺术指导评审、三色调品牌表达、需要用排版感替代中性冷淡风的商业汇报 | `assets/template-packs/editorial-tri-tone/` |
| `grove` | 有机、考究、温暖、文艺、自然；森林绿与羊皮纸对照、Playfair Display 斜体标题、Jost 轻体正文、细线分隔、侧边栏提示和长留白 | 可持续发展、健康品牌、户外自然产品、酒庄餐厅、文艺报告，以及任何想表达沉淀而非催促的科技或商业演讲 | `assets/template-packs/grove/` |
| `long-table` | 温暖、亲密、现代、友好、小众、社交、好客；奶油纸感、暖红单色强调、Fraunces 斜体、Bricolage Grotesque 粗标题、胶囊标签、横向表格和菜单式卡片 | 私房菜、晚宴系列、创意工作室活动、会员推介，以及需要单一温暖强调色和现代杂志语气的幻灯片 | `assets/template-packs/long-table/` |
| `mat` | 温暖、现代、考究、触感、世纪中叶；深森林绿主场、暖橙点亮、Bricolage Grotesque 粗圆标题、DM Sans 正文、胶囊与矩形标签、产品式布局与静态资料面板 | 设计工作室凭证、建筑与室内品牌、陶瓷和手工艺品，以及任何希望具备世纪中叶触感而非冰冷数字质感的场景 | `assets/template-packs/mat/` |
| `monochrome` | 克制、文艺、档案感、账本感；黑白灰纸感、Jost 极轻体、Lora 斜体、账本式 chrome、细竖侧栏和像档案一样的页面节奏 | 用户研究综述、白皮书、学术和政策简报，也适合文字本身就是主角的技术或品牌幻灯片 | `assets/template-packs/monochrome/` |
| `neo-grid-bold` | 自信、有力、杂志排版、现代；灰底、荧光黄强调、粗网格分栏、Space Grotesk 大标题、黑白卡片和数据驱动的版式系统 | 设计导向的推介、创始人演讲、会议主题演讲，以及数据密集的图表或流程演示 | `assets/template-packs/neo-grid-bold/` |
| `peoples-platform` | 行动派、张扬、图形化、诚实；蓝橙红撞色、Alfa Slab One 巨字、Archivo Narrow 叙述体、DM Mono 口号标签、海报式框线和声明式分栏 | 文化评论、宣言、公民与社区幻灯片、设计演讲，以及需要用抗议海报能量代替企业级精致的场景 | `assets/template-packs/peoples-platform/` |
| `pin-and-paper` | 手工、温暖、体贴、文艺；纸张纹理、安全别针插图、手写感 Caveat、强黑线框、暖纸色底和像便签墙一样的排版 | 定性研究结果、创始人反思、长篇品牌故事，以及任何需要人情味和温度而非商业抛光感的场景 | `assets/template-packs/pin-and-paper/` |
| `pink-script` | 夜间、氛围感、奢华、表现力强；黑色夜场背景、霓虹粉、Instrument Serif 斜体巨字、Inter 细体大写、发光脚注、细粉色发丝线和胶片颗粒感 | 时尚品牌、夜生活和酒类发布、奢侈品展示，以及需要致命自信感的科技或商业推介 | `assets/template-packs/pink-script/` |
| `playful` | 温暖、平易近人、独立制作、友好；桃色暖底、Syne 大标题、Space Grotesk 正文、手绘 blob、粗糙边框、撕纸边和随意 doodle | 创作者作品集、独立产品发布、生活方式品牌，以及想显得友好有人情味的演示 | `assets/template-packs/playful/` |
| `raw-grid` | 原始、有力、能量、自信；黑白粗线、粉绿浅色块、极粗无衬线标题、硬边阴影、neobrutalist 网格和直接的标签系统 | 创始人路演、加速器演示、独立发布、数据展示、对比表和流程图 | `assets/template-packs/raw-grid/` |
| `retro-windows` | 怀旧、复古、极客、俏皮；Windows 95 窗口外壳、蓝色标题栏、像素按钮、灰色系统背景、CRT 扫描线和复古状态栏 | Y2K 美学品牌、复古游戏、90 年代氛围创作者作品集、以玩梗和怀旧为核心诉求的演示 | `assets/template-packs/retro-windows/` |
| `retro-zine` | 手工、低保真、地下、温暖复古；旧纸米棕底、绿色单色油墨、Bebas Neue 大标题、Caveat 手写标注、粗黑分割线、印刷颗粒和旋转贴纸 | 独立杂志、出版物、音乐和艺术品牌，以及想呈现 Risograph 印刷温暖感的科技或商业幻灯片 | `assets/template-packs/retro-zine/` |
| `sakura-chroma` | 复古、俏皮、卡哇伊科技、触感、产品目录；暖奶油纸、Big Shoulders Display 浓缩大标题、红粉橙绿蓝多色条、日文标签、花瓣圆形、半调纸纹和产品目录式格局 | 独立硬件品牌、音乐厂牌发行计划、复古工作室回顾，以及需要印刷产品个性和醒目色彩的幻灯片 | `assets/template-packs/sakura-chroma/` |
| `scatterbrain` | 俏皮、创意、温暖、刻意凌乱、工作坊；便利贴、软木板、Shrikhand 标题、Zilla Slab 正文、Caveat 手写、彩色纸片旋转和白板式思考痕迹 | 头脑风暴、创意工作坊、艺术指导审查，以及展示正在进行中的思考而不是抛光结论的场景 | `assets/template-packs/scatterbrain/` |
| `signal` | 机构感、值得信赖、考究、有分量；深海军蓝、暖奶油纸、Source Serif 4 标题、DM Sans 正文、IBM Plex Mono 标签、古金色斜体强调和咨询式细线系统 | 投资者宣讲、董事会演示、咨询交付、法律与政策简报，以及需要安静权威感的场景 | `assets/template-packs/signal/` |
| `soft-editorial` | 文艺、优雅、安静、古典温暖；暖奶油纸、Cormorant Garamond 大衬线、Work Sans 正文、粉柠桃鼠尾草色点、首字下沉、杂志式双栏与柔和脚注 | 杂志长篇专题、长篇品牌故事、画廊和博物馆幻灯片，以及需要周末副刊温暖感的演示 | `assets/template-packs/soft-editorial/` |
| `stencil-tablet` | 档案感、泥土气息、触感、考究、图形化；骨白纸、黑色底、Stardos Stencil 模板字、Barlow Condensed 标签、有机石板卡、泥土色和手册式图形结构 | 博物馆和文化机构幻灯片、艺术和建筑品牌、长篇研究，以及像战地手册或实体档案一样的演示 | `assets/template-packs/stencil-tablet/` |
| `studio` | 触电、醒目、图形化、设计导向、高对比度；近黑和酸黄色双场景、Barlow 900 超重标题、IBM Plex Mono 元信息、近边距排版、大字即版面、强烈品牌宣言感 | 工作室凭证、创意机构推介、品牌展示、时尚品牌工作，以及希望幻灯片本身成为强烈品牌宣言的场景 | `assets/template-packs/studio/` |
| `vellum` | 学术、文艺、考究、安静、智性；深蓝整场、暖黄色文字、Cormorant Garamond 斜体标题、DM Sans 正文、Courier Prime 注释、无反色主题和静态学术感 | 研究综述、白皮书、学术和政策简报，以及需要平静智性氛围的演示 | `assets/template-packs/vellum/` |

## 模板包选择

- 商业汇报、数据复盘、咨询交付：`blue-professional`、`signal`
- 研究综述、政策简报、学术内容：`vellum`、`monochrome`、`cartesian`
- 品牌宣言、强观点演讲：`bold-poster`、`broadside`、`peoples-platform`
- 数据密集、流程图较多：`neo-grid-bold`、`raw-grid`、`cobalt-grid`
- 创意、品牌、生活方式：`coral`、`studio`、`editorial-tri-tone`、`capsule`
- 教育、社区、轻松分享：`daisy-days`、`playful`、`scatterbrain`
- 复古、极客、游戏：`8-bit-orbit`、`retro-windows`、`sakura-chroma`

## 扩展模板包规范

新增模板包时使用以下结构：

```text
assets/template-packs/<slug>/
  manifest.json
  styles/
    index.css
  layouts/
    <布局名>.vue
  components/
    <组件名>.vue
  sample.slides.md
```

- `layouts/` 承载页面骨架，用户在 `slides.md` 中通过 `layout: <布局名>` 调用。
- `components/` 承载内嵌组件，用户在正文中以 `<组件名>` 标签调用。
- `manifest.json` 只保留选择模板所需的稳定元数据：`slug`、`name`、`visualProfile`、`bestFor`、`styleEntry`、`layouts`、`components`。
- 组件应保持内容无关，只表达可复用结构；具体文案、数据、代码仍放在 `slides.md`。

## 维护约定

模板包以人工策展为准，不再从长 HTML 模板批量生成。维护或新增模板包时：

- 先明确该模板的独特视觉签名，再设计专属 CSS 变量、组件命名和样例页面。
- 不要复用一套通用组件后只替换颜色；每个模板包至少保留 1-2 个能体现原模板气质的结构组件。
- `sample.slides.md` 只作为结构参考，应短小、可复制，不承担完整演示内容。
- 更新模板包后同步更新本索引。

### 架构核心规则

模板包的后续维护和新增时必须遵守：

- **暗黑模式防污染**：`.slidev-layout` 的 `background` 和 `color` 必须加 `!important`；组件中需要确保文字可见时也应显式设置颜色并加 `!important`。
- **统一变量命名**：所有 CSS 变量使用 `--theme-*` 前缀（如 `--theme-bg`、`--theme-ink`、`--theme-display`），不使用模板缩写前缀（如 `--sd-*`、`--vl-*`）。
- **严禁视口单位**：字号和盒子尺寸不得使用 `vw`/`vh`，必须用 `px` 或 `%`。Slidev 的缩放机制会导致视口单位产生二次放大。
- **零废弃原则**：每个模板包只包含渲染示例所必需的最小代码集，未使用的变量、样式类、组件和图片必须删除。
