---
name: rarity-meeting
description: 把 Markdown 实习汇报笔记转成两份 HTML 演示文稿（横向 PPT 翻页版 deck.html + 网页滑动版 scroll.html），含 imgs 精确匹配、自绘 SVG、缺图占位规则。当用户说「做实习汇报」「把这份 Markdown 做成/转成 PPT 或演示文稿」，或提供一个 .md 实习汇报笔记要求生成 deck 时调用。 Turn a Markdown internship report into two polished HTML decks (horizontal deck.html + scrolling scroll.html) with exact image matching, self-drawn SVG and missing-image placeholders. Use when the user wants to make an internship report or convert a Markdown file into a deck/slides.
---

# rarity-meeting · 实习汇报 / Markdown 转演示文稿

把一份 Markdown 汇报笔记 → 两份可交付的 HTML 演示文稿：
1. **横向 PPT 版** `deck.html` — 键盘/鼠标翻页、顶部板块 Tab、右下角导航胶囊、角落无独立箭头
2. **网页滑动版** `scroll.html` — 连续滚动浏览（像网页文章：单栏 1160px、图文更大）、顶部 Tab 常驻、封面与背景同色、导航胶囊隐藏

## ⚙️ 配置（使用前必读）

本 skill 与被处理的文件通过**约定目录**协作。首次使用前请确认以下路径；**如未提供或目录不存在，先询问用户**，不要臆测：

| 变量 | 含义 | 默认示例 |
|------|------|---------|
| `SKILL_DIR` | 本 skill 所在目录 | 自动定位（即本文件所在目录） |
| `IMGS_DIR` | 图片库目录（按文件名精确匹配取图） | `D:/MyBrain/imgs` |
| `OUTPUT_DIR` | 汇报输出目录（在此生成 `<YY-MM-DD>-<report-name>-v<X.Y>/`） | `D:/MyBrain/Projects/实习/实习汇报` |

**约定**

- 下文出现的 `<IMGS_DIR>`、`<OUTPUT_DIR>`、`<SKILL_DIR>` 均指上表变量。
- 若用户未指定，或变量指向的目录不存在 → **在对话里询问用户**拿到正确路径后再继续。
- 可在正式生成前把上表"默认示例"改成自己的常用路径，一次配置即可。

## 触发条件

- 用户说「帮我做实习汇报」「给这次 meeting 准备一下报告」
- 用户说「把这份 Markdown 转成 PPT」「做成演示文稿」
- 用户提供一个 `.md` 文件并请求生成 deck

## 输入规格

- **必须**: 一份 Markdown 文件路径（汇报笔记、实验记录、文献笔记、进度报告等）
- **可选**: 汇报标题（如果 Markdown 没写，取文件名或第一行标题）
- **可选**: 日期（默认系统当前日期，输出当天）

## 输出结构

最终交付**一个文件夹**（**不打 zip**），路径与命名固定：

```
<OUTPUT_DIR>/<YY-MM-DD>-<report-name>-v<X.Y>/
├── deck.html           ← 横向 PPT 翻页版
├── scroll.html         ← 网页滑动版（同一个 deck，连续滚动）
├── _shared/            ← 本 skill 自带稳定脚手架模板（runtime.js, themes/, echarts 等）
└── assets/             ← 图片与自绘 SVG（eeg-bands.svg 等）
```

**命名规则**

- `<YY-MM-DD>`：**系统当前日期（输出当天）**，两位年、两位月、两位日，如 `26-12-17`
- `<report-name>`：沿用现有规则（Markdown `#` 一级标题 → 文件名 → 第一行标题），做 Windows 文件名安全化：
  - 去除 `\ / : * ? " < > |`
  - 去除首尾空白；连续空白压成单个空格
- `<X.Y>`：版本号。**首次输出为 `v1.0`**；后续每次输出对同一 `<report-name>`（**跨天也保留**），取该 report-name 已有的最大 `X.Y` 再 `+0.1`。**默认不自动判断"重大更新"**；仅当用户在对话里明确说「这次是重大更新」时，`vX.Y → v(X+1).0`。

**版本探测算法**（Step 2 前执行）

1. 列出 `<OUTPUT_DIR>/` 下所有目录名。
2. 用正则 `^\d{2}-\d{2}-\d{2}-<escaped report-name>-v(\d+)\.(\d+)$` 匹配 **report-name 相同的所有目录**（日期前缀不同也算）。
3. 取最大 `(major, minor)`：
   - 无匹配 → 本次版本 `v1.0`
   - 有匹配 → 取 `maxMajor.maxMinor`，本次 `v<maxMajor>.<maxMinor+0.1 四舍五入到一位>`
   - 用户说"重大更新" → `v<maxMajor+1>.0`
4. 写入 `<YY-MM-DD>-<report-name>-v<X.Y>` 作为本次文件夹名。

---

## 完整工作流程

### Step 0 · 脚手架来源（本 skill 自带，稳定）

脚手架 `_shared/` 已随本 skill 打包，位于本 skill 目录下：

```
<SKILL_DIR>/_shared/   ← fonts.css, base.css, decorations.css, runtime.js, reading.css,
                          vertical.css, themes/violet-gray.css, hljs/, animations/, echarts…
```

每次生成 deck 都**从这份自带模板整体复制**，跨次稳定一致，不依赖任何外部 skill 或脚本。

> 致谢：`_shared/` 中的 HTML 演示运行时（`runtime.js` 等）源自 **html-deck** skill。本 skill 在其之上封装了「Markdown → 实习汇报」的领域流程、violet-gray 主题与连续阅读流。二次分发时请一并保留此出处说明。

### Step 1 · 解析 Markdown 章节结构

读取用户提供的 `.md` 文件，提取：

