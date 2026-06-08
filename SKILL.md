---
name: text-to-deck-methodology
version: 1.1.0
description: A 10-step methodology for transforming raw text materials (docx/notes/research) into consulting-grade presentation decks, including AI image generation timing & technique. Use when the user needs to produce a structured, narrative-driven deck from unstructured source material.
description_zh: 从原始文字材料（docx/笔记/调研）产出咨询级 PPT 的 10 步方法论。当用户需要把非结构化文字转化为有叙事、有数据、有视觉冲击的高质量 deck 时使用。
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

**好 PPT 不是"美化文字"，而是把信息按受众的认知节奏重新编排。**

Information extraction + narrative design (Steps 1-5) determines 70% of final quality. Visual execution (Steps 6-10) is craft, not strategy. Never skip the upstream thinking.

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
layout:   哪种布局最适合（cover / grid-cards / comparison / data-chart / timeline / image-side / data-spotlight 等）
```

Rules:
- **Define layout BEFORE writing content** — never write text and force-fit it into a layout
- **Get user approval on outline before producing slides** — late changes cost 10× more
- **Each slide must be deletable test**: if removing this slide doesn't break the narrative, remove it

### Step 6 · Theme 锁定（Visual Constitution）

Locked once, never changes mid-deck.

**Eight color tokens (mandatory)**:
- `primary` / `secondary` / `accent` / `background` / `surface` / `text` / `textSecondary` / `border`

**Typography rules**:
- Body ≥ 18px (PPT is not web — be generous)
- Heading weight 700, body weight 400
- One font family only — adjust register through weight/color/density, not family swaps

**Style guide**: One sentence describing register
- e.g., "Editorial dark-mode, generous whitespace, accent reserved for emphasis"
- e.g., "互联网科技风，蓝白主调，accent 用青绿点缀"

**Best practice**: Pull palette from 3-5 reference decks (McKinsey, Accenture, Stripe events, Apple keynotes) before designing your own.

### Step 7 · 素材规划（Asset Planning）

Two-phase fetching:

**Phase A — Seed assets (before outline finalized)**:
- Cover hero image (always)
- Brand logos / known anchors
- User-supplied images

**Phase B — Outline-driven assets (after outline locked)**:
- Per-slide conceptual images
- Section divider art
- Reference screenshots

**Hard rule**: If you can draw it with CSS/SVG (charts, flowcharts, diagrams), do NOT use raster images. Save image budget for hero compositions and concept illustrations only.

#### 7.1 · 何时使用 AI 配图 vs CSS/SVG（Decision Gate）

| 信息类型 | 首选方案 | 原因 |
|---------|---------|------|
| 数据图表（柱状/折线/饼图） | CSS/SVG | 精度可控，可改色、可复用 |
| 流程图 / 架构图 / 时间线 | CSS/SVG | 文字与连线必须清晰 |
| 卡片网格 / 对比表 / 矩阵 | CSS/SVG | 排版精度要求高 |
| 图标（icon） | SVG / Emoji | 矢量、可染色 |
| **封面氛围图（Hero）** | **AI 生成** | 需要质感与情绪 |
| **概念隐喻图**（如"根因模型"、"宏观环境"） | **AI 生成** | 抽象概念用插画比文字更直观 |
| **章节分隔图** | **AI 生成或大色块** | 营造节奏停顿 |
| 真实产品截图 / 真实人物 / 真实地点 | 网络搜索（不要 AI 生成） | 避免幻觉与版权问题 |

**反模式**：
- ❌ 用 AI 生成柱状图 — 数字一定错
- ❌ 用 AI 生成包含中文文字的图 — 中文几乎一定畸变
- ❌ 用 AI 生成真实品牌 logo / 真实产品截图 — 会失真
- ❌ 在已经有数据图表的页面再叠加一张 AI 装饰图 — 视觉打架

#### 7.2 · AI 配图 4 步工作流

**Step A — 确定角色（Role）**
先回答：这张图在版式中扮演什么？
- `hero-bg`（封面背景，全幅 16:9）
- `concept-illustration`（概念配图，左右分栏 4:5 或 3:4）
- `section-divider`（章节分隔，全幅 16:9 或 21:9）
- `accent-spot`（点缀图，1:1 或 4:3）

**Step B — 确定尺寸（Aspect Ratio）**
通过 `list_layout_variants` 读取选定布局变体的 `imageAspect` 字段，对照下表选择 ImageGen 的 `size`：

| 布局变体 imageAspect | ImageGen size | 用途 |
|---------------------|---------------|------|
| 16:9 | 1792x1024 | cover, image-banner, image-dominant |
| 4:5 | 1024x1280 | image-side（图在左，文在右） |
| 3:4 | 768x1024 | image-half 竖图位 |
| 1:1 | 1024x1024 | image-gallery 方形格子 |
| 16:6 | 2560x1080 | image-banner 超宽横幅 |
| 9:16 | 1024x1792 | 移动端 / 竖屏背景 |

**关键规则**：never default to 16:9。布局如果是 4:5，硬塞 16:9 会被裁掉两侧关键内容。

**Step C — 写 Prompt（5 个组件）**

每个 prompt 必须包含 5 段，按顺序拼：

```
[1 主体描述]   编号、特写对象、动作或形态
[2 视觉风格]   editorial / minimalist / cinematic / isometric / abstract
[3 配色指令]   引用 Theme 的色值或语义色（"deep blue #0052D9 dominant, teal accent"）
[4 构图与留白] generous negative space / centered / off-center / rule of thirds
[5 排除项]    no text, no logo, no watermark, no human face（按需）
```

**示例 — 封面 hero**：
> "Abstract digital water network flowing through a futuristic city, editorial cinematic style, deep blue #0052D9 dominant with teal #00D4AA accent highlights, generous negative space on the left for title overlay, no text, no logo, no watermark, 16:9 aspect"

**示例 — 概念配图（根因模型）**：
> "Isometric illustration of an iceberg with visible tip and large submerged base representing root causes, deep blue gradient #0052D9 to #4A90E2, teal #00D4AA highlight on the submerged section, clean vector style, white background, vertical 4:5 composition with headroom for a side-text column, no text"

**Step D — 颜色对齐 Theme（Color Alignment）**
- prompt 里**显式写出** Theme 的 hex 色值，模型对色值敏感度高于色名
- accent 色用 "highlight" 描述，避免出现大面积反客为主
- 背景色暗示用 "white background" 或 "dark editorial background"，匹配 Theme 的 background token
- 渐变方向写明（"top to bottom", "left to right"）

#### 7.3 · 配图生成时机（Timing Gates）

```
Phase 5（Seed assets）    → 仅生成封面 hero（确定不会改）
Phase 6（Outline 锁定）   → 暂停，等用户确认大纲
Phase 7（Outline-driven） → 按确认后的版式 imageAspect 批量生成
Phase 8（单页制作）       → 不再新增图，只用已注册的 assets[]
Phase 9（验证）           → 发现配图错误时回到 Phase 7 重生
```

**重要**：Phase 5 不要为非封面页生成 AI 图。outline 在 Phase 6 才锁定，之前生成的概念图大概率因为版式或叙事调整而废弃。

#### 7.4 · 可复用 Prompt 模板

```
[SUBJECT], [STYLE descriptor — editorial/cinematic/isometric/minimalist/abstract],
[PRIMARY_HEX] dominant with [ACCENT_HEX] accent highlights,
[COMPOSITION — generous negative space / centered / vertical 4:5 with side headroom],
[BACKGROUND — white background / dark editorial background],
no text, no logo, no watermark, [ASPECT] aspect
```

填空建议：
- `SUBJECT` 抽象到「概念名 + 视觉隐喻」，例如"根因分析 → 冰山"、"宏观环境 → 城市天际线"、"AI 趋势 → 神经网络节点"
- `STYLE descriptor` 与 Theme styleGuide 一致（互联网风 → editorial / minimalist；金融报告 → flat business；科技发布 → cinematic neon）
- `ASPECT` 严格匹配 Step B 选定的尺寸

#### 7.5 · 注册流程（必做）

每张生成后必须：
1. ImageGen 输出本地路径
2. `upload_slides_assets` 注册到 `ai-slides/assets/`
3. 拿到返回的 `file://` URL
4. 在 slide HTML 中**只用 `file://` 绝对 URL 引用**，不要用相对路径

