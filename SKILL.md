---
name: text-to-deck-methodology
version: 1.2.0
description: A 10-step methodology for transforming raw text materials (docx/notes/research) into consulting-grade presentation decks, including AI image generation timing & technique, rich data visualization specifications, and deck-type-aware visual strategy. Use when the user needs to produce a structured, narrative-driven deck from unstructured source material.
description_zh: 从原始文字材料（docx/笔记/调研）产出咨询级 PPT 的 10 步方法论，含丰富图表规范与 deck 类型感知视觉策略。当用户需要把非结构化文字转化为有叙事、有数据、有视觉冲击的高质量 deck 时使用。
category: content-creation
install_source: user
name_zh: 文字转幻灯片方法论
---

# Text-to-Deck Methodology

When the user needs to **transform raw text materials into a high-quality presentation deck**, use this skill. It provides a battle-tested 10-step pipeline covering information extraction, narrative design, visual treatment, and validation.

This skill is **methodology**, not a tool — apply each step as a checklist when planning and executing deck creation. Combine with AI Slides MCP tools (or any slide-authoring tool) for execution.

## When to Use

- User provides docx/markdown/notes/web pages and wants a deck
- User asks "make a presentation about X" with raw research material
- User needs consulting-grade analysis decks (current state diagnosis, strategy proposals, project reviews)
- Output target is management/board/client audience requiring narrative quality

## Core Principle

**"好 PPT 不是'美化文字'，而是把信息按受众的认知节奏重新编排。"**

Information extraction + narrative design (Steps 1-5) determines 70% of final quality. Visual execution (Steps 6-10) is craft, not strategy. Never skip the upstream thinking.

---

## Deck Type Decision Gate（新增 · 视觉策略分叉点）

在读取源材料后、进入 Step 5 之前，必须先判断 deck 类型。类型决定视觉资源分配策略。

| Deck 类型 | 特征 | 视觉策略 | image budget |
|-----------|------|----------|--------------|
| **分析/诊断型** (Analysis) | 数据密集、对比分析、现状诊断、战略建议 | 数据图表 + 表格 + badge + 时间线为主，**零 AI 概念图** | 0（封面可选 hero） |
| **品牌/愿景型** (Vision) | 故事驱动、情绪渲染、品牌传达、发布会 | AI hero image + 概念插图 + 大色块氛围 | 高 |
| **培训/教育型** (Training) | 知识点拆解、流程讲解、操作指南 | 流程图 + 示意图 + 轻量图标 | 低 |
| **营销/获客型** (Marketing) | 产品卖点、客户案例、转化驱动 | AI 场景图 + 客户证言卡片 + CTA 醒目 | 中 |

**Hard rule**：
- 如果判定为 **Analysis**，直接跳过 Step 7 的 AI 配图全流程（7.2-7.4 不适用），改为 "Data Visualization Planning"。
- 如果判定为 **Vision / Marketing**，按原有 7.1-7.5 执行 AI 配图。
- 如果用户未明确类型，默认为 **Analysis**（咨询级 deck 的默认假设）。

---

## The 10-Step Pipeline

### Step 1 · 信息提取（Source → Structured Data）

Convert raw materials into structured data before any visual work.

- **Tools**: `python-docx` for .docx, `pandas` for tables, `markdown` parsers, web scrapers
- **Action**: Extract every table, list, paragraph; classify by dimension (e.g., per company, per metric, per time period)
- **Output**: A consistent schema across all sources, e.g., `{ entity, budget, headcount, systems[], pain_points[] }`
- **Best practice**: Consolidate into a master markdown comparison table — this is the foundation for every downstream decision
- **Anti-pattern**: Reading docs and immediately writing slides. You will miss patterns and double-count.

### Step 2 · 信息密度评估（Density Assessment）

Decide deck size BEFORE writing anything.