| Markdown 元素 | 用途 |
|--------------|------|
| `# 一级标题` | 汇报总标题（放 Cover） |
| `## 二级标题` | **章节分界** → 每个 `##` 成为一个 Tab 栏板块 + 一个 Section divider slide |
| `### 三级标题` | 章节内的子板块 → 普通内容 slide |
| `-` / `*` bullet 列表 | bullet slide |
| ` ```code``` ` | code slide |
| 表格 `\| \|` | table slide |
| `![[x.png]]` / `![alt](x.png)` | 图片 → 见 **Step 1.2 + Step 5** |

**关键**: 每个 section divider slide 和它下属的内容 slide 打同一个 `data-section="N"` 属性（N = 1,2,3...），用于 Tab 栏高亮同步。

### Step 1.2 · 图片精确匹配（imgs 目录）

对 Markdown 里**每一张**图片引用做"能否从 `<IMGS_DIR>/` 精确命中"的检查。

**约定**

- imgs 目录：`<IMGS_DIR>/`（见「⚙️ 配置」；Windows / POSIX 路径均可，按你的实际平台填写）
- **精确匹配**：严格按 md 原文文件名（含扩展名）匹配，**不试其他扩展名**、**不做日期 glob 兜底**
- **命中即用**；未命中就是缺图，走 Step 5.3 占位框

**算法**

1. 用正则抽所有图片引用，去重得到候选文件名集合：
   - `!\[\[([^\]]+)\]\]`
   - `!\[[^\]]*\]\(([^)]+)\)`
   - 取文件名（basename），去掉目录部分
2. 对每个候选 `name`，做一次**存在性检查**：`os.path.exists("<IMGS_DIR>/" + name)`（O(1)，**不列目录**、**不 glob**）。
3. 命中 → 记录 `hit = true`，进入 Step 5 时优先复制到 `assets/`、原名保留。
4. 未命中 → 记录 `hit = false`，进入 Step 5 时按 5.1 判定表决定"自绘 vs 占位框"。
5. 结果写进 Step 1.5 的绘图清单（见下），供用户确认。

**为什么不用日期筛选**：md 里已经写完整文件名（如 `Pasted image 20261013231639.png`），精确匹配 O(1) 命中，比按日期遍历目录更快、更省 token；日期兜底会在多候选时产生误命中风险，故关闭。

### Step 1.5 · 先给绘图清单（对话里确认，再动手）

解析完 Markdown、跑完 Step 1.2 后**先不要直接生成 deck**，在对话里列一份清单，二选一确认后再进入 Step 2。

**① 已命中（imgs 目录精确匹配到）**

| # | 所在页 | 原文件名 | 命中状态 | 处理 |
|---|--------|---------|---------|------|
| 1 | 各渠道转化漏斗图 | `Pasted image 20261020103321.png` | ✅ 命中 | 复制进 `assets/`，按原比例铺满该列 |

**② 可绘制**（简单图，imgs 未命中、且属于概念/流程/形态类，按 Step 5 直接画 SVG）

| # | 所在页 | 图名 | 画什么 |
|---|--------|------|--------|
| 1 | 指标口径关系 | 口径层级示意 | 上：指标定义 → 下：计算口径与来源字段，箭头连接 |

**③ 待上传**（imgs 未命中、且属于证据类，只给必要信息）

| # | 原文件名 | 图片内容 |
|---|---------|---------|
| 1 | `Pasted image 20261020103343.png` | 各渠道留存曲线对比 |

**规则**

- 原文件名**照抄** Markdown 原文，不改名、不翻译
- 「图片内容」一句话说清，不写推测、不写排版建议
- **未命中的图**必须在清单里明确告知用户（"imgs 未找到"），并说明将走占位框
- 用户补图或确认后，再进入 Step 2 之后；未补图的按 Step 5.3 出占位框
- **优先级（见 5.1）**：imgs 命中真实图 > 自绘 SVG（仅概念/流程/形态类）> 占位框（证据类缺图）

### Step 2 · 脚手架生成

**先执行版本探测**（见"输出结构"）：列出 `<OUTPUT_DIR>/` 下所有目录，按正则提取 `<report-name>` 相同项的最大版本，`+0.1` 得到本次版本号（无匹配则 `v1.0`）。生成最终文件夹名 `<YY-MM-DD>-<report-name>-v<X.Y>`。

```bash
# SKILL_DIR = 本 skill 目录（即本文件所在目录）
mkdir -p "<OUTPUT_DIR>/<YY-MM-DD>-<report-name>-v<X.Y>/"
cp -r "$SKILL_DIR/_shared" "<OUTPUT_DIR>/<YY-MM-DD>-<report-name>-v<X.Y>/_shared"
```

> 交付目录里的 `_shared/` 是从本 skill 模板整体复制的**自包含副本**（相对路径，可随文件夹搬走）；下次生成**不读取**旧交付的 `_shared`，只从本 skill 模板复制，保证跨次稳定。

### Step 3 · 应用 violet-gray 主题

将 `assets/themes/violet-gray.css`（本 skill 自带）复制到 deck 的 `_shared/themes/`，然后在 `deck.html` 的 `<head>` 里改：

```html
<html lang="zh-CN" data-theme="violet-gray">
<link id="theme-link" rel="stylesheet" href="./_shared/themes/violet-gray.css">
<body data-themes="violet-gray" ...>
```

### Step 4 · 写 slide 内容（按 html-deck 模板挑 layout）

按 Step 1 解析的章节结构逐页写 slide。Layout 选择指南：

| 内容类型 | 推荐 layout |
|---------|-------------|
| 封面 | `cover`（**浅色适配主题**，见 Step 4.1） |
| 目录 | `toc` |
| 章节过渡页 | `section-divider` + class `deco-soft-gradient` 或用纯色 |
| 要点列表 | `bullets` |
| 左右对比 | `two-column` |
| 三栏并列 | `three-column` |
| 数据表 | `table` |
| 代码 | `code` |
| 流程图 | `flow-diagram` |
| 时间线/步骤 | `process-steps` 或 `timeline-horizontal` |
| 单张大图 | `figure`（本 skill 约定写法，见 Step 5） |
| 三图并排 | `.figure-grid` 三等分 |
| 结语 | `thanks` |

