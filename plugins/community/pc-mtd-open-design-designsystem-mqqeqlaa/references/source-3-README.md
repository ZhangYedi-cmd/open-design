# UI Kit · 交易分析页（applied interface kit）

把本设计系统的零件组合成一个**业务可信的单栏分析页内容区**（交易分析），用真实 `@ss/mtd-react3` 控件 + 容器层 token + 自绘业务模块。这是给未来 agent 的「怎么把规则拼成一个真实页面」的可运行样例。

> 边界：只渲染**内容区**（维度切换 / 查询 / 指标 / 趋势 / 明细 / 排行 / 洞察），**不含**宿主顶部导航、左侧导航、账号栏。

## Structure

```
ui_kits/app/
├── index.html              # 可运行入口：React+Babel+MTD UMD，加载 components/ 并 render <App/>
├── README.md               # 本文件
└── components/
    ├── ViewNav.jsx          # navigation：维度切换导航（view-switcher，内容区内 MTD Tabs）
    ├── QueryInputBar.jsx    # input/composer：查询/筛选输入条（MTD Select/RangePicker/Radio/Button）
    ├── MetricStrip.jsx      # 核心指标带（custom，大数字 --font-numeric）
    ├── TrendChart.jsx       # bar-chart 趋势 + 洞察块（custom，色走 --chart-*）
    ├── DetailTable.jsx      # 明细表 + 分页（MTD Table data/dataKey/label/render + Pagination）
    ├── RankList.jsx         # list rail：门店/商品 Top 排行 rail
    ├── InsightMessage.jsx   # message：单条经营洞察/提醒条目
    ├── InsightMessages.jsx  # chat area：智能洞察消息流（组合多条 InsightMessage）
    └── App.jsx              # app shell：把上述角色组合成交易分析内容区（暴露 window.App）
```

每个组件文件结尾把组件挂到浏览器全局（`window.ViewNav` … `window.App`）。`index.html` 用 `<script type="text/babel" src="components/*.jsx">` 顺序加载（leaf 在前、App 最后），再 `root.render(<App/>)`。

## Usage

1. `index.html` 依赖同包的 `../../assets/`（MTD UMD + 黄主题 CSS）与 `../../colors_and_type.css`（容器层 token）。React/ReactDOM/Babel 走 unpkg CDN。
2. 本地预览起静态服务器（`file://` 下 Babel 加载本地 `.jsx` 可能被浏览器拦）：包根目录 `python3 -m http.server 8080`，访问 `http://localhost:8080/ui_kits/app/`。
3. 复用：把某个角色组件（如 `MetricStrip.jsx` / `RankList.jsx` / `InsightMessages.jsx`）整体 copy 进新原型，或把 `App.jsx` 的组合骨架作为新分析页起点；MTD 控件用法照抄 `QueryInputBar.jsx` / `DetailTable.jsx`，**新增 MTD 组件先 `mtd info`**。

## Design Notes

- **MTD 优先（R19）**：查询与表格用真组件（Select/RangePicker/Radio/Tabs/Table/Pagination/Button）；指标卡、趋势、排行、洞察 `mtd list` 无覆盖，用 token 自绘。
- **控件内部禁外覆（R12）**：组件文字色 / 选中态由 MTD 自治，kit 只决定挂哪个组件、传哪些 props、放哪个槽。
- **大数字 numeric（R8/R11）**：指标值、趋势数字、排行数值走 `--font-numeric`，数字与单位底对齐。
- **黄只做识别（R3）**：标题前 `accent-bar` 黄条强调、view-switcher 选中底色，黄底配深字，无大面积品牌黄背景。
- **layout / colors / typography / tokens 唯一来源**：所有容器层取值走 `../../colors_and_type.css`，无规范外 hex。

## Source

- 组合骨架与 MTD 用法源自 `source_examples/components.html` 第③段「完整分析页样例」（经 mtd CLI 确认）。
- 页型结构源自 `source_examples/patterns/templates/analysis-page-template.md` 与 `DESIGN.md` §8「单栏分析页」。
- ViewNav / RankList / InsightMessages 对应 `source_examples/patterns/patterns/view-switcher.md`、`metric-card.md`、`content-card.md` 等设计层 pattern；视觉铁律源自 `source_examples/patterns/global/golden-rules.md`（R1–R19）。