- **Key metrics**: Number of core data points, comparison dimensions, required charts
- **Rule of thumb**: 1 core argument + 3-5 supporting data points per page
- **Sizing formula**: `entities × dimensions ÷ 3` ≈ page count for content section
- **Common ranges**: 10-15 pages = pitch; 20-30 pages = analysis report; 40+ pages = comprehensive review

### Step 3 · 受众定位（Audience Targeting）

Determine the entire tone and density of the deck.

Ask three questions:
1. **Who reads it?** (executive / technical / client / public)
2. **What conclusion do they need?** (decision / understanding / persuasion)
3. **Who has decision authority?** (this person's preferences override everything)

Mappings:
- **Executive** → Inverted pyramid, conclusion-first, hero metrics, minimal text
- **Technical** → Data-dense, tables, detailed footnotes
- **Client** → Story-driven, visual impact, brand-aligned
- **Public** → Big visuals, simple language, no jargon

### Step 4 · 叙事框架选型（Narrative Framework — MOST CRITICAL）

You are not stacking pages. You are choosing a narrative model.

| Framework | Structure | Best For |
|-----------|-----------|----------|
| **Pyramid** | Why → What → So What → Now What | Consulting / analysis reports |
| **SCQA** | Situation → Complication → Question → Answer | Proposals / persuasive decks |
| **STAR** | Situation → Task → Action → Result | Project retrospectives |
| **AIDA** | Attention → Interest → Desire → Action | Product launches / marketing |
| **Hero Journey** | Problem → Stakes → Solution → Transformation | Storytelling / vision decks |

The choice determines section ordering, transition logic, and where the "ask" lands.

### Step 5 · 大纲设计（Outline First, Never Skip）

Every slide MUST have three fields:

```yaml
title:    一句话能讲清楚（≤15 字）
purpose:  为什么这页存在 — 删掉会缺什么
layout:   哪种布局最适合（见下方 Layout 枚举）
```

**扩充后的 Layout 变体库**：

| Layout 变体 | 用途 | 典型 slots |
|---|---|---|
| `cover` | 封面 | 标题、副标题、日期、报告类型标签 |
| `executive-summary` | 核心结论总览 | 3-5 个 numbered-insight-cards |
| `grid-cards` | 等权卡片网格 | 2-4 张卡片，每张 icon + title + desc |
| `comparison` | 左右/多栏对比 | 2-3 栏，每栏 title + bullets + metrics |
| `data-chart` | 单图表主导 | chart-area + title + insight + source |
| `multi-chart` | 多图表并列 | 2-3 个小 chart + 统一标题 |
| `timeline` | 时间线/阶段流 | 3-4 个节点，每个 circle + period + actions |
| `image-side` | 左图右文 / 右图左文 | imageAspect 严格匹配（4:5 或 3:4） |
| `image-dominant` | 全幅氛围图+文字叠加 | hero image + overlay text |
| `data-spotlight` | 单数字放大 | hero metric + label + context |
| `hero-metric-duo` | 双数字并置 | 左右两个 hero metric + 对比说明 |
| `priority-matrix` | 优先级矩阵 | 2×2 或 3 级矩阵（P0/P1/P2），impact × urgency |
| `era-comparison` | 时代/阶段对比 | 3 栏（过去→现在→未来），每栏 status + bullets |
| `risk-quadrant` | 风险四象限 | 4 个风险卡片，每个 risk-type + desc + level |
| `section-divider` | 章节分隔页 | PART label + chapter title + accent decoration |
| `chapter-nav-table` | 带导航标记的表格 | 表头含章节标记，单元格可内嵌 badge |
| `action-checklist` | 行动清单 | timeline + action + owner + status |
| `data-disclaimer` | 数据免责声明 | source + limitations + assumptions + next steps |
| `radar-profile` | 雷达图评估 | radar chart + dimension labels + summary |
| `funnel-flow` | 漏斗/流程转化 | 3-5 个漏斗层级 + conversion rate + insight |

Rules:
- **Define layout BEFORE writing content** — never write text and force-fit it into a layout
- **Get user approval on outline before producing slides** — late changes cost 10× more
- **Each slide must be deletable test**: if removing this slide doesn't break the narrative, remove it

### Step 6 · Theme 锁定（Visual Constitution）

Locked once, never changes mid-deck.

**Color tokens (mandatory 8 + badge 6)**：

```yaml
primary:        '#003366'    # 主色，用于标题、表头、重点强调
secondary:      '#4A5568'    # 次要色，用于副标题、次级表头
accent:         '#00A3A3'    # 强调色，用于 insight、高亮、数据标签
background:     '#FFFFFF'    # 页面背景
surface:        '#F7FAFC'    # 卡片/区块背景
text:           '#1A202C'    # 正文文字
textSecondary:  '#718096'    # 次要文字、脚注、来源标注
border:         '#E2E8F0'    # 边框、分割线
badgeRisk:      '#DC3545'    # 风险/警告/落后
badgeWarning:   '#F6AD55'    # 注意/中等/待观察
badgeLeading:   '#38A169'    # 领先/优势/达标
badgeInfo:      '#3182CE'    # 信息/中性/参考
badgeHighlight: '#00A3A3'    # 重点/推荐/核心（继承 accent）
```

**Typography scale（咨询 deck 专用层级）**：

| 层级 | 字号 | 字重 | 用途 |
|---|---|---|---|
| Hero metric | 48-72pt | 700 | 页面核心大数字 |
| Page title | 28-36pt | 700 | 页面主标题 |
| Subtitle / Section | 18-24pt | 600 | 副标题、章节名 |
| Body | 16-18pt | 400 | 正文段落 |
| Table text | 12-14pt | 400 | 表格数据、图表标签 |
| Caption / Source | 10-12pt | 400 | 脚注、数据来源、图注 |
| Badge label | 10-11pt | 600 | 语义标签文字 |

Rules:
- **同一页面内相邻层级字号差 ≥ 4pt**，避免视觉粘连
- **Heading weight 700, body weight 400**
- **One font family only** — adjust register through weight/color/density, not family swaps
- **中文字体推荐**: 'Microsoft YaHei', 'PingFang SC', 'Noto Sans SC'
- **英文字体推荐**: 'Segoe UI', 'Helvetica Neue', 'Arial'

**Style guide**: One sentence describing register
- e.g., "Editorial dark-mode, generous whitespace, accent reserved for emphasis"
- e.g., "互联网科技风，蓝白主调，accent 用青绿点缀"

**Chrome 组件规范（新增）**：

每页必须包含以下 chrome 元素中的至少 3 项（cover 和 section-divider 除外）：

| 组件 | 规范 | 位置 |
|---|---|---|
| **Accent line** | 宽度 1.5-2cm，高度 2-3pt，accent 色 | 页面标题上方 |
| **Page counter** | 格式: "03 / 26 · 章节名"，12pt，textSecondary | 顶部或底部 |
| **Report title footer** | 报告全称，10-11pt，textSecondary | 每页右下角或左下角 |
| **Chapter label** | "PART 01 · 行业背景"，12pt，accent 色 | 副标题区 |
| **Insight element** | 见下方 Insight 变体 | 底部或内容区 |
| **Source caption** | "资料来源：..."，10pt，textSecondary | 图表/矩阵底部 |

**Best practice**: Pull palette from 3-5 reference decks (McKinsey, Accenture, Stripe events, Apple keynotes) before designing your own.

### Step 7 · 素材规划（Asset Planning）

#### 7.0 · Deck-Type-Aware 素材策略（新增）

根据 Deck Type Decision Gate 的结果，选择素材策略：

**Analysis 型 deck**：
- **Phase A**：无需 AI 配图。仅收集：品牌 logo、已知锚点图、封面可选 hero
- **Phase B**：按 outline 确定每页的图表类型（bar / stacked bar / pie / radar / line / waterfall / funnel / heatmap）
- **视觉重心**：data visualization + comparison table + badge system + timeline
- **image budget ≈ 0-1**（仅封面）

**Vision / Marketing 型 deck**：
- **Phase A**：生成封面 hero image（确定不会改）
- **Phase B**：按 outline 的 imageAspect 批量生成概念图、章节分隔图
- **image budget ≈ 5-15**

#### 7.1 · 何时使用 AI 配图 vs CSS/SVG / 原生图表（Decision Gate）

| 信息类型 | 首选方案 | 原因 |
|---------|---------|------|
| 数据图表（柱状/折线/饼图/雷达/漏斗） | **PPT 原生 Chart 对象** | 数据精确，可改色、可联动 |
| 流程图 / 架构图 / 时间线 | CSS/SVG / 原生形状 | 文字与连线必须清晰 |
| 卡片网格 / 对比表 / 矩阵 | CSS/SVG / 原生表格 | 排版精度要求高 |
| 图标（icon） | SVG / Emoji | 矢量、可染色 |
| 优先级矩阵 / 风险四象限 | 原生形状+文本框 | 灵活调整 |
| **封面氛围图（Hero）** | **AI 生成** | 需要质感与情绪 |
| **概念隐喻图**（如"根因模型"、"宏观环境"） | **AI 生成** | 抽象概念用插画比文字更直观 |
| **章节分隔图** | **AI 生成或大色块** | 营造节奏停顿 |
| 真实产品截图 / 真实人物 / 真实地点 | 网络搜索（不要 AI 生成） | 避免幻觉与版权问题 |

**反模式**：
- ❌ 用 AI 生成柱状图 / 饼图 — 数字一定错
- ❌ 用 AI 生成包含中文文字的图 — 中文几乎一定畸变
- ❌ 用 AI 生成真实品牌 logo / 真实产品截图 — 会失真
- ❌ 在已经有数据图表的页面再叠加一张 AI 装饰图 — 视觉打架
- ❌ 用 3D 饼图 / 3D 柱状图 —  distort 数据感知，咨询级 deck 禁用

#### 7.2 · AI 配图 4 步工作流（仅 Vision/Marketing 型 deck 执行）

（内容同 v1.1，此处省略以保持简洁。当 deck type = Analysis 时，此节跳过。）

#### 7.3 · 原生图表规格（新增 · Analysis 型 deck 核心）

**图表配色对齐**：
- 必须使用 Theme tokens，禁止彩虹色
- 数据系列色板（建议顺序）：primary → accent → secondary → badgeInfo → badgeWarning → badgeLeading
- 背景色：background（#FFFFFF）或 surface（#F7FAFC）
- 网格线：border（#E2E8F0），线宽 0.5pt

**图表强制元素**：
1. **Chart title**：明确说明图表内容，14-16pt，text 色
2. **Data labels**：显示具体数值（除非数据点过密）
3. **Axis labels**：坐标轴必须带单位和刻度说明
4. **Legend**：图例位置统一为底部或右侧
5. **Source caption**："资料来源：..."，10pt，textSecondary，图表左下角或底部中央

**图表反模式**：
- ❌ 双 Y 轴（容易误导相关性）
- ❌ 彩虹色系列（无意义的颜色编码）
- ❌ 无数据标签的饼图（无法判断精确占比）
- ❌ 超过 7 个扇区的饼图（改用柱形图或树状图）
- ❌ 雷达图超过 8 个维度（可读性崩塌）

#### 7.4 · 图表类型选型指南（新增）

| 图表类型 | 最佳场景 | 强制规范 |
|---|---|---|
| **Clustered Column** | 多实体同维度对比（如三家公司预算对比） | 柱宽一致，间距为柱宽 50%，数据标签在柱顶 |
| **Stacked Bar** | 构成+对比（如各公司系统分类构成） | 最多 5 个堆叠类别，用 Theme 色板顺序，显示总计标签 |
| **Pie / Doughnut** | 单一实体构成（如预算分配占比） | 限制 5-7 个扇区，按大小顺时针排列，显示百分比+类别名 |
| **Radar** | 多维度能力评估（如 AI 就绪度、安全成熟度） | 3-6 个维度，填充透明度 20-30%，避免超过 3 条对比线 |
| **Line** | 时间趋势（如运维费用历年变化） | 线宽 2-3pt，数据点标记清晰，最多 3 条趋势线 |
| **Waterfall** | 增减构成（如成本节省拆解） | 上升用 badgeLeading，下降用 badgeRisk，总计柱用 primary |
| **Funnel** | 流程转化（如系统整合阶段推进） | 3-5 个层级，显示转化率，层级色深递减 |
| **Scatter / Bubble** | 分布与相关性（如预算 vs 系统数量） | 气泡图最多 20 个气泡，显示趋势线（如适用） |
| **Heatmap** | 矩阵密度（如跨系统接口依赖矩阵） | 使用渐变色（浅 surface → primary），显示数值标签 |
| **Combo (Column + Line)** | 绝对值+占比/增长率双指标 | 柱形用 surface 边框+primary 填充，折线用 accent |

#### 7.5 · 配图生成时机（Timing Gates）

```
Phase 5（Seed assets）    → 仅生成封面 hero（确定不会改）
Phase 6（Outline 锁定）   → 暂停，等用户确认大纲
Phase 7（Outline-driven） → Analysis 型：确定每页图表类型；Vision 型：按 imageAspect 批量生成
Phase 8（单页制作）       → 不再新增素材，只用已注册的 assets[]
Phase 9（验证）           → 发现图表错误时回到 Phase 7 重绘
```

**重要**：Analysis 型 deck 在 Phase 5 不要生成任何 AI 图。封面 hero 也建议用大色块+文字替代。

#### 7.6 · 可复用 Prompt 模板

（同 v1.1，仅 Vision/Marketing 型 deck 使用。）

#### 7.7 · 注册流程（必做）

每张生成后必须：
1. ImageGen 输出本地路径
2. `upload_slides_assets` 注册到 `ai-slides/assets/`
3. 拿到返回的 `file://` URL
4. 在 slide HTML 中**只用 `file://` 绝对 URL 引用**，不要用相对路径

漏掉注册步骤的图片不会出现在 `assets[]`，下游 slide 引用会显示破图。

### Step 8 · 单页制作流程（5-Action Per-Slide Workflow）

For every single slide, run these 5 actions in order:

1. **Read layout template** — get the structural skeleton (slots for title, content, chart, badges, insight)
2. **Read Theme** — get colors, fonts, sizes, badge tokens
3. **Read cover slide chrome** — get decorative elements (accent line, page counter format, footer style, chapter label) to mirror
4. **Inject Step 1 structured data** — fill template slots with prepared content, apply badge tokens where evaluation data exists
5. **Add insight element** — every page needs a "so what" (see insight variants below)

The chrome-mirror step (action 3) is what makes a 26-slide deck feel like one cohesive document instead of 26 different posters.

**Badge 注入规则（新增）**：
- 在 comparison table 中，对评估类数据必须添加语义 badge（如"最高"→badgeHighlight，"饱和"→badgeWarning，"闲置"→badgeInfo）
- 在 grid-cards 中，每张卡片的标题右侧可添加状态 badge
- 在 data-chart 中，对关键数据点添加 callout badge（如峰值、异常值）

### Step 9 · 信息呈现的 6 个翻译技巧与图表规范（大幅扩充）

The core craft of turning text into visual:

| Source Form | Target Form | Technique |
|---|---|---|
| **Single critical number** | Hero Metric | Blow up to 48-72pt, label below in small caps, add context line |
| **Two related numbers** | Hero Metric Duo | Side-by-side large numbers with comparison label (e.g., "vs", "→") |
| **3-5 item list** | Card Grid | Equal-weight cards with icon + title + 1-line desc |
| **5-8 item list** | Timeline / Stepped Flow | Numbered circles + arrows + descriptions |
| **9+ items** | Matrix / Multi-page | Force categorization or split across pages |
| **Comparison data** | Table + Badge System | Red = risk, Green = leading, Gray = neutral, Blue = info, Orange = warning |
| **Process / Evolution** | Timeline / Arrows | Use ▶ or numbered stages |
| **Concept relationships** | Diagram (Venn / quadrant / hierarchy) | CSS-only when possible |
| **Priority ranking** | Priority Matrix | P0/P1/P2 with impact × urgency axes |
| **Multi-dimension evaluation** | Radar Chart | 3-6 dimensions, max 3 entities per chart |
| **Composition + comparison** | Stacked Bar / Waterfall | Show parts and totals simultaneously |
| **Flow / conversion** | Funnel Chart | 3-5 stages with conversion rates |
| **Distribution / correlation** | Scatter / Bubble Chart | With trend line if applicable |
| **Density / heat** | Heatmap | Gradient from surface to primary |

**表格呈现规范（Table Spec）**：

- **表头**：primary 色背景（#003366）+ 白色文字，14pt，bold
- **数据行**：交替底色（background #FFFFFF / surface #F7FAFC），12-14pt
- **边框**：仅保留横向细边框（0.5pt border色），**去掉纵向边框**
- **对齐**：文本左对齐，数值右对齐，状态居中
- **列高亮**：推荐/重点列用 accent 色背景（透明度 10-15%）或左边框 3pt accent
- **单元格 badge**：在数据单元格内直接嵌入语义标签（如"最高""饱和""闲置"）
- **行高**：最小 0.8cm，确保可读性

**图表呈现规范（Chart Spec）**：

详见 Step 7.3 和 7.4。

**Insight 呈现变体（新增）**：

每页必须有 insight，但不局限于底部单行。根据页面信息密度选择：

1. **Insight Strip（底部单行）**：
   - 位置：页面底部，距下边距 0.5-0.8cm
   - 样式：浅色背景（surface #F7FAFC）或 accent 左边框 3pt
   - 格式："▶ Insight：{一句话结论}"
   - 适用：大多数标准页

2. **Insight Card（内容区高亮块）**：
   - 位置：内容区中央或图表下方
   - 样式：圆角矩形，surface 背景，accent 左边框 4pt，内部 padding 12-16pt
   - 格式：加粗标题 "核心洞察" 或 "Key Insight" + 结论文字
   - 适用：数据密度高的页面，需要在读者视线焦点处给出结论

3. **Inline Insight Highlight（行内高亮）**：
   - 位置：列表/表格下方的段落
   - 样式：正文加粗，accent 色文字
   - 格式：直接一句话总结
   - 适用：空间有限的紧凑页面

**Universal closer**: Every page must end with an `insight` — translate data into conclusion. Don't make readers infer.

### Step 10 · 验证与迭代（Validation & Iteration）

Three validation passes before declaring done:

1. **Structural validation** — automated check for elements overflowing viewport (1280×720), parent containers, broken images, chart data labels clipped
2. **Visual validation** — screenshot each slide; check for overlap, mis-alignment, dead zones, ugly composition, badge color contrast (WCAG AA), font size consistency
3. **Narrative validation** — read every title in sequence; can you reconstruct the full story from titles alone? If no, restructure.

**数据免责声明验证（新增）**：
- 如果源材料包含自评数据、未披露字段、估算数据、缺失值 → **必须存在 data-disclaimer 页**
- 检查 disclaimer 页是否包含：数据来源说明、已知局限性、未验证假设、后续深化方向

---

## Universal Rules

| Rule | Why |
|------|-----|
| **结论先行** Conclusion first | Page 2 = Executive Summary. Executives may not reach page 10. |
| **一页一论点** One argument per page | Two arguments per page = both lost |
| **数字钩子化** Number hooks | Reuse 3-5 core numbers throughout > scatter 50 unique numbers |
| **少即是多** Less is more | ≤6 colors (8 tokens + 6 badges), ≤6 font sizes, exactly 1 font family |
| **Chrome 一致性** Chrome consistency | Decorative elements reused across all pages (accent line, page counter, footer) |
| **Badge 速读化** Badge for skimming | Every evaluative data point gets a semantic badge — executives scan, not read |
| **Insight > Information** | Show data + interpretation, never just data |
| **图表原生优先** Native chart first | AI-generated charts distort data; use PPT native chart objects |
| **Outline approved before pixels** | Cheapest moment to restructure |
| **Theme locked before pages** | Palette changes mid-deck = catastrophic rework |
| **Deck type decides visual strategy** | Analysis deck ≠ Vision deck; don't waste AI budget on data reports |

---

## Quality Heuristics

A finished deck passes if:

- [ ] Every page title alone can build the narrative (Step 10.3)
- [ ] No page exceeds viewport (Step 10.1)
- [ ] Every page has an insight element (strip / card / inline) (Step 9)
- [ ] Theme is consistent across all pages (Step 6)
- [ ] Chrome is mirrored on every inner page: accent line + page counter + report footer (Step 8)
- [ ] Executive Summary exists at page 2 (Universal Rule)
- [ ] No more than 6 colors, 6 font sizes, 1 font family (Universal Rule)
- [ ] Recommendations / next actions exist on the last 2-3 pages (Step 4 — Now What)
- [ ] Data sources / limitations stated in appendix if source material has gaps (Step 10)
- [ ] All evaluative data has semantic badges (Step 9)
- [ ] All charts use native objects with correct Theme colors and mandatory elements (Step 7.3)
- [ ] Font size difference between adjacent levels ≥ 4pt (Step 6)

---

## Output Pattern

When invoked, the assistant should:

1. **Confirm scope + Deck Type**: ask the user about audience, framework choice, page count target, visual register preferences, and **deck type** (analysis / vision / training / marketing)
2. **Run Step 1-2**: extract source data and report a density assessment
3. **Propose Step 4-5**: framework + outline (with layout variants) for user approval
4. **Lock Step 6**: present Theme JSON + chrome spec + badge tokens for user approval
5. **Execute Step 7-8**: 
   - Analysis: plan chart types per page, generate tables/badges/timelines
   - Vision: generate images per 7.2 workflow, then build slides
6. **Run Step 10**: validate and report

**Critical gates** that require user approval before proceeding:
- After Step 5: outline + page count + deck type confirmation
- After Step 6: Theme palette + badge system + chrome spec
- After Step 7: asset list (images for Vision; chart type plan for Analysis)

Never skip these gates — late-stage changes cost 10× more than early-stage changes.

---

## Failure Modes to Avoid

- **Direct text-to-slide translation** — copying paragraphs onto slides without restructuring
- **Style drift** — different layouts/colors per page because no Theme was locked
- **Data dumping** — putting raw tables on slides without insight extraction
- **Skipping outline** — diving into slide design without narrative architecture
- **Late framework change** — switching from Pyramid to SCQA after 10 slides done
- **Per-slide variant chaos** — letting each page pick its own decorative chrome
- **No conclusion** — ending the deck with data instead of recommendations
- **AI 图生成中文文字** — 模型几乎一定畸变，文字必须用 HTML/CSS 渲染
- **AI 图默认 16:9** — 没读 `imageAspect` 就生成，导致版式裁切关键内容
- **生成后忘了 upload_slides_assets** — 图片没进 assets[]，slide 引用是破图
- **Phase 5 提前生成概念图** — outline 还没锁，Phase 6 调整后图全废
- **Analysis deck 滥用 AI 图** — 数据报告用 AI 概念图 = 不专业 + 浪费预算
- **表格无 badge** — 对比数据不加语义标签，读者无法速读
- **图表无来源** — 数据图表缺少 "资料来源"，可信度归零
- **3D 图表 / 彩虹色** — 咨询级 deck 的 credibility 杀手
- **双 Y 轴误导** — 暗示虚假相关性
- **饼图扇区过多** — 超过 7 个扇区改用柱形图