#### Step 4.1 · 封面必须适配主题（浅色）

封面**不要**照搬 base.css 的深色 `cover-bg` 占位 + 深色 `cover-scrim`。violet-gray 下封面走浅色：

- 结构保留 `.cover-bg > .placeholder` + `.cover-scrim` + `.cover-content` 三段，**样式交给主题**（`violet-gray.css` 已内置浅色封面规则）
- 主题侧改：`.placeholder` 换成柔紫浅色渐变、`.cover-scrim{background:none}`、`.h1{color:var(--text-1)}`、`.lede{color:var(--text-2)}`、`.eyebrow/.pill` 用主题色
- HTML 里**不要**再写白字内联样式（如 `style="color:#fff"`）；标题/正文/胶囊一律用主题 token
- 结果：封面与内页同一浅色底，不再出现"深色封面 + 浅色内容"的割裂

#### Step 4.2 · 分页与页面充实度（避免薄页面）

逐页写 slide 时警惕**薄页面**：正文只有 1–3 行文本、或仅一张小表格 / 两三张短卡片 / **仅一张宽图（结果图、截图）而图下无解读**的小节——单独占一页很单薄（横向版尤其明显，常只剩一两行字）。判定与处理：

| 页面内容量 | 判定 | 处理 |
|-----------|------|------|
| ≤ 3 行 bullet / 仅 1 张小表 / ≤ 2 张短卡片 | 薄页面 | 与**主题相邻**的小节合并到一页 |
| 只有一张宽图 / 一张结果图，图下无文字解读 | 薄页面 | 图下补**读图要点卡**（`g3`），或用原文素材丰富 |
| 已接近满页（≥ 6 行 / 多栏 / 图表齐备） | 正常 | 保持单页 |

**三种收口方式（优先合并，其次丰富，绝不编造）**

1. **合并相邻薄小节到一页**（首选）：
   - 同一主题的两张表 → 并排 `g2`，各配小标题（如「各渠道转化漏斗」+「留存曲线」）
   - 同一概念的递进小节 → 一页两段（如「数仓分层」+「指标口径」：左侧两段列表 + 右侧配图）
   - 连续的几条短结论 → `g3` 三张卡片并列（如结果解读的三个特征）
   - 对比表 + 选型结论 → 上表下双卡
2. **给「图表页 / 结果页」补读图要点卡**（丰富）：图片 / 图表下方追加 `g2` 或 `g3` 卡片网格，把**原文已有**的信息拆成要点呈现——
   - **参数/命令说明卡**：解释代码里各参数的用途（如 `merge` 多表关联、`groupby` 分组聚合、`drop_duplicates` 去重、`rolling` 滑动窗口、`fillna` 缺失填充）
   - **读图要点卡**：坐标轴 / 颜色映射 / 指标口径怎么读（如横轴 = 日期、纵轴 = GMV；颜色越深 = 完成率越高；口径：GMV 为已支付金额、不含退款）
   - **结论边界卡**：明示局限以保持严谨（如样本仅覆盖 3 个渠道、数据区间为 2026 Q3、口径未含退款，结论只作参考）
   - **结果分图卡**：多子图结果逐图说明（图 1 整体趋势 / 图 2 分渠道构成 / 图 3 转化漏斗）
3. **丰富页面**：用原文已有素材（图、表、双栏卡片）把版面补足，**不得新增/推测数据或结论**，措辞保持学术中性。

**规则**

- 补充卡片的文字**必须能在原文中找到依据**（参数含义、指标口径、代码注释、图注）；宁可留白，**绝不编造**数值或结论
- 合并/补充后页码、Tab、总页数由脚本自动统计，**无需手改脚本**；保持其 `data-section` / `data-section-label` 与所属板块一致，`data-deck-label` 改成概括性名称
- `.slide` 是固定视口高度且 `overflow:hidden`，**合并/补充后务必确认纵向不溢出**：宽图用 `.fit-h` + `--fig-h` 限高（`--fig-h` 可压到 38–46vh 给卡片腾空间），内容偏多时用 `.t.dense`、降字号（正文 15–16px、表格 13.5px）、收紧内联 `margin/padding`
- **两版必须同步**：`deck.html`（每个 `<section class="slide">`）与 `scroll.html`（同一 section 外包 `<div class="scroll-frame">`）都要做同样的合并/补充；改完两份 slide 数量应一致
- 合并/补充只针对"内容本来就少"的小节；**不要**为了压缩页数或凑内容而把已经饱满的页面强行合并、也不要为凑版面堆砌空话

### Step 5 · 图片处理

Markdown 里的图片引用**必须逐张处理**。Step 1.2 已经完成 imgs 精确匹配，此处按结果分流。

#### 5.0 三级优先级（覆盖原二选一）

1. **imgs 精确命中** → 复制文件到 `assets/`（保留原名），HTML 用 `<img>` 引用；按 5.4 分类型适配（截图 `cover`、数据图 `contain`）
2. **未命中 + 概念/流程/形态类** → 自己画 SVG，存 `assets/<语义名>.svg`
3. **未命中 + 证据类（截图 / 实验数据 / 照片）** → 16:9 占位框，含原文件名 + `待补图` + 图片内容

#### 5.1 判定表

| 图片类型 | 典型例子 | 处理方式 |
|---------|---------|---------|
| **imgs 精确命中** | 任意，只要能匹配上 | **直接用**（复制进 `assets/`，原名） |
| 概念/机制/结构示意 | 数仓分层架构（ODS / DWD / DWS / ADS）、数据链路与 ETL 拓扑、指标口径关系图、系统架构图 | **自己画 SVG** |
| 流程/步骤图 | 数据处理流程、指标计算口径流程、从需求到交付的分析步骤 | **自己画 SVG** |
| 形态/趋势示意 | 指标走势示意、数据分布形态（正态 / 长尾 / 双峰）、增长曲线形态（只画形态，不标数值） | **自己画 SVG** |
| 软件界面截图 | BI 看板（Tableau / Power BI / Superset）、数据库与数仓客户端、Jupyter / IDE、Excel 数据透视表 | **16:9 占位框** |
| 真实数据图表 | 折线图、柱状图、饼图、散点图、热力图、漏斗图、留存 / 转化曲线、指标明细表 | **16:9 占位框** |
| 照片 / 扫描件 / 手写笔记 | 会议白板、纸质需求记录、手写推导笔记 | **16:9 占位框** |