漏掉注册步骤的图片不会出现在 `assets[]`，下游 slide 引用会显示破图。

### Step 8 · 单页制作流程（5-Action Per-Slide Workflow）

For every single slide, run these 5 actions in order:

1. **Read layout template** — get the structural skeleton
2. **Read Theme** — get colors, fonts, sizes
3. **Read cover slide chrome** — get decorative elements (corner marks, accent lines, footer style) to mirror
4. **Inject Step 1 structured data** — fill template slots with prepared content
5. **Add insight strip** — every page bottom needs a one-line "so what" statement

The chrome-mirror step (action 3) is what makes a 26-slide deck feel like one cohesive document instead of 26 different posters.

### Step 9 · 信息呈现的 4 个翻译技巧（Information Translation Patterns）

The core craft of turning text into visual:

| Source Form | Target Form | Technique |
|-------------|-------------|-----------|
| **Single critical number** | Hero Metric | Blow up to 100px+ font, label below in small caps |
| **3-5 item list** | Card Grid | Equal-weight cards with icon + title + 1-line desc |
| **5-8 item list** | Timeline / Stepped Flow | Numbered circles + arrows + descriptions |
| **9+ items** | Matrix / Multi-page | Force categorization or split across pages |
| **Comparison data** | Table + Color Coding | Red = risk, Green = leading, Gray = neutral |
| **Process / Evolution** | Timeline / Arrows | Use ▶ or numbered stages |
| **Concept relationships** | Diagram (Venn / quadrant / hierarchy) | CSS-only when possible |

