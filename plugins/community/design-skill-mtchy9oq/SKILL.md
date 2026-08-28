---
name: zhinengzhanggui-design
description: 在没有设计稿的情况下，为智能掌柜（美团商家侧 AI 生意助手）产出手机端 HTML 页面原型。适用于：帮商家助手出一版聊天页/欢迎页原型、把一个经营问答场景画成可点开的页面、给需求评审或方案讨论垫一稿接近线上视觉的界面。产出是可直接在浏览器打开的原型稿，自带智能掌柜的品牌视觉（紫罗兰聊天世界、店员语气文案），无需另配设计资源。
user-invocable: true
---

# 智能掌柜 Design Skill

## 读取顺序（按需分层，不必全读）

1. **`readme.md`** — 有什么：单位约定、内容语气、视觉基础、图标纪律。三个最容易翻车的点见下。
2. **`judgment.md`** — 什么时候用哪个：17 条 WHY/WHEN/HOW/WHAT 决策条目（页面级 / 消息流 / 视觉语言 / 交互反馈 / 内容语气）。**动手前必读 A 组（页面级），定世界与骨架。**
3. **`templates/README.md`** — 整页怎么搭：画布、z-index 栈、两种页面态的固定结构；起步文件 `templates/assistant-chat/AssistantChat.dc.html`。
4. **`components/<组>/<名>.prompt.md`** — 单组件的具体值与禁忌；`.d.ts` 是 props 契约。
5. **`mtd/`** — 需要弹窗/选择器/开关等通用交互件时：`mapping.md`（哪些能用哪些禁用）→ `components-mtd.md`（接入方式与实证 API）→ `mtd-overrides.css`（蓝→紫，必须加载）。

## 运行时模板（写死，勿改顺序）

```html
<link rel="stylesheet" href="https://s3plus.meituan.net/v1/mss_29f02df7dcb14a83951095a86f204dfb/mtd-react-mobile/site/mtd-mobile.1.1.12.css">
<link rel="stylesheet" href="styles.css">
<link rel="stylesheet" href="mtd/mtd-overrides.css">

<script src="https://unpkg.com/react@17.0.2/umd/react.production.min.js"></script>
<script src="https://unpkg.com/react-dom@17.0.2/umd/react-dom.production.min.js"></script>
<script src="https://s3plus.meituan.net/v1/mss_29f02df7dcb14a83951095a86f204dfb/mtd-react-mobile/site/mtd-react-mobile.1.1.12.min.js"></script>
<script>
  const MTD = window['mtd-react-mobile']   // 全局名带连字符，方括号取
  ReactDOM.render(<App />, root)            // React 17：不是 createRoot
</script>
```

- React **pin 17.0.2**（MTD bundle 是 legacy 生命周期写法，18 告警、19 崩）。
- 不需要 MTD 交互件的纯静态稿，可省去三个 MTD/React 之外的文件引用，直接静态 HTML + `styles.css`。
- 若产出环境无法运行 React（如受限沙箱），降级为静态 HTML + tokens：视觉规则全部仍适用。

## 三个最容易翻车的点（细节见 readme）

1. **所有数值是渲染 px**。源码 SCSS 按 750 设计宽书写、构建折半；源码里的 `28px` 在这里写 `14px`。
2. **红涨绿跌**。中国市场惯例，勿反转；图表双系列金=本店、紫=同行，勿交换。
3. **两个背景世界**。紫洗色（聊天）与平灰（工具页）的卡片样式不可互换；AI 气泡永远白底，紫实底只属于商家。

## 使用姿势

用户只给一句话需求时（如"出一版问经营情况的聊天页"），按 `judgment.md` A2/B2 推演页面结构，用真实感的示例数据（门店访问量 1,284 这类具体数字），文案套 E 组句型，不要问一串澄清问题——先出一稿再迭代。

## Provenance

Formalized by OpenDesign from candidate 0a5fc118-0a70-4e21-bab2-e0ff4a58926f.