判定口诀：**imgs 命中 → 用真图；没命中时，图里有没有"不可推断的具体数值或像素"——有就是证据类（真实数据图表 / 看板截图），占位；没有、只是结构与形态关系（架构 / 流程 / 口径 / 走势），就自己画。**

#### 5.2 自己画的图

- 一律存为独立文件：`assets/<语义名>.svg`，用 `<img>` 引用，**不要**把几万字符的 SVG 内联进 HTML
- 只用 violet-gray 色值：`#9B87C9` `#B5A2D6` `#DDD0EF` `#2E2842` `#5E5676` `#9A93AE`，背景 `#FFFFFF`
- SVG 内部字体写通用族（`serif` / `monospace` / `sans-serif`），因为 `<img>` 加载的 SVG 拿不到页面字体
- **只画结构与形态，不编造具体数值**：可以画"曲线整体上行、分布右偏长尾"，不能标"GMV 1234 万元、转化率 12.3%"
- 图注用中性描述（如「指标增长走势示意」），不加"重绘""示意""非原始截图"之类额外声明

```html
<figure class="figure">
  <img src="./assets/trend-shape.svg" alt="指标增长走势示意">
  <figcaption>指标增长走势示意：整体上行、波动收敛，不对应任何具体数值</figcaption>
</figure>
```

#### 5.3 占位框

用于**证据类**且 imgs 未命中的缺图。**三个要素缺一不可**：原文件名、`待补图` 标记、这张图本该展示什么内容。

```html
<figure class="figure">
  <div class="figure-missing">
    <span class="fm-tag">待补图</span>
    <span class="fm-name">Pasted image 20261020103321.png</span>
    <span class="fm-desc">各渠道转化漏斗图（曝光 → 点击 → 注册 → 付费）与留存曲线</span>
  </div>
  <figcaption>渠道转化漏斗与留存曲线（具体数值以原图为准）</figcaption>
</figure>
```

配套 CSS（写进 `deck.html` 的 `<style>`）：

```css
/* ===== 图片与缺图占位 ===== */
.figure{display:flex;flex-direction:column;align-items:center;gap:14px;margin-top:8px}
.figure img{width:100%;height:auto;border-radius:var(--radius);border:1px solid var(--border);background:var(--surface)}
.figure figcaption{font-size:14px;line-height:1.55;color:var(--text-3);text-align:center;max-width:64ch}
.figure-missing{
  width:62%;aspect-ratio:16/9;
  display:flex;flex-direction:column;align-items:center;justify-content:center;gap:10px;
  padding:28px;text-align:center;
  border:1.5px dashed rgba(155,135,201,.45);border-radius:var(--radius);
  background:linear-gradient(135deg,rgba(243,239,248,.92),rgba(255,255,255,.92));
}
.figure-missing .fm-tag{font-size:12px;font-weight:600;letter-spacing:.16em;text-transform:uppercase;color:var(--accent)}
.figure-missing .fm-name{font-family:var(--font-mono);font-size:13px;color:var(--text-2);word-break:break-all}
.figure-missing .fm-desc{font-size:15px;line-height:1.55;color:var(--text-3);max-width:34ch}
.figure-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;margin-top:24px}
.figure-grid .figure-missing{width:100%}
.figure-grid .figure figcaption{font-size:13px}
```

规则：
- 单图占内容区 **55–65%** 宽，统一 **16:9**
- 同页多图 → `.figure-grid` 三等分，每格仍是 16:9
- 单页最多 **3 个** 占位框；超过就拆页
- 占位框必须和相邻 slide 有内容承接，不能整页只有一个占位框而没有说明文字

#### 5.4 图片适配：按原尺寸比例排版（学术期刊式）

**原则：尊重原图宽高比，不统一裁成 16:9。** 每张图按自身比例铺进内容区，像学术期刊/杂志插图那样——宽图通栏、高图限高、多图并列，不裁不拉伸。

**先量再排**：排版前**必须**读原图尺寸（PNG 读 IHDR 宽高；node 或 powershell 均可），算出 `AR = 宽 / 高`，再按下表决定：

| 场景 | 判定 | 处理 |
|------|------|------|
| 常规图 | 铺满所在列后高度 ≤ 内容区约 80% | `img{width:100%;height:auto}`，按自然比例铺满该列（通栏或半栏） |
| 宽幅图 | `AR ≳ 2.2`（宽幅趋势图、宽表、长条漏斗图） | 同常规，通栏占比高、天然较矮，直接 `width:100%` |
| 高图 / 竖图 | `AR ≲ 1.2`，或铺满后超过可用高度 | 给 `figure` 加 `.fit-h`：`img{width:auto;max-height:60vh}`，宽度自适应并居中 |
| 超高窄图 | 需更矮，如与表格同页 | `.fit-h` 再用 `--fig-h` 指定上限，如 `style="--fig-h:230px"` |

**容器写法（不再固定 16:9）**：

```css
.figure{display:flex;flex-direction:column;align-items:center;gap:12px;margin-top:6px}
.figure-box{width:100%;display:flex;justify-content:center;overflow:hidden;border-radius:var(--radius);border:1px solid var(--border);background:#fff}
.figure-box img{display:block;width:100%;height:auto}
.figure.fit-h .figure-box img{width:auto;max-width:100%;max-height:var(--fig-h,60vh)}
.figure-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:20px;margin-top:8px;align-items:start}
```

