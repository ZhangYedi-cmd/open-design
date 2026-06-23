# 美团到餐 PC · MTD 通用（经营宝风格）— Open Design DesignSystem

> `od-design-system-project/v1` · Category: Enterprise & Operations · Surface: web
>
> 面向到餐 B 端 PC（**经营宝 / 经营参谋 / 数据看板**）高保真原型的可复用设计系统包。约束真实 `@ss/mtd-react3` 组件用法、经营宝内容区边界、容器层 token、自绘指标/图表/表格规则。

## Product Overview

This design-system package describes **经营宝 / 经营参谋**, the Meituan 到餐 B-end **PC analytics workspace/platform** for 餐饮 merchants. The product **provides** 商家 with transaction analytics, trend comparison, store/product ranking, and report export, and this package **includes** the real `@ss/mtd-react3` runtime, container-layer tokens, and self-drawn business modules **designed** to generate its content-area prototypes.

「经营宝 / 经营参谋」是美团到餐面向 **B 端餐饮商家**（连锁品牌运营、单店老板、大区督导）的经营分析工作台，运行在 **PC 桌面 Web**。商家在这里看交易额 / 订单量 / 客单价、查渠道与商品构成、对比历史趋势、定位低动销门店、导出报表。

- **主要 UI 形态**（详见 `DESIGN.md` §8 页型）：
  - 单栏分析页（筛选区 → 核心指标 → 趋势/归因 → 构成/排行 → 明细表）
  - 数据看板（KPI 带 + 多张全宽分析卡）
  - 录入 / 详情表单页
  - 经营首页工作台（任务卡 → 指标总览 → 洞察卡 → 宫格入口）
- **核心能力**（源自 `source_examples/components.html` 与 `source_examples/patterns/`）：按品牌/周期/门店筛选、核心指标带、趋势与构成图表、构成/排行、明细表 + 分页、洞察跳转。
- **技术底座**：真实 `@ss/mtd-react3`（LEEZ 黄主题，UMD 全局 `window["mtd-react3"]`，v0.12.14-rc.0）+ React 18 + 容器层 token + 自绘业务模块。

**边界铁律**：本系统只生成经营宝 / 经营参谋的**内容区**，**不生成**美团宿主顶部导航、左侧导航、账号栏或全局应用壳。真实控件优先用 MTD，**组件用法以 `mtd` CLI（`@ss/mtd-cli`）为唯一真值**，禁凭记忆或类比 antd 猜测。

## Source（来源）

本包由本地包 **导入**进当前 Open Design 项目工作区：

- 源文件夹（linked local code）：`/Users/yedizhang/Downloads/meituan-diner-pc-mtd`
- 蒸馏链路：`mtd-pc-d2c` skill 的 `scene-knowledge/`（6 场景原始观察）→ `references/design/`（通用化 patterns/micros/templates/global）→ 本包（DESIGN.md 规则 / colors_and_type.css 契约 / components.html 渲染）。
- token 出处：`tools/mtd_spec.json`（UI-B 基础规范）+ `references/design/global/`，68 个 token 全部 source-backed。
- 组件证据：真实 `@ss/mtd-react3` UMD，组件用法逐个经 `mtd info` / `mtd demo` 确认。
- 导入证据留底：`context/source-context.md`（setup 记录）、`context/local-code/meituan-diner-pc-mtd.md`（本地 intake 证据note）+ `context/local-code/meituan-diner-pc-mtd/files/`（命令写入的快照）。

## Package Contents（包内容）

```
.
├── DESIGN.md                     # 规范唯一真值：产品上下文 / 颜色 / 排版 / 间距 / 布局 / 组件 / 动效 / 文案 / 反例
├── README.md                     # 本文件：可复用包指南
├── SKILL.md                      # agent 可用 skill 入口（YAML frontmatter + 使用指引）
├── colors_and_type.css           # 68 token 契约（:root）+ @font-face 绑定品牌图标字体
├── manifest.json                 # 包入口与文件索引（od-design-system-project/v1）
├── design-tokens.json            # 机器可读 token 缓存
├── components.manifest.json      # fixture / 已验证 MTD 组件清单
├── assets/                       # 真实运行时（字节级保留）
│   ├── mtd-react3.min.js         #   @ss/mtd-react3 UMD（window["mtd-react3"]）
│   ├── mtd-react3.yellow.min.css #   LEEZ 黄主题（组件内部皮肤自治）
│   ├── react.production.min.js / react-dom.production.min.js
│   ├── fonts/ · fonts-archive/   #   iconfont 全套
├── fonts/                        # 品牌图标字体（在 colors_and_type.css 以 @font-face 绑定）
│   ├── iconfont.woff · .ttf · .svg
│   └── icon.css                  #   图标码位表
├── preview/                      # 聚焦评审卡（见下方 Preview Manifest）
├── source_examples/              # 高信号源：真实 MTD fixture + 设计层 patterns + 场景留底
│   ├── components.html           #   token 速览 + 真组件画廊 + 完整分析页（mtd CLI 确认）
│   ├── patterns/                 #   patterns/micros/templates/global/conventions 原文
│   └── scenes/                   #   6 个场景原始 DESIGN 留底
├── ui_kits/app/                  # 可运行 applied kit：交易分析页（React+Babel+MTD UMD）
└── context/                      # 导入证据与 provenance
```

