<div align="center">
  <img src="assets/banner.svg" alt="rarity-meeting" width="100%">
  <br><br>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-9B87C9.svg"></a>
  <img alt="Agent Skill" src="https://img.shields.io/badge/Agent%20Skill-SKILL.md-9B87C9.svg">
  <img alt="No build / offline" src="https://img.shields.io/badge/build-none%20%C2%B7%20offline-9B87C9.svg">
  <img alt="lang" src="https://img.shields.io/badge/lang-%E4%B8%AD%E6%96%87%20%7C%20English-9B87C9.svg">
</div>

# rarity-meeting · Markdown → 实习汇报演示文稿

> 一个 **Agent Skill**：把一份 Markdown 实习汇报笔记，变成两份**好看、稳定**的 HTML 演示文稿 —— 横向翻页版 `deck.html` + 网页滑动版 `scroll.html`。
> 适用于 **Trae**、**Claude Code** 等任何支持 `SKILL.md` 的 Agent。
>
> 本 skill 由 [`rarity-deck`](https://github.com/JiangRarity/rarity-deck) 派生，针对**实习 / 工作汇报**场景定制：默认把产物输出到 `实习汇报` 目录，并把个人介绍等信息压缩到单页呈现。

---

## ✨ 为什么它好看又稳

- **好看**：内置 `violet-gray`「白紫灰 ins 风」主题，统一色彩 token；**学术期刊式图片排版** —— 尊重原图宽高比，不裁切坐标轴 / 刻度 / 图例。
- **稳定**：脚手架 `_shared/` 随 skill 打包，每次生成**从模板整体复制**，跨次结果一致；**零构建、纯离线**，所有引用都是相对路径，整个文件夹可拷走直接打开。
- **双入口**：投影用横向翻页版（键盘 / 导航胶囊翻页），阅读 / 分享用网页滑动版（像文章一样连续滚动，顶部 Tab 常驻、滚动渐显，手机竖屏自适应）。
- **图片有规范**：命中真图 → 自绘 SVG（仅概念 / 流程类）→ 缺图占位框，三级优先级，**绝不编造实验数据**。
- **汇报场景优化**：个人信息类的多个小节默认压到一页，避免翻页时「薄页」；目录分节即顶部 Tab，可一键定位对应板块。

## 🎬 效果预览

仓库内附一个真实示例（**完整可运行版**，已含 `_shared/`）：

```
examples/26-12-19-12-16 实习汇报-v1.0/
├── deck.html      ← 横向翻页版
├── scroll.html    ← 网页滑动版（顶部 Tab + 滚动渐显）
├── _shared/       ← 自包含脚手架
└── assets/        ← 28 张真图
```

直接双击 `examples/26-12-19-12-16%2012-16%20实习汇报-v1.0/deck.html` 即可看效果；`scroll.html` 适合滑动阅读与手机浏览。

## 📦 仓库结构

```
rarity-meeting/
├── SKILL.md                 # skill 本体（Agent 的作业指导书）
├── README.md
├── LICENSE                  # MIT
├── _shared/                 # 稳定脚手架：主题 / 运行时 / 阅读流 / 竖屏适配 …
│   ├── themes/violet-gray.css
│   ├── runtime.js  base.css  decorations.css  fonts.css
│   ├── reading.css  vertical.css
│   └── hljs/  animations/  echarts…（图表 / 高亮 / 动效，可选）
├── assets/
│   ├── banner.svg           # 本 README 顶图
│   └── themes/violet-gray.css
└── examples/                # 真实示例（完整可运行）
    └── 26-12-19-12-16 实习汇报-v1.0/
```

## 🚀 安装

> 通用做法：**把整个 `rarity-meeting/` 文件夹放进你的 Agent 的 skills 目录**即可。下面是两个代表性平台的路径示例。

**获取源码**

```bash
git clone https://github.com/JiangRarity/rarity-meeting.git
```

**① Trae**

```text
# 项目级（随项目走）
<your-project>/.trae/skills/rarity-meeting/

# 用户级（全局，仅供参考，视你的 Trae 版本而定）
~/.trae/skills/rarity-meeting/
```

**② Claude Code**

```text
# 个人级（全局）
~/.claude/skills/rarity-meeting/

# 项目级
<your-project>/.claude/skills/rarity-meeting/
```

安装好后，Agent 会在你提到「做实习汇报 / 把这份 Markdown 转成 PPT / 生成演示文稿」时自动调用本 skill；也可显式调用：`/rarity-meeting`。

## ⚙️ 配置（重要）

本 skill 通过**约定目录**取图和输出。首次使用前，请确认这三处路径（详见 `SKILL.md` 顶部「⚙️ 配置」表）：

| 变量 | 含义 | 默认示例 |
|------|------|---------|
| `SKILL_DIR` | 本 skill 所在目录 | 自动定位（`SKILL.md` 所在目录） |
| `IMGS_DIR` | 图片库目录（按文件名精确匹配取图） | `D:/MyBrain/imgs` |
| `OUTPUT_DIR` | 汇报输出目录 | `D:/MyBrain/Projects/实习/实习汇报` |

**两种配置方式（任选其一）**

1. **改默认值**：编辑 `SKILL.md` 顶部「⚙️ 配置」表，把上表"默认示例"换成你自己的路径，一次配置长期有效。
2. **使用时告知**：生成时直接告诉 Agent 你的图片目录 / 输出目录即可。

> 若两个目录未指定、或指向的目录不存在，**Agent 会主动询问你**，不会臆测路径。

## 🧭 使用

1. 准备一份 Markdown 实习汇报笔记（含标题、分节、表格、图片引用均可）。
2. 对 Agent 说，例如：**「把 `path/to/实习汇报.md` 做成实习汇报」**。
3. Agent 会先列出**图片清单**（命中 / 可自绘 / 需补图）让你确认，再生成产物。
4. 产物是一个文件夹：

```text
<OUTPUT_DIR>/<YY-MM-DD>-<report-name>-v<X.Y>/
├── deck.html      # 横向翻页版
├── scroll.html    # 网页滑动版
├── _shared/       # 自包含脚手架（相对路径）
└── assets/        # 图片与自绘 SVG
```

> 版本号规则：首次 `v1.0`，同名报告每次 `+0.1`（跨天保留），除非你明确说"这次是重大更新"才进大版本。

## 🎨 主题与样式

内置 `violet-gray` 主题（核心 token）：

```
--bg: #FBF9FD   --surface: #FFFFFF  --text-1: #2E2842
--bg-soft: #F3EFF8  --accent: #9B87C9  --accent-2: #B5A2D6
```

- 横向版：紧凑投影尺寸，适合现场讲解。
- 滚动版：单栏 1160px、正文 17px、图片更大，**顶部 Tab 常驻**、滚动渐显、封面与网页背景同色，更像网页文章。
- 竖屏（≤900px）：自动重排为单列，适配手机阅读。

## 🖼️ 图片规则（简版）

| 情况 | 处理 |
|------|------|
| `IMGS_DIR` 精确命中 | 复制真图到 `assets/`，原名引用 |
| 未命中 + 概念 / 流程 / 形态类 | 自绘 SVG（仅结构与形态，不标数值） |
| 未命中 + 证据类（截图 / 数据 / 照片） | 16:9 占位框（含原文件名 + 待补图 + 内容说明） |

---

## 📄 License

本项目基于 [MIT License](LICENSE) 开源。

## 🙏 致谢

- 本 skill 派生自 [`rarity-deck`](https://github.com/JiangRarity/rarity-deck)。
- HTML 演示运行时（`_shared/runtime.js` 等）源自 **html-deck** skill；在其之上封装了「Markdown → 实习汇报」的领域流程、`violet-gray` 主题与连续阅读流。

---

## English Quick Start

**rarity-meeting** is an Agent Skill derived from `rarity-deck` that turns a Markdown internship report into two polished, self-contained HTML decks:

1. `deck.html` — horizontal, keyboard/pager-navigated slides (for presenting).
2. `scroll.html` — a continuous, article-like web page with persistent section tabs and scroll-reveal (great for sharing & mobile).

**Key features**: a hand-tuned `violet-gray` theme, academic-journal image layout (keeps original aspect ratio, never crops axes/legends), a stable vendored scaffold (`_shared/`, no build, fully offline), and a strict image policy (real image → self-drawn SVG → placeholder; never fabricate data).

**Install**: drop the whole `rarity-meeting/` folder into your agent's skills directory, e.g. `~/.claude/skills/rarity-meeting/` (Claude Code) or `<project>/.trae/skills/rarity-meeting/` (Trae). Any agent that supports `SKILL.md` works.

**Configure** (in `SKILL.md` → "⚙️ 配置"): set `IMGS_DIR` (your image library) and `OUTPUT_DIR` (where decks are written, defaults to the internship-report folder). If unset, the agent will ask you before proceeding.

**Usage**: tell the agent e.g. *"turn `internship-report.md` into an internship meeting deck"*, confirm the image list it proposes, then open the generated `deck.html` / `scroll.html`.

**License**: MIT.