```html
<!-- 常规 / 宽幅：按原比例铺满 -->
<figure class="figure">
  <div class="figure-box"><img src="./assets/xxx.png" alt="..."></div>
  <figcaption>...</figcaption>
</figure>
<!-- 高图：限高、宽度自适应居中 -->
<figure class="figure fit-h">
  <div class="figure-box"><img src="./assets/tall.png" alt="..."></div>
  <figcaption>...</figcaption>
</figure>
```

**要点**

- 同一行多图用 `.figure-grid`，`align-items:start` 顶端对齐；各图按各自比例显示，不强行等高、不裁切
- 与文字并排的图放 `g2` 半栏，需通栏的图作为 slide 直接子元素占满内容区
- 彻底去掉 `object-fit:cover`：截图/数据图/照片一律完整呈现，不丢坐标轴、刻度、图例与边缘
- scroll.html 侧由 `reading.css` 兜底（`max-height` 限高、`width:auto` 居中），无需另写


#### 5.5 全篇无可用图片时

不要为了"好看"硬塞图。整篇都没有可推断的图时，用表格、流程、代码与卡片承载信息，并在成果说明里写清「原文引用的截图未随文件提供，已按规则改为占位或自绘示意」。

### Step 6 · 插入导航组件（Tab 栏 + 导航胶囊）

导航只有两个悬浮件：**顶部板块 Tab** 和 **右下角导航胶囊**。页码与左右箭头**合并在同一颗胶囊里**，由 flex 排布自然分开，**禁止**再用两个绝对定位元素分别摆页码和箭头。

在 `deck.html` 的 `<style>` 块里追加以下 CSS（直接抄，不要改 token）：

**① Tab 栏样式（白底 + 左标题 + 右标签 + 底线）**：

```css
/* ===== 顶部板块 Tab 栏 ===== */
.section-tabs{
  position:fixed;top:0;left:0;right:0;z-index:9998;
  height:60px;background:rgba(255,255,255,.95);backdrop-filter:blur(14px);
  border-bottom:1px solid rgba(155,135,201,.15);
  display:flex;align-items:center;padding:0 48px;
  transition:opacity .3s;
}
.section-tabs .brand{
  font-family:'Noto Serif SC','Crimson Pro',serif;
  font-weight:700;font-size:18px;color:#2E2840;
  margin-right:48px;flex-shrink:0;
}
.section-tabs .tabs{display:flex;gap:4px;margin-left:auto}
.section-tabs .tab{
  position:relative;cursor:pointer;user-select:none;
  padding:18px 20px;font-size:14px;font-weight:500;
  color:#9A93AE;letter-spacing:.02em;
  transition:color .2s;
  background:none;border:none;box-shadow:none;backdrop-filter:none;
}
.section-tabs .tab:hover{color:#5E5676;box-shadow:none}
.section-tabs .tab.active{color:#2E2842;font-weight:600;background:none;border:none;box-shadow:none}
.section-tabs .tab.active::after{
  content:'';position:absolute;left:20px;right:20px;bottom:-1px;
  height:3px;background:linear-gradient(90deg,#9B87C9,#B5A2D6);
  border-radius:2px;
}
.section-tabs.hidden{opacity:0;pointer-events:none}
```

**② 导航胶囊（页码 + 左右箭头，单一组件）**：

```css
/* ===== 右下角导航胶囊：页码与箭头同体，永不重叠 ===== */
.deck-nav{
  position:fixed;bottom:24px;right:36px;z-index:9998;
  display:flex;align-items:center;gap:2px;
  padding:6px 10px;border-radius:100px;
  background:rgba(255,255,255,.92);backdrop-filter:blur(14px);
  border:1px solid rgba(155,135,201,.15);
  box-shadow:0 2px 8px rgba(155,135,201,.08);
  transition:opacity .3s;user-select:none;
}
.deck-nav .nav-btn{
  width:36px;height:36px;border-radius:50%;flex:0 0 auto;
  display:flex;align-items:center;justify-content:center;
  border:none;background:transparent;cursor:pointer;
  color:#5E5676;font-size:20px;font-weight:700;line-height:1;
  transition:background .2s,color .2s;
}
.deck-nav .nav-btn:hover:not(:disabled){background:rgba(155,135,201,.14);color:#2E2840}
.deck-nav .nav-btn:disabled{opacity:.26;cursor:default}
.deck-nav .nav-count{
  min-width:82px;padding:0 6px;text-align:center;
  font-family:'JetBrains Mono','Fira Code',monospace;
  font-size:14px;font-weight:600;letter-spacing:.05em;
  color:#5E5676;font-variant-numeric:tabular-nums;
}
.deck-nav .nav-count .cur{color:#9B87C9;font-size:16px;font-weight:700}
.deck-nav.hidden{opacity:0;pointer-events:none}
/* 网页滑动版不显示导航胶囊 */
body.scroll-page .deck-nav{display:none!important}
```

**③ HTML 结构（放在 `</deck-stage>` 之后、`</body>` 之前）**：

```html
<!-- 顶部板块 Tab 栏 -->
<nav class="section-tabs hidden" id="sectionTabs" aria-label="章节导航">
  <div class="brand" id="tabsBrand">标题</div>
  <div class="tabs"></div>
</nav>

<!-- 右下角导航胶囊：‹ 当前 / 总数 › -->
<nav class="deck-nav" id="deckNav" aria-label="翻页">
  <button class="nav-btn" id="navPrev" type="button" aria-label="上一页">‹</button>
  <span class="nav-count"><span class="cur" id="counterCur">1</span><span class="sep"> / </span><span id="counterTotal">1</span></span>
  <button class="nav-btn" id="navNext" type="button" aria-label="下一页">›</button>
</nav>
```

**④ JS 同步逻辑（放在 `</body>` 前，所有 runtime.js 和 echarts 之后）**：

