---
name: meituan-diner-pc-mtd
description: 美团到餐 B 端 PC（经营宝 / 经营参谋 / 数据看板）高保真原型设计系统。约束真实 @ss/mtd-react3 组件用法、经营宝内容区边界、容器层 token、自绘指标/图表/表格规则。当任务是到餐商家经营分析、数据看板、运营工作台、B 端录入/详情页，或要求用真实 MTD（@ss/mtd-react3）控件 + 黄主题出 PC 高保真原型时使用。
user-invocable: true
---

# 美团到餐 PC · MTD 通用（经营宝风格）— Skill

到餐 B 端 PC 经营分析类高保真原型的设计系统 skill。产出 HTML 原型时，**真实控件优先用 `@ss/mtd-react3`**，容器层与自绘业务模块走本包 token，只渲染**内容区**、不渲染宿主导航壳。

## What's inside

- `DESIGN.md` — 规范唯一真值：产品上下文 / 颜色 / 排版 / 间距 / 布局 / 组件用法表 / 页型 / 动效 / 文案 / 反例。
- `README.md` — 可复用包指南：Product Overview、来源、包内容、Preview Manifest、复用流程、适用/不适用边界。
- `colors_and_type.css` — 68 token 契约（`:root`）+ 品牌图标字体 `@font-face` 绑定。可直接复制进原型首个 `<style>`。
- `design-tokens.json` / `components.manifest.json` — 机器可读 token 与已验证 MTD 组件清单。
- `assets/` — 真实运行时（字节级保留）：`mtd-react3.min.js`（UMD，`window["mtd-react3"]`）、`mtd-react3.yellow.min.css`（黄主题）、React/ReactDOM、iconfont。
- `fonts/` — 品牌图标字体（已在 `colors_and_type.css` `@font-face` 绑定）。
- `preview/` — 聚焦评审卡（colors / typography / spacing / radius / 真实 MTD 控件 / 自绘业务模块 / 品牌资产）。
- `source_examples/` — 高信号源：真实 MTD `components.html` fixture + 设计层 `patterns/` + 6 场景 `scenes/` 留底。
- `ui_kits/app/` — 可运行 applied kit：交易分析页（React+Babel+MTD UMD，组件挂 `window.*`）。
- `context/` — 导入证据与 provenance（setup 记录 + 本地 intake 证据 note + 快照）。

> 本系统是 Web 组件库形态，源证据无桌面安装/托盘/应用图标，故无 `build/`；品牌图标资产以 `fonts/` 保留。

## Source Context

由本地包 `/Users/yedizhang/Downloads/meituan-diner-pc-mtd` 导入。蒸馏链路：`mtd-pc-d2c` skill 的 6 场景 scene-knowledge → `references/design/` 通用层 → 本包。token 出自 `tools/mtd_spec.json`（UI-B 基础规范），68 个全部 source-backed；组件用法逐个经 `mtd` CLI（`@ss/mtd-cli`）确认。证据留底见 `context/local-code/meituan-diner-pc-mtd.md` 及其 `files/` 快照。

## When to use this skill

- 到餐 PC 交易 / 商品 / 客群 / 门店经营分析页
- 经营参谋数据看板（KPI 带 + 多图表）
- 含筛选、指标、图表、表格的运营工作台
- 录入 / 详情类 B 端表单页
- 任何要求「用真实 MTD（@ss/mtd-react3）控件 + 黄主题」出到餐 PC 高保真 HTML 原型的任务

Use this skill to build high-fidelity **prototypes / mockups** and applied **interfaces** for the surfaces above — it is **designed** for production-grade 到餐 PC analytics **artifacts**, not generic web pages.

**不适用**：移动端 MRN（走 `@leez/mrn-b`）、C 端消费者页、品牌营销落地页、不使用 MTD 的通用网页。

## How to use

按顺序读，再动手：

1. 读 `README.md`（Product Overview + 复用流程 + 边界）与 `DESIGN.md`（边界铁律 + 颜色/排版/间距/布局 + §6 组件用法表 + §8 页型 + §11 反例）。
2. 绑 token：复制 `colors_and_type.css` 的 `:root` 进原型首个 `<style>`，或 `<link>` 本文件。
3. 看真组件用法：`source_examples/components.html` + `ui_kits/app/components/*.jsx`；引 `assets/mtd-react3.min.js` + `assets/mtd-react3.yellow.min.css`，从 `window["mtd-react3"]` 取组件。**新增 MTD 组件先 `mtd info <名>`，禁猜 antd API。**
4. 看页型骨架：`source_examples/patterns/templates/` + `ui_kits/app/index.html`（单栏分析页起点）。
5. 看视觉证据：`preview/` 各卡；`assets/` / `fonts/` 取真实运行时与图标。
6. 自查：`source_examples/patterns/global/golden-rules.md`（R1–R19）+ `source_examples/patterns/conventions/visual-self-check.md` + `DESIGN.md` §11 反例。

## Design System Highlights

- **完整 token 体系**：colors / typography / spacing / radius / shadows / motion / layout / interaction 全部 token 化，集中在 `colors_and_type.css`（68 个 source-backed token）。
- **真实 MTD 优先（R19）**：能用 MTD 的控件必用真组件（Select/RangePicker/Radio/Table/Pagination/Tabs/Tag/Tooltip/Link/Icon/Checkbox/Button）；`mtd list` 无覆盖才自绘（指标卡/图表/业务卡/micros）。
- **组件内部禁外覆（R12）**：MTD 文字色/图标色/选中态自治，只决定挂哪个组件、传哪些 props、放哪个槽。
- **token 唯一来源**：容器层与自绘模块走 `colors_and_type.css`，禁规范外 hex / 近似色 / 纯黑分隔线。
- **品牌黄只识别（R3）**：选中态/强调边/局部胶囊；黄底配深字 `--accent-on`，无大面积黄背景。
- **大数字 numeric（R8/R11）**：≥20px 指标用 `--font-numeric`，数字与单位底对齐。
- **内容区边界**：只出经营宝/经营参谋内容区，不出宿主顶部/左侧导航壳。
- **数据诚实**：样例业务可信，不写夸张营销指标；无真实值留占位。