**Universal closer**: Every page must end with an `insight strip` — translate data into conclusion. Don't make readers infer.

### Step 10 · 验证与迭代（Validation & Iteration）

Three validation passes before declaring done:

1. **Structural validation** — automated check for elements overflowing viewport (1280×720), parent containers, broken images
2. **Visual validation** — screenshot each slide; check for overlap, mis-alignment, dead zones, ugly composition
3. **Narrative validation** — read every title in sequence; can you reconstruct the full story from titles alone? If no, restructure.

---

## Universal Rules

| Rule | Why |
|------|-----|
| **结论先行** Conclusion first | Page 2 = Executive Summary. Executives may not reach page 10. |
| **一页一论点** One argument per page | Two arguments per page = both lost |
| **数字钩子化** Number hooks | Reuse 3-5 core numbers throughout > scatter 50 unique numbers |
| **少即是多** Less is more | ≤4 colors, ≤4 font sizes, exactly 1 font family |
| **Chrome 一致性** Chrome consistency | Decorative elements reused across all pages |
| **Insight > Information** | Show data + interpretation, never just data |
| **Outline approved before pixels** | Cheapest moment to restructure |
| **Theme locked before pages** | Palette changes mid-deck = catastrophic rework |

---

## Quality Heuristics

A finished deck passes if:

- [ ] Every page title alone can build the narrative (Step 10.3)
- [ ] No page exceeds viewport (Step 10.1)
- [ ] Every page has an insight strip or hero metric (Step 9)
- [ ] Theme is consistent across all pages (Step 6)
- [ ] Cover chrome is mirrored on every inner page (Step 8.3)
- [ ] Executive Summary exists at page 2 (Universal Rule)
- [ ] No more than 4 colors, 4 font sizes, 1 font family (Universal Rule)
- [ ] Recommendations / next actions exist on the last 2-3 pages (Step 4 — Now What)
- [ ] Data sources / limitations stated in appendix (consulting credibility)

---

## Output Pattern

When invoked, the assistant should:

1. **Confirm scope**: ask the user about audience, framework choice, page count target, visual register preferences
2. **Run Step 1-2**: extract source data and report a density assessment
3. **Propose Step 4-5**: framework + outline for user approval
4. **Lock Step 6**: present Theme JSON for user approval
5. **Execute Step 7-8**: generate slides per page using the 5-action workflow
6. **Run Step 10**: validate and report

**Critical gates** that require user approval before proceeding:
- After Step 5: outline + page count
- After Step 6: Theme palette + style guide
- After Step 7: asset list (especially generated images)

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