```html
<script>
/* ===== Tab + 导航胶囊 同步 ===== */
(function(){
  const slides = Array.from(document.querySelectorAll('.slide'));
  const tabs = document.getElementById('sectionTabs');
  const tabsContainer = tabs ? tabs.querySelector('.tabs') : null;
  const brandEl = document.getElementById('tabsBrand');
  const nav = document.getElementById('deckNav');
  const btnPrev = document.getElementById('navPrev');
  const btnNext = document.getElementById('navNext');
  const curEl = document.getElementById('counterCur');
  const totalEl = document.getElementById('counterTotal');
  if(!slides.length || !tabs || !nav) return;
  totalEl.textContent = slides.length;

  // 演讲者视图的预览 iframe 里不显示悬浮导航
  if(/[?&]preview=\d+/.test(location.search)){
    tabs.style.display = 'none';
    nav.style.display = 'none';
  }

  // --- 收集板块 ---
  const sections = [];
  slides.forEach(s=>{
    const sec = s.getAttribute('data-section');
    const label = s.getAttribute('data-section-label');
    if(sec && label && !sections.find(x=>x.id===sec)) sections.push({id:sec,label:label});
  });
  if(tabsContainer && sections.length){
    tabsContainer.innerHTML = sections.map(s=>
      `<button type="button" class="tab" data-section="${s.id}">${s.label}</button>`
    ).join('');
    tabsContainer.querySelectorAll('.tab').forEach(t=>{
      t.addEventListener('click',()=>{
        const sec = t.getAttribute('data-section');
        for(let i=0;i<slides.length;i++){
          if(slides[i].getAttribute('data-section')===sec){
            history.replaceState(null,'','#/'+(i+1));
            window.dispatchEvent(new HashChangeEvent('hashchange'));
            break;
          }
        }
      });
    });
  }
  if(brandEl){
    const coverTitle = document.querySelector('[data-deck-label="Cover"] .h1')?.textContent?.trim();
    if(coverTitle) brandEl.textContent = coverTitle.split(/[<\n]/)[0].trim();
  }

  function activeIndex(){
    const i = slides.findIndex(s=>s.classList.contains('active'));
    return i < 0 ? 0 : i;
  }

  function update(){
    const idx = activeIndex();
    const sec = slides[idx].getAttribute('data-section') || '';
    // 胶囊始终显示（含封面/目录/尾页）；Tab 仅在板块内显示
    tabs.classList.toggle('hidden', sec === '');
    curEl.textContent = idx + 1;
    btnPrev.disabled = idx === 0;
    btnNext.disabled = idx === slides.length - 1;
    if(tabsContainer){
      tabsContainer.querySelectorAll('.tab').forEach(t=>
        t.classList.toggle('active', t.getAttribute('data-section') === sec)
      );
    }
  }

  function goTo(n){
    n = Math.max(0, Math.min(slides.length-1, n));
    history.replaceState(null,'','#/'+(n+1));
    window.dispatchEvent(new HashChangeEvent('hashchange'));
  }
  btnPrev.addEventListener('click',()=>goTo(activeIndex()-1));
  btnNext.addEventListener('click',()=>goTo(activeIndex()+1));

  const mo = new MutationObserver(update);
  slides.forEach(s=>mo.observe(s,{attributes:true,attributeFilter:['class']}));
  window.addEventListener('hashchange',()=>setTimeout(update,0));
  update();
})();
</script>
```

**⑤ 尺寸与重叠的硬规则**

- 胶囊是 **一个** `position:fixed` 容器，箭头和页码是它的 flex 子元素 → 结构上不可能重叠
- 禁止出现 `.slide-counter{right:36px}` + `.page-arrow.next{right:96px}` 这种"两个绝对定位各自偏移"的写法（旧版会重叠）
- 页码用 `font-variant-numeric:tabular-nums` + `min-width:82px`，数字从 9 变 10、从 99 变 100 时胶囊宽度不跳
- 首尾页箭头用 `disabled` 变淡，**不隐藏**，避免胶囊宽度抖动、按钮位置漂移
- 窄屏（`max-width:1100px`）只缩小胶囊内边距，不改变右偏移：

```css
@media(max-width:1100px){
  .deck-nav{right:18px;bottom:18px;padding:4px 8px}
  .deck-nav .nav-btn{width:32px;height:32px}
}
```

### Step 7 · 生成第二个入口 scroll.html

**复制 `deck.html` 为 `scroll.html`**，然后只改四处：

```diff
- <title><report-name> · 横向翻页</title>
+ <title><report-name> · 网页滑动版</title>

- <body data-themes="violet-gray" ...>
+ <body class="scroll-page" data-themes="violet-gray" ...>

- <script src="./_shared/runtime.js"></script>
+ <!-- 滚动版由内置导航脚本驱动，不加载 runtime.js -->

- <nav class="section-tabs hidden" id="sectionTabs" ...>
+ <nav class="section-tabs" id="sectionTabs" ...>
```

说明：
- `body.scroll-page .deck-nav{display:none!important}` 已写在 Step 6 的 CSS 里，滚动版**不显示页码胶囊**，只保留顶部 Tab
- 滚动版顶部 Tab **常驻、永不隐藏**：去掉 `<nav>` 上的 `hidden` 类，并删除内置脚本 `setActive()` 里的 `tabs.classList.toggle('hidden', …)`；封面/目录/尾页也显示（仅不高亮任何板块）
- 滚动版用 `scroll-frame` 包装每段 + 滚动高亮，参考交付示例里的实现

### Step 7.1 · 连续阅读流（scroll.html 的核心）

滚动版**不是把 16:9 卡片一张张往下摞**，而是像文章一样连续读：无卡片边框、无阴影、无页间距，段落之间靠留白衔接。

单独放 `_shared/reading.css`，只在 `body.scroll-page` 下生效，横向版不受影响。