> **关于 `build/`**：本系统是 **Web 组件库形态**（`@ss/mtd-react3`），源证据中**不含**桌面安装包图标 / 托盘图标 / 应用图标等 `build/resources` 运行时图标，因此按真实证据**不创建空 `build/`**。品牌图标资产以 `fonts/` 形式字节级保留，并在 `colors_and_type.css` 用 `@font-face` 绑定，`preview/brand-assets.html` 以 `<object>` / `<img>` / CSS `url()` 实加载。

## Preview Manifest

聚焦评审卡，每张可在右侧 `Design System` 标签页打开。

| 预览卡 | 评审要点 | 演示的 source-backed 内容 |
|---|---|---|
| `preview/colors-primary.html` | 画布/卡面、文字阶梯、品牌黄、语义色、图表固定语义是否齐全且配比正确 | `colors_and_type.css` 颜色 token；DESIGN §3 色彩铁律（黄只识别、蓝承洞察、token-only） |
| `preview/typography-specimens.html` | 字号阶梯落差、≥20px 大数字 numeric、字重区分选中态、品牌图标字体渲染 | `--text-*` / `--font-numeric`；`fonts/iconfont.*`（@font-face）；DESIGN §4 R8/R10/R11/R16 |
| `preview/spacing-tokens.html` | 4px 基准间距阶梯与各档用途 | `--space-1…12`；DESIGN §5 间距节奏 |
| `preview/spacing-radius.html` | 圆角外大内小嵌套、主卡不描边、raised 投影 | `--radius-*` / `--elev-*`；DESIGN §5 R1/R2 |
| `preview/components-controls.html` | **真实 `@ss/mtd-react3` 控件**实渲染：Select/RangePicker/Radio/Table/Pagination/Tabs/Tag/Tooltip/Link/Icon/Checkbox/Button | `assets/mtd-react3.min.js` + 黄主题；`components.manifest.json` 已验证组件；DESIGN §6 用法表 |
| `preview/components-business.html` | 自绘业务模块：metric-card 指标带 / bar-chart 趋势 + 洞察 / content-card micros / 表格密度 | `--chart-*` / `--font-numeric` / accent-bar；DESIGN §6 custom 清单、§7 micros |
| `preview/brand-assets.html` | 品牌图标字体字形墙 + 原始 SVG 文件直引 + 保留资产清单 | `fonts/iconfont.woff·ttf·svg` + `assets/` 运行时（real `<object>`/`<img>`/CSS `url()`） |

## Reuse Workflow（复用流程）

给后续到餐 B 端 PC 原型任务：

1. **读规则**：先读 `DESIGN.md`（边界铁律 + 颜色/排版/组件用法表 + 页型），再读 `SKILL.md`。
2. **绑 token**：把 `colors_and_type.css` 的 `:root` 复制进原型首个 `<style>`，或直接 `<link>` 本文件。
3. **挂真组件**：在原型里引 `assets/mtd-react3.min.js` + `assets/mtd-react3.yellow.min.css`，从 `window["mtd-react3"]` 取组件；用法照抄 `source_examples/components.html` / `ui_kits/app/components/`，**新增组件先 `mtd info <名>`**。
4. **拼页型**：按 `DESIGN.md` §8 选页型（分析页必须含筛选区/核心指标/趋势归因/构成排行/明细表），用 `ui_kits/app/` 作组合起点。
5. **自查**：对照 `source_examples/patterns/global/golden-rules.md`（R1–R19）与 `source_examples/patterns/conventions/visual-self-check.md`，并跑 §11 反例清单。
6. **数据诚实**：样例数据业务可信，不写夸张营销指标；无真实值留占位。

## When To Use

- 到餐 PC 交易 / 商品 / 客群 / 门店经营分析页
- 经营参谋数据看板
- 含筛选、指标、图表、表格的运营工作台
- 录入 / 详情类 B 端表单页

## When Not To Use

- 移动端 MRN 页面（走 `@leez/mrn-b`）
- C 端消费者页面
- 品牌营销落地页
- 不使用 MTD 的通用网页

## Provenance

Formalized by Open Design from candidate e420e230-b2d5-4152-9222-f4c61cdddf26.
