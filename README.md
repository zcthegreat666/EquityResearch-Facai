# Equity Research Skill · 股票研究技能包

Five complementary investment-research frameworks in one Claude / Cowork skill. Give it a ticker; it reasons through all five lenses plus a technical panel and renders a single letter-size, six-panel Simplified-Chinese poster.

一个 Claude / Cowork 技能包，内含五套互补的投资研究框架。输入一个股票代码，它会依次跑完五套框架加一块技术面板，最终输出一张 letter 尺寸、六宫格、全简体中文的 JPG 海报。

> **Research, not advice.** Every output is a research hypothesis or descriptive analysis — never a personalized investment recommendation, price target, or buy/sell instruction.
> **研究用途，非投资建议。** 所有输出均为研究假设或描述性分析，不构成个性化投资建议、目标价或买卖指令。

---

## Table of Contents · 目录

- [Frameworks · 框架](#frameworks--框架)
- [Install · 安装](#install--安装)
- [Usage · 用法](#usage--用法)
- [Output · 输出](#output--输出)
- [JSON Schemas · 数据结构](#json-schemas--数据结构)
- [Repository Layout · 目录结构](#repository-layout--目录结构)
- [Design Rules · 设计约束](#design-rules--设计约束)
- [Requirements · 依赖](#requirements--依赖)
- [License · 许可](#license--许可)
- [Disclaimer · 免责声明](#disclaimer--免责声明)

---

## Frameworks · 框架

| # | Framework | 中文 | Question it answers · 回答的问题 |
|---|-----------|------|-------------------------------|
| ① | **Buy-Side Equity Research Memo** | 买方研究备忘 | Is the stock mispriced, and what would change the view? 这只股票是否错误定价？什么会推翻这个判断？ |
| ② | **Serenity Alpha** | 阿尔法假设 | Which smaller company's financials does this news actually rewrite? 这条新闻真正能改写哪家小市值公司的报表？ |
| ③ | **Bayesian Intrinsic Growth Valuation** | 贝叶斯内生增速 | Does true intrinsic growth exceed the growth already implied by market cap? 真实内生增速是否高于市值已隐含的增速？ |
| ④ | **TAM-Adj-PEG** | TAM 调整 PEG | Is the valuation expensive after adjusting growth for TAM runway and quality? 用 TAM 跑道与质量调整后，估值到底贵不贵？ |
| ⑤ | **GF-DMA Health Index** | 趋势健康度 | Is the price trend supported by fundamental speed and the 20/50/100/200DMA structure? 价格趋势是否有基本面速度与均线结构支撑？ |
| ⑥ | **Candlestick-ICT** *(companion skill)* | 四套技术交叉 | What do Nison candlesticks, ICT liquidity, Wyckoff VPA and 缠论 say together? 蜡烛图 · ICT 流动性 · 威科夫量价 · 缠论四套交叉印证的结论是什么？ |

Panels ①–⑤ ship in this repo. Panel ⑥ comes from the separately installed [`candlestick-ict-analysis`](https://github.com/) skill; if it isn't installed, the poster renders with five panels.

①–⑤ 内置于本仓库；⑥ 来自单独安装的 `candlestick-ict-analysis` 技能，未安装时海报会退化为五宫格。

Each framework lives as a self-contained methodology file under `references/frameworks/`, with the verbatim source document preserved under `references/original/`.

每套框架在 `references/frameworks/` 下都是一份自包含的方法论文件；`references/original/` 保留未经改动的原始文档。

---

## Install · 安装

Clone into your Claude / Cowork skills directory:

```bash
# macOS / Linux
git clone https://github.com/<your-name>/equity-research.git \
  ~/.claude/skills/equity-research

# Windows (PowerShell)
git clone https://github.com/<your-name>/equity-research.git `
  "$env:APPDATA\Claude\skills\equity-research"
```

Install the one runtime dependency:

```bash
pip install matplotlib
# sandboxed / PEP 668 environments:
pip install matplotlib --break-system-packages
```

Restart Claude, then confirm the skill is listed. The directory name must stay `equity-research` so it matches the `name:` field in `SKILL.md`.

安装后重启 Claude 并确认技能已出现在列表中。目录名必须保持 `equity-research`，与 `SKILL.md` 里的 `name:` 字段一致。

---

## Usage · 用法

Invoke by name, or just ask a question that trips the triggers:

```text
/equity-research NVDA
analyze NVDA
帮我看看英伟达贵不贵
AMD 现在是不是超买了
这条新闻利好哪些小市值公司？
```

Triggers include: analyze this stock · is X cheap/expensive/overheated · build a memo on X · what small caps benefit from this news · implied growth · valuation health · PEG / TAM.

触发词包括：分析这只股票、X 贵不贵/是不是过热、给 X 写一份备忘、这条新闻利好哪些小盘股、隐含增速、估值健康度、PEG / TAM。

Call the renderers directly if you already have a spec:

```bash
python3 scripts/render_poster.py poster.json out.jpg   # 6-panel letter poster (default)
python3 scripts/render_card.py   spec.json   out.jpg   # single-framework card
cat spec.json | python3 scripts/render_card.py - out.jpg
```

---

## Output · 输出

The default deliverable is **one** letter-size poster at **1275 × 1650 px** (8.5 × 11 in @ 150 dpi), holding all six panels, entirely in Simplified Chinese. Individual cards are produced only on explicit request.

默认交付物是**一张** letter 尺寸海报（1275 × 1650 px，8.5 × 11 英寸 @ 150 dpi），六宫格，全简体中文。只有在明确要求时才输出单张卡片。

```
assets/
├── poster-example.jpg    ← 六宫格海报示例
└── card-example.jpg      ← 单框架卡片示例
```

<!-- Drop your own renders into assets/ and uncomment:
![六宫格海报示例](assets/poster-example.jpg)
-->

Stance colours · 立场配色: `bull` 看多（绿）· `neutral` 中性（橙）· `bear` 看空（红）。

The renderer auto-detects a CJK-capable font and falls back per glyph, so Chinese, Latin and digits all render correctly in a single line of text.

渲染脚本会自动探测支持中日韩字形的字体，并按字符逐个回退，因此中文、拉丁字母与数字可以在同一行正常显示。

---

## JSON Schemas · 数据结构

**`render_poster.py`** — header plus up to six panels:

```json
{
  "title": "英伟达 / NVDA",
  "subtitle": "六框架交叉研判",
  "asof": "2026-08-24 数据（需以最新来源为准）",
  "overall": "跨框架共识的一句话结论",
  "overall_stance": "bull",
  "panels": [
    {
      "framework": "买方研究备忘 · Buy-Side Memo",
      "stance": "bull",
      "verdict": "一到两行核心结论",
      "bullets": [
        {"label": "核心观点", "value": "……"},
        {"label": "关键催化", "value": "……"},
        {"label": "下行风险", "value": "……"}
      ]
    }
  ]
}
```

**`render_card.py`** — one framework, more room for detail:

```json
{
  "framework": "买方股票研究备忘 · Buy-Side Memo",
  "title": "英伟达 / NVDA",
  "verdict": "一句话核心结论（约 24 汉字后自动换行）",
  "stance": "bull",
  "score": "综合评分 8/10",
  "asof": "2026-08-24 数据（需以最新来源为准）",
  "sections": [
    {"label": "核心观点", "value": "……"},
    {"label": "估值",     "value": "……"},
    {"label": "关键催化", "value": "……"},
    {"label": "验证信号", "value": "……"},
    {"label": "下行风险", "value": "……"}
  ],
  "footer": "研究分析，非个性化投资建议；数据以最新来源为准。"
}
```

Field notes · 字段说明:

- `stance` — one of `bull` / `neutral` / `bear`; drives the colour bar and badge. 三选一，决定色条与徽标颜色。
- `sections` / `bullets` — 3–6 items; relabel per framework (GF-DMA → 趋势健康度 / 均线结构 / 背离 / 逃逸风险; TAM-Adj-PEG → 调整后PEG / TAM跑道 / 质量 / 分类). 3–6 条，标签随框架调整。
- `score`, `asof`, `subtitle` — optional. 可选。
- Keep each poster panel to a 1–2 line verdict plus 3–4 short bullets so the page doesn't overflow. 海报每格控制在 1–2 行结论 + 3–4 条要点，避免溢出。

---

## Repository Layout · 目录结构

```
equity-research/
├── SKILL.md                      # skill manifest + output rules · 技能清单与输出规则
├── README.md
├── LICENSE
├── scripts/
│   ├── render_poster.py          # 6-panel letter poster · 六宫格海报
│   └── render_card.py            # single-framework card · 单框架卡片
├── references/
│   ├── frameworks/               # working methodology, loaded at runtime · 运行时加载的方法论
│   │   ├── buy-side-equity-research-memo.md
│   │   ├── serenity-alpha.md
│   │   ├── bayesian-intrinsic-growth-valuation.md
│   │   ├── tam-adj-peg.md
│   │   └── gf-dma-health-index.md
│   └── original/                 # verbatim source documents · 原始文档，逐字保留
└── assets/                       # example renders · 示例图
```

---

## Design Rules · 设计约束

Four rules govern every run, and they override the templates inside the individual framework files:

以下四条规则约束每一次运行，其优先级高于各框架文件内的输出模板：

1. **Simplified Chinese only.** All deliverables are 简体中文 regardless of the language of the request; tickers and standard abbreviations (EV/Sales, PEG, DMA) keep their normal form. 全部输出为简体中文，代码与通用缩写保持原样。
2. **Condensed, not a long report.** A one-line 结论, a stance, an optional score, and 3–6 one-sentence key points. Reason with the full frameworks, then compress. 精炼交付：一行结论 + 立场 + 可选评分 + 3–6 条要点；用完整框架推理，压缩后输出。
3. **Verify live data.** Price, market cap, multiples, estimates, filings, guidance and news change constantly — confirm from current sources and clearly flag anything unverified as an assumption. 时效数据必须核验；无法核验的要明确标注为待确认假设。
4. **Separate fact from story.** Observed evidence (shipments, bookings, filings) is not the same as narrative. 已观察到的证据与叙事必须分开陈述。

---

## Requirements · 依赖

- Python 3.9+
- matplotlib
- A CJK-capable font (Noto Sans CJK, Source Han Sans, PingFang, Microsoft YaHei — auto-detected). 任一支持中日韩字形的字体，脚本自动探测。
- Optional · 可选: the `candlestick-ict-analysis` skill for panel ⑥.

---

## License · 许可

MIT — see [LICENSE](LICENSE).

The five frameworks are adapted from the open-source "Serenity Skills" set (Codex format), consolidated into a single Claude-compatible skill with the original documents preserved verbatim under `references/original/`.

五套框架改编自开源的 "Serenity Skills"（Codex 格式），整合为单一 Claude 技能包，原始文档逐字保留在 `references/original/`。

---

## Disclaimer · 免责声明

This project produces **research analysis, not personalized investment advice.** It does not issue buy or sell instructions, does not promise returns, and does not account for your financial situation, holdings, or risk tolerance. Market data may be stale or wrong; verify everything against primary sources before acting. You alone are responsible for your investment decisions.

本项目输出的是**研究分析，不是个性化投资建议**。不给出买卖指令，不承诺收益，也不考虑你的财务状况、持仓与风险承受能力。行情数据可能滞后或有误，行动前请以一手来源核验。投资决策及其后果由你自行承担。# Equity Research Skill · 股票研究技能包

[![Skill](https://img.shields.io/badge/Claude-Skill-6b5bd6)](https://docs.claude.com)
[![Python](https://img.shields.io/badge/python-3.9%2B-3776ab)](https://www.python.org/)
[![matplotlib](https://img.shields.io/badge/render-matplotlib-11557c)](https://matplotlib.org/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![Output](https://img.shields.io/badge/output-简体中文%20JPG-orange)](#output--输出)

Five complementary investment-research frameworks in one Claude / Cowork skill. Give it a ticker; it reasons through all five lenses plus a technical panel and renders a single letter-size, six-panel Simplified-Chinese poster.

一个 Claude / Cowork 技能包，内含五套互补的投资研究框架。输入一个股票代码，它会依次跑完五套框架加一块技术面板，最终输出一张 letter 尺寸、六宫格、全简体中文的 JPG 海报。

> **Research, not advice.** Every output is a research hypothesis or descriptive analysis — never a personalized investment recommendation, price target, or buy/sell instruction.
> **研究用途，非投资建议。** 所有输出均为研究假设或描述性分析，不构成个性化投资建议、目标价或买卖指令。

---

## Table of Contents · 目录

- [Frameworks · 框架](#frameworks--框架)
- [Install · 安装](#install--安装)
- [Usage · 用法](#usage--用法)
- [Output · 输出](#output--输出)
- [JSON Schemas · 数据结构](#json-schemas--数据结构)
- [Repository Layout · 目录结构](#repository-layout--目录结构)
- [Design Rules · 设计约束](#design-rules--设计约束)
- [Requirements · 依赖](#requirements--依赖)
- [License · 许可](#license--许可)
- [Disclaimer · 免责声明](#disclaimer--免责声明)

---

## Frameworks · 框架

| # | Framework | 中文 | Question it answers · 回答的问题 |
|---|-----------|------|-------------------------------|
| ① | **Buy-Side Equity Research Memo** | 买方研究备忘 | Is the stock mispriced, and what would change the view? 这只股票是否错误定价？什么会推翻这个判断？ |
| ② | **Serenity Alpha** | 阿尔法假设 | Which smaller company's financials does this news actually rewrite? 这条新闻真正能改写哪家小市值公司的报表？ |
| ③ | **Bayesian Intrinsic Growth Valuation** | 贝叶斯内生增速 | Does true intrinsic growth exceed the growth already implied by market cap? 真实内生增速是否高于市值已隐含的增速？ |
| ④ | **TAM-Adj-PEG** | TAM 调整 PEG | Is the valuation expensive after adjusting growth for TAM runway and quality? 用 TAM 跑道与质量调整后，估值到底贵不贵？ |
| ⑤ | **GF-DMA Health Index** | 趋势健康度 | Is the price trend supported by fundamental speed and the 20/50/100/200DMA structure? 价格趋势是否有基本面速度与均线结构支撑？ |
| ⑥ | **Candlestick-ICT** *(companion skill)* | 四套技术交叉 | What do Nison candlesticks, ICT liquidity, Wyckoff VPA and 缠论 say together? 蜡烛图 · ICT 流动性 · 威科夫量价 · 缠论四套交叉印证的结论是什么？ |

Panels ①–⑤ ship in this repo. Panel ⑥ comes from the separately installed [`candlestick-ict-analysis`](https://github.com/) skill; if it isn't installed, the poster renders with five panels.

①–⑤ 内置于本仓库；⑥ 来自单独安装的 `candlestick-ict-analysis` 技能，未安装时海报会退化为五宫格。

Each framework lives as a self-contained methodology file under `references/frameworks/`, with the verbatim source document preserved under `references/original/`.

每套框架在 `references/frameworks/` 下都是一份自包含的方法论文件；`references/original/` 保留未经改动的原始文档。

---

## Install · 安装

Clone into your Claude / Cowork skills directory:

```bash
# macOS / Linux
git clone https://github.com/<your-name>/equity-research.git \
  ~/.claude/skills/equity-research

# Windows (PowerShell)
git clone https://github.com/<your-name>/equity-research.git `
  "$env:APPDATA\Claude\skills\equity-research"
```

Install the one runtime dependency:

```bash
pip install matplotlib
# sandboxed / PEP 668 environments:
pip install matplotlib --break-system-packages
```

Restart Claude, then confirm the skill is listed. The directory name must stay `equity-research` so it matches the `name:` field in `SKILL.md`.

安装后重启 Claude 并确认技能已出现在列表中。目录名必须保持 `equity-research`，与 `SKILL.md` 里的 `name:` 字段一致。

---

## Usage · 用法

Invoke by name, or just ask a question that trips the triggers:

```text
/equity-research NVDA
analyze NVDA
帮我看看英伟达贵不贵
AMD 现在是不是超买了
这条新闻利好哪些小市值公司？
```

Triggers include: analyze this stock · is X cheap/expensive/overheated · build a memo on X · what small caps benefit from this news · implied growth · valuation health · PEG / TAM.

触发词包括：分析这只股票、X 贵不贵/是不是过热、给 X 写一份备忘、这条新闻利好哪些小盘股、隐含增速、估值健康度、PEG / TAM。

Call the renderers directly if you already have a spec:

```bash
python3 scripts/render_poster.py poster.json out.jpg   # 6-panel letter poster (default)
python3 scripts/render_card.py   spec.json   out.jpg   # single-framework card
cat spec.json | python3 scripts/render_card.py - out.jpg
```

---

## Output · 输出

The default deliverable is **one** letter-size poster at **1275 × 1650 px** (8.5 × 11 in @ 150 dpi), holding all six panels, entirely in Simplified Chinese. Individual cards are produced only on explicit request.

默认交付物是**一张** letter 尺寸海报（1275 × 1650 px，8.5 × 11 英寸 @ 150 dpi），六宫格，全简体中文。只有在明确要求时才输出单张卡片。

```
assets/
├── poster-example.jpg    ← 六宫格海报示例
└── card-example.jpg      ← 单框架卡片示例
```

<!-- Drop your own renders into assets/ and uncomment:
![六宫格海报示例](assets/poster-example.jpg)
-->

Stance colours · 立场配色: `bull` 看多（绿）· `neutral` 中性（橙）· `bear` 看空（红）。

The renderer auto-detects a CJK-capable font and falls back per glyph, so Chinese, Latin and digits all render correctly in a single line of text.

渲染脚本会自动探测支持中日韩字形的字体，并按字符逐个回退，因此中文、拉丁字母与数字可以在同一行正常显示。

---

## JSON Schemas · 数据结构

**`render_poster.py`** — header plus up to six panels:

```json
{
  "title": "英伟达 / NVDA",
  "subtitle": "六框架交叉研判",
  "asof": "2026-08-24 数据（需以最新来源为准）",
  "overall": "跨框架共识的一句话结论",
  "overall_stance": "bull",
  "panels": [
    {
      "framework": "买方研究备忘 · Buy-Side Memo",
      "stance": "bull",
      "verdict": "一到两行核心结论",
      "bullets": [
        {"label": "核心观点", "value": "……"},
        {"label": "关键催化", "value": "……"},
        {"label": "下行风险", "value": "……"}
      ]
    }
  ]
}
```

**`render_card.py`** — one framework, more room for detail:

```json
{
  "framework": "买方股票研究备忘 · Buy-Side Memo",
  "title": "英伟达 / NVDA",
  "verdict": "一句话核心结论（约 24 汉字后自动换行）",
  "stance": "bull",
  "score": "综合评分 8/10",
  "asof": "2026-08-24 数据（需以最新来源为准）",
  "sections": [
    {"label": "核心观点", "value": "……"},
    {"label": "估值",     "value": "……"},
    {"label": "关键催化", "value": "……"},
    {"label": "验证信号", "value": "……"},
    {"label": "下行风险", "value": "……"}
  ],
  "footer": "研究分析，非个性化投资建议；数据以最新来源为准。"
}
```

Field notes · 字段说明:

- `stance` — one of `bull` / `neutral` / `bear`; drives the colour bar and badge. 三选一，决定色条与徽标颜色。
- `sections` / `bullets` — 3–6 items; relabel per framework (GF-DMA → 趋势健康度 / 均线结构 / 背离 / 逃逸风险; TAM-Adj-PEG → 调整后PEG / TAM跑道 / 质量 / 分类). 3–6 条，标签随框架调整。
- `score`, `asof`, `subtitle` — optional. 可选。
- Keep each poster panel to a 1–2 line verdict plus 3–4 short bullets so the page doesn't overflow. 海报每格控制在 1–2 行结论 + 3–4 条要点，避免溢出。

---

## Repository Layout · 目录结构

```
equity-research/
├── SKILL.md                      # skill manifest + output rules · 技能清单与输出规则
├── README.md
├── LICENSE
├── scripts/
│   ├── render_poster.py          # 6-panel letter poster · 六宫格海报
│   └── render_card.py            # single-framework card · 单框架卡片
├── references/
│   ├── frameworks/               # working methodology, loaded at runtime · 运行时加载的方法论
│   │   ├── buy-side-equity-research-memo.md
│   │   ├── serenity-alpha.md
│   │   ├── bayesian-intrinsic-growth-valuation.md
│   │   ├── tam-adj-peg.md
│   │   └── gf-dma-health-index.md
│   └── original/                 # verbatim source documents · 原始文档，逐字保留
└── assets/                       # example renders · 示例图
```

---

## Design Rules · 设计约束

Four rules govern every run, and they override the templates inside the individual framework files:

以下四条规则约束每一次运行，其优先级高于各框架文件内的输出模板：

1. **Simplified Chinese only.** All deliverables are 简体中文 regardless of the language of the request; tickers and standard abbreviations (EV/Sales, PEG, DMA) keep their normal form. 全部输出为简体中文，代码与通用缩写保持原样。
2. **Condensed, not a long report.** A one-line 结论, a stance, an optional score, and 3–6 one-sentence key points. Reason with the full frameworks, then compress. 精炼交付：一行结论 + 立场 + 可选评分 + 3–6 条要点；用完整框架推理，压缩后输出。
3. **Verify live data.** Price, market cap, multiples, estimates, filings, guidance and news change constantly — confirm from current sources and clearly flag anything unverified as an assumption. 时效数据必须核验；无法核验的要明确标注为待确认假设。
4. **Separate fact from story.** Observed evidence (shipments, bookings, filings) is not the same as narrative. 已观察到的证据与叙事必须分开陈述。

---

## Requirements · 依赖

- Python 3.9+
- matplotlib
- A CJK-capable font (Noto Sans CJK, Source Han Sans, PingFang, Microsoft YaHei — auto-detected). 任一支持中日韩字形的字体，脚本自动探测。
- Optional · 可选: the `candlestick-ict-analysis` skill for panel ⑥.

---

## License · 许可

MIT — see [LICENSE](LICENSE).

The five frameworks are adapted from the open-source "Serenity Skills" set (Codex format), consolidated into a single Claude-compatible skill with the original documents preserved verbatim under `references/original/`.

五套框架改编自开源的 "Serenity Skills"（Codex 格式），整合为单一 Claude 技能包，原始文档逐字保留在 `references/original/`。

---

## Disclaimer · 免责声明

This project produces **research analysis, not personalized investment advice.** It does not issue buy or sell instructions, does not promise returns, and does not account for your financial situation, holdings, or risk tolerance. Market data may be stale or wrong; verify everything against primary sources before acting. You alone are responsible for your investment decisions.

本项目输出的是**研究分析，不是个性化投资建议**。不给出买卖指令，不承诺收益，也不考虑你的财务状况、持仓与风险承受能力。行情数据可能滞后或有误，行动前请以一手来源核验。投资决策及其后果由你自行承担。