| 项目 | 规则 |
|------|------|
| 正文宽度 | 居中单栏 **`max-width:1160px`**（比投影版宽，减少两侧空白，更像网页） |
| 段间距 | 相邻两段合计 **56px**（`.scroll-frame` 上下各 28px），首/尾段各留 96px |
| 页框 | 宽 100%、高 auto、去阴影、去圆角、背景透明 |
| `.slide` | `position:relative`、`display:block`、`height:auto`、`transform:none`、`padding:0 32px`、`scroll-margin-top:84px` |
| 背景 | 全篇统一 `var(--bg)`；**封面也融入页面背景**（隐藏 `.cover-bg`/`.cover-scrim`，不铺底图遮罩）；章节页不再单独上色（`deco-*` 的 `::before` 置空） |
| 标题字号 | h1 42px、h2 32px、h3 22px、正文 **17px**/1.78（阅读尺度，不是投影尺度） |
| 正文/引言 | `.lede` 19px、`max-width:72ch` |
| 章节过渡页 | **压缩成标题条**：h1 30px 行内、下接一条 1px 渐隐横线，不再满屏 |
| 封面 | **与背景同色**（`background:transparent` + 隐藏 `.cover-bg`/`.cover-scrim`），h1 54px |
| 结语 | 保持居中收束，h1 56px |
| 图片 | 尊重原比例，`max-height:640px`，单栏内尽量放大 |
| 网格 | `.g4` → 2 列；`.steps` → `auto-fit minmax(210px,1fr)`；`.matrix` → 3 列 |
| 表格/代码 | 外层 `overflow-x:auto`，不缩字号 |
| 卡片 | `box-shadow:none`，只留 1px 淡紫边框 |
| 顶部 Tab | **常驻顶部，永不隐藏**（含封面/目录/尾页） |

**滚动渐显**：JS 给 `body` 加 `js-reveal` 并以 `IntersectionObserver` 逐段加 `.revealed`，CSS 侧 `opacity 0 → 1` + `translateY(26px) → 0`；`prefers-reduced-motion` 或脚本失效时直接显示，不会白屏。

```css
body.scroll-page .slide{position:relative!important;display:block!important;max-width:1160px;margin:0 auto!important;
  height:auto!important;padding:0 32px!important;background:transparent!important;transform:none!important}
body.scroll-page .scroll-frame{padding:28px 0!important;box-shadow:none!important;background:transparent!important}
body.scroll-page.js-reveal .slide{opacity:0;transform:translateY(26px)!important;transition:opacity .65s var(--ease),transform .65s var(--ease)}
body.scroll-page.js-reveal .slide.revealed{opacity:1;transform:none!important}
body.scroll-page .slide.center.tc .h1{font-size:30px!important;display:inline!important}
```

```js
const io = new IntersectionObserver(es=>es.forEach(e=>{
  if(e.isIntersecting){ e.target.classList.add('revealed'); io.unobserve(e.target); }
}),{rootMargin:'0px 0px -12% 0px',threshold:0.06});
slides.forEach(s=>io.observe(s));
```

### Step 7.2 · 竖屏适配（手机看 scroll.html）

**不要**把 1920×1080 整页 `scale()` 到手机宽度——正文会缩到 4px，等于不可读。竖屏必须**重排**，不是缩放。

做法：把竖屏规则单独放一个 `_shared/vertical.css`，两个入口都 `<link>` 它，规则只在 `body.scroll-page` + `max-width:900px` 下生效，因此不会污染横向版。

| 元素 | 竖屏规则 |
|------|---------|
| 页框 | `.scroll-frame` 宽 100vw、高 auto、去投影、去圆角 |
| `.slide` | `position:relative`、`height:auto`、`transform:none`、`padding:40px 20px 44px` |
| 标题 | `clamp()`：h1 `clamp(26px,7.2vw,34px)`，h2 `clamp(20px,5.6vw,26px)` |
| 正文 | 不小于 14px；`.lede` 15px |
| 网格 | `.g2/.g3/.g4/.steps/.matrix/.figure-grid/.vs` 全部 → `1fr` |
| 流程图 | `flex-direction:column`，箭头 `rotate(90deg)` |
| 表格 | 外层 `overflow-x:auto`，表格 `min-width:560px`，字号不压 |
| 代码 | `overflow-x:auto`，字号 11.5px 不缩到不可读 |
| 图片 | 容器仍 16:9，`width:100%`，`max-height:none` |
| 占位框 | `width:100%` |
| Tab | 高度 52px，可横向滑动，`white-space:nowrap` |
| 导航胶囊 | 不显示（`body.scroll-page .deck-nav{display:none}`） |

关键 CSS（完整版见交付示例 `_shared/vertical.css`）：

```css
@media (max-width:900px){
  body.scroll-page .scroll-frame{width:100vw!important;height:auto!important;box-shadow:none;border-radius:0}
  body.scroll-page .slide{
    position:relative!important;inset:auto!important;
    width:100%!important;height:auto!important;transform:none!important;
    padding:40px 20px 44px!important;min-height:0!important;
  }
  body.scroll-page .slide .grid.g2,
  body.scroll-page .slide .grid.g3,
  body.scroll-page .slide .grid.g4,
  body.scroll-page .slide .steps,
  body.scroll-page .slide .matrix,
  body.scroll-page .slide .figure-grid{grid-template-columns:1fr!important}
  body.scroll-page .slide .flow{flex-direction:column!important}
  body.scroll-page .slide .flow .arr{transform:rotate(90deg)}
}
```

注意：`.slide` 的宽度/高度/transform 是 JS 用内联样式写死的，竖屏覆盖**必须带 `!important`** 才能压住内联样式。

### Step 8 · 交付（不再打 zip）

直接交付生成的文件夹，不生成压缩包：

```
<OUTPUT_DIR>/<YY-MM-DD>-<report-name>-v<X.Y>/
├── deck.html
├── scroll.html
├── _shared/
└── assets/
```

**核对清单**

- 文件夹名 = `<YY-MM-DD>-<report-name>-v<X.Y>`，其中日期为输出当天、版本号按"版本探测算法"计算（跨天保留版本号递增）
- `deck.html`、`scroll.html` 都存在；HTML 引用 `./_shared/...` 与 `./assets/...` 均为**相对路径**（整个文件夹可移动、可拷走直接打开）
- `assets/` 下：imgs 命中项保留**原文件名**（含空格，引用时属性加引号）；自绘 SVG 用 `<语义名>.svg`
- 全篇 imgs 命中 / 自绘 / 占位三类数量与 Step 1.5 清单一致

---

## Tab 栏 / 导航胶囊 显示规则

| 页面 | Tab 栏 | 导航胶囊（页码+箭头） |
|------|:------:|:--------------------:|
| Cover 封面 | ❌ | ✅ 始终显示 |
| 目录 TOC | ❌ | ✅ 始终显示 |
| Section 过渡页 | ✅ 高亮当前板块 | ✅ |
| 内容页 | ✅ 高亮当前板块 | ✅ |
| Thanks 致谢 | ❌ | ✅（末页 next 置灰） |
| scroll.html 全部页面 | ✅ **常驻**（封面/目录/尾页也显示，仅不高亮） | ❌ 隐藏 |

实现方式：
- **横向版 deck.html**：Tab 用 `data-section=""` 判空隐藏；胶囊不看 `data-section`，始终显示。首末页箭头用 `disabled`，不改变布局尺寸。
- **滚动版 scroll.html**：Tab **常驻顶部、永不隐藏**——去掉 `<nav>` 的 `hidden` 类，并删除脚本 `setActive()` 里的 `tabs.classList.toggle('hidden', …)`。

---

## data-section 和 data-section-label 约定

```
<section class="slide" data-section="1" data-section-label="数据集准备" data-deck-label="Section 01">
```

- `data-section=""` → Cover / TOC / Thanks（横向版隐藏 Tab 但保留胶囊；滚动版 Tab 常驻，仅不高亮）
- `data-section="1"` → 板块 1
- `data-section="2"` → 板块 2
- ...
- `data-section-label="数据集准备"` → Tab 栏上显示的文字

---

## 主题约束（violet-gray · 白紫灰 ins 风）

详见本 skill 自带的 `assets/themes/violet-gray.css`。核心 token：

```
--bg:      #FBF9FD    /* 主背景：偏白柔紫 */
--bg-soft: #F3EFF8    /* 次背景：稍深紫灰 */
--surface: #FFFFFF
--text-1:  #2E2842    /* 深紫黑标题 */
--text-2:  #5E5676    /* 中紫灰正文 */
--text-3:  #9A93AE    /* 淡紫灰辅助 */
--accent:  #9B87C9    /* 主强调：柔紫 */
--accent-2:#B5A2D6    /* 辅强调：更柔 */
```

**Alert 卡片统一白紫色系**（不要再引入绿/红/橙辅助色）：

| 类 | 左边框 | 背景 |
|----|--------|------|
| `.alert.info` | `#9B87C9` | `rgba(155,135,201,.10)` |
| `.alert.good` | `#B5A2D6` | `rgba(181,162,214,.14)` |
| `.alert.warn` | `#6F6396` | `rgba(111,99,150,.12)` |
| `.alert.bad` | `#3D3356` | `rgba(61,51,86,.10)` |

---

## 完整示例

见仓库 [`examples/26-12-19-12-16 实习汇报-v1.0/`](examples/26-12-19-12-16%2012-16%20实习汇报-v1.0/)：28 页，含 6 个板块（基本情况 / 业务认知 / 工具与学习 / 支持性工作 / 实习体会 / 下一步计划）、个人介绍集中 1 页、顶部 Tab + 右下角导航胶囊，以及从 `<IMGS_DIR>/` 精确命中的 28 张真图。示例含完整 `_shared/`，可直接双击 `deck.html` 预览。

---

## 禁止事项

- **不要**给 section-divider slide 套深色背景
- **不要**引入 violet-gray 主题之外的颜色 token
- **不要**用两个独立绝对定位元素分别摆页码和箭头（必然重叠），一律用单一 `.deck-nav` 胶囊
- **不要**把页码写成固定 `right` 偏移去"给箭头让位"
- **不要**在首尾页用 `display:none` 隐藏箭头（会抖动），用 `disabled`
- **不要**把大体积 SVG 内联进 HTML，存成 `assets/*.svg` 再 `<img>` 引用
- **不要**用自绘图冒充真实数据结果（不得编造指标数值、趋势读数、界面细节）
- **不要**写"图片待补充"就完事，占位框必须含 原文件名 + 待补图 + 图片内容
- **不要**让 Tab 栏用胶囊渐变样式（已废弃，改为白底左标题 + 右底线）
- **不要**让 `.js` 里的 go() 函数做任何修改（runtime.js 是 html-deck skill 提供的核心）
- **不要**打 zip 包——最终交付就是文件夹本身
- **不要**在文件名里保留 Windows 非法字符（`\ / : * ? " < > |`）；report-name 必须走安全化
- **不要**用日期 glob 兜底去找 imgs——严格按 md 原文文件名精确匹配，不一致即视为缺图
- **不要**对 md 里写的扩展名做"多扩展名兜底"（写 `.png` 就只找 `.png`，找 `.jpg` 也视为未命中）
- **不要**跨天重置版本号——report-name 相同的 deck，版本号持续递增
- **不要**自动判定"重大更新"——只有用户明确说了才 `vX.Y → v(X+1).0`，否则一律 `+0.1`
- **不要**手改交付目录 `_shared/` 里的脚手架文件；脚手架一律从本 skill 自带模板整体复制，保证跨次稳定一致

---

## 致谢 / Credits

- HTML 演示运行时（`_shared/runtime.js` 等）源自 **html-deck** skill；本 skill 在其之上封装了「Markdown → 实习汇报」的领域流程、violet-gray 主题与连续阅读流。
- 主题与版式：violet-gray（白紫灰 ins 风）。

## 许可 / License

MIT License，详见仓库根目录 [`LICENSE`](LICENSE)。
