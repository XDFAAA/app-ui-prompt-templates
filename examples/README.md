# 全套实战 Demo 案例集（中文终极版提示词 + Google Flow 2K 英文 Prompt 复盘）

本目录完整收录了 `01` ~ `06` 六大风格**合并“去 AI 塑料味急救包”后的实战 Demo**，以及 `99` 急救包补丁的 **Before vs After 同题对照实验**。所有 2K 高清看板图均由 **Google Flow（`Nano Banana 3` · `2K` · `16:9` · High Thinking）** 生成。

---

## 01. 苹果原生风格（iOS HIG + 补丁终极版）—《便签》

* **对应模板**：[01-ios-hig-native.md](../templates/01-ios-hig-native.md)

![01 苹果原生风 Google Flow 2K](./assets/ios-notes-google-flow-2k.jpg)

<details>
<summary>点击查看本图 Google Flow 正向英文 Prompt 与内置生图对比图</summary>

```text
Flat 2D front-facing orthographic UI design specification board on a clean light cool-gray studio canvas (#E5E5EA), displaying two side-by-side iOS mobile app screens (Left screen: Light Mode, Right screen: Dark Mode) for a minimalist native iOS Chinese Notes app ("便签"). Strictly follows Apple Human Interface Guidelines. Both screens feature native iOS status bar at the top ("9:41", Dynamic Island, cellular and battery icons) and generous bottom Home Indicator safe-area padding. Left Light Mode screen uses #F2F2F7 neutral system grouped background with pure white #FFFFFF continuous-curvature squircle cards; Right Dark Mode screen uses #121214 deep charcoal background with elevated #1C1C1E dark gray squircle cards. Strict neutral grayscale surfaces with warm amber-orange (#FF9500) accent color covering less than 8% of the screen, used exclusively for the top-right circular "+" compose button and the active bottom tab item. Clean PingFang SC system sans-serif Chinese typography, strictly left-aligned with three clear hierarchy levels: bold titles, regular body text, and smaller muted gray captions. Top header displays bold large title "便签" on the left and the amber-orange "+" circle button on the right, followed by a native rounded search bar reading "搜索便签". First section labeled "置顶" highlights one prominent primary pinned note card with a subtle pin icon: bold title "产品改版核心待办", regular body "确认首页层级与深浅色对比度验收标准", and small gray caption "今天 09:20 · 工作". Below a double-height inter-group whitespace gap (2x the compact intra-group spacing), the second section labeled "最近便签" shows a clean grouped card stack of three notes aligned strictly to the left and right margins: 1) bold "周末露营装备清单", regular "天幕、折叠椅、手冲咖啡壶与保暖睡袋", small gray "昨天 · 生活"; 2) bold "设计规范读书摘录", regular "组内紧凑，组间留白约为组内的两倍", small gray "周一 · 灵感"; 3) bold "家庭宽带续费提醒", regular "月底前联系运营商办理套餐升级", small gray "12月20日 · 琐事". Concentric nested corner radii where inner radius equals outer radius minus padding, clean flat elevation without drop shadows or borders. Only the bottom navigation tab bar uses subtle translucent frosted-glass background blur, displaying three tabs: active "便签" (amber-orange icon and label synchronized), inactive gray "清单", and inactive gray "文件夹", with crisp high-contrast legibility across both Light and Dark themes.
```

**附：内置常规 1K 生图引擎对比图**
![内置生图对比](./assets/ios-notes-builtin-generator.jpg)

</details>

---

## 02. 安卓现代原生风（Material Design 3 + 补丁终极版）—《今日日程》

* **对应模板**：[02-android-material-3.md](../templates/02-android-material-3.md)
* **生效亮点**：鼠尾草绿衍生色板完全依靠表面容器色阶（`#F7FAF2` → `#EBF1E4` → `#DFE8D6`）区分层级，零黑色投影；`24dp` 圆角焦点卡、无分割线打卡列表、右下角单一圆角方形 FAB `+` 与底部胶囊形选中指示器悉数精准落地。

![02 安卓现代原生风 Material Design 3](./assets/02-android-material3-schedule-2k.jpg)

<details>
<summary>点击查看本图 Google Flow 正向英文 Prompt</summary>

```text
Flat 2D front-facing orthographic UI design specification board on a clean light neutral studio canvas (#E7E9E4), displaying two side-by-side Android mobile app screens (Left: Light Mode, Right: Dark Mode) for a native Material Design 3 daily schedule and habit tracker app ("今日日程 — Material Design 3"). Derived soft sage-green tonal palette where hierarchy is separated strictly by surface container color depth rather than drop shadows (Light screen: #F7FAF2 background with #EBF1E4 and #DFE8D6 tonal cards; Dark screen: #11140F background with #1B2018 and #252B21 tonal cards). Generous top Android status bar ("09:30", centered punch-hole camera, wifi, battery) and bottom gesture bar safe-area padding. Strictly left-aligned sans-serif Chinese typography within 4 font sizes and 2 weights (bold and regular) at 1.45x line height: large header "今日日程", prominent 24dp rounded focus card "09:30 产品设计评审" with subtitle "A3 会议室 · 提前 10 分钟提醒" and a full-pill tonal tag "进行中". Below a 2x inter-group whitespace gap, a borderless list section "习惯打卡" separated purely by clean vertical spacing: 1) "晨间阅读 30 分钟" / "已完成 · 连续 12 天", 2) "每日饮水 2000ml" / "当前进度 1500ml", 3) "晚间复盘记录" / "21:30 提醒". Single rounded-square Floating Action Button (FAB "+") at bottom-right in high-contrast primary sage green (#386A20 in Light, #9FD67D in Dark), keeping accent color under 10% of screen area. Bottom navigation bar features Material 3 pill-shaped active indicator wrapping the solid "日程" icon, while inactive "统计" and "设置" show clean outline icons.
```

</details>

---

## 03. 数据看板与效率工具风（Bento Grid + 补丁终极版）—《财务总览》

* **对应模板**：[03-bento-grid-dashboard.md](../templates/03-bento-grid-dashboard.md)
* **生效亮点**：严格双列等宽便当盒网格（整行结余主卡 + 两行半宽小卡并排），固定 `12pt` 间距与 `16pt` 内边距；全部金额采用等宽对齐数字（`¥ 18,420.00`），趋势曲线砍掉了所有杂乱背景网格线与坐标轴框，仅保留单一柔和绿作为涨跌与进度点缀。

![03 数据看板 Bento Grid](./assets/03-bento-grid-finance-2k.jpg)

<details>
<summary>点击查看本图 Google Flow 正向英文 Prompt</summary>

```text
Flat 2D front-facing orthographic UI design specification board on a clean cool-gray studio canvas (#E5E7EB), displaying two side-by-side mobile app screens (Left: Light Mode, Right: Dark Mode) for a personal finance dashboard app using a modular Bento Grid layout ("财务总览 — Bento Grid 看板"). Strict 2-column equal-width modular grid with uniform 12pt card gaps and 16pt inner padding, aligned to left and right margins with proper top status bar ("9:41") and bottom gesture bar safe-area margins. Neutral monochrome surfaces only (Light: #F3F4F6 background with crisp #FFFFFF flat cards; Dark: #111317 background with #1B1E24 flat cards), zero drop shadows, zero decorative gradients. Every financial number uses strict tabular numerals alignment. Row 1 full-width hero Bento card focuses on one metric: muted label "本月结余", oversized bold tabular figure "¥ 18,420.00", subtle soft-green pill "+12.4% 较上月", and a minimalist smooth trend line chart stripped of all gridlines, axis boxes, and legends, showing only the smooth curve and peak dot "¥21.5k". Row 2 two half-width Bento cards side-by-side: left card "本月支出" with bold "¥ 6,150" and muted "餐饮与通勤占 62%"; right card "预算剩余" with bold "68%" and a clean single-ring progress indicator. Row 3 two half-width Bento cards side-by-side: left card "固定订阅" with bold "¥ 198/月" and muted "3 项生效中"; right card "储蓄目标" with bold "¥ 85,000" and muted "已达成 85%". High-saturation colors restricted under 8% total area. Clean bottom tab bar with "总览" active, "明细" and "资产" inactive.
```

</details>

---

## 04. 内容社区与品质电商风（媒体优先流 + 补丁终极版）—《器物生活》

* **对应模板**：[04-media-feed-ecommerce.md](../templates/04-media-feed-ecommerce.md)
* **生效亮点**：压缩顶部搜索与分类导航，80% 以上面积交给 `3:4` / `4:3` 自然光器物摄影；彻底去掉卡片边框与底色，单卡文字严格控制在左对齐三行以内，价格 `¥` 缩小一档配单一细框 `包邮` 小标，详情页底部购买栏稳固避开手势安全区。

![04 内容社区与品质电商](./assets/04-media-feed-ecommerce-2k.jpg)

<details>
<summary>点击查看本图 Google Flow 正向英文 Prompt</summary>

```text
Flat 2D front-facing orthographic UI design specification board on a warm neutral studio canvas (#EAE8E4), displaying two side-by-side light-mode mobile app screens (Left: Home 2-Column Discovery Feed, Right: Product Detail Screen) for a curated lifestyle and ceramics e-commerce app ("器物生活 — 媒体优先界面"). Top status bar ("9:41") and bottom gesture bar safe-area padding respected. Left screen compresses top search bar "搜索器物与灵感" and minimal text tabs (bold active "精选", muted "茶器", "灯具", "织物") so over 82% of the viewport showcases photography. Frameless 2-column feed on pure #FFFFFF white background without card borders or shadows: crisp 3:4 natural-light product photos (ceramic pour-over coffee dripper, pleated linen table lamp, walnut wood tray, handblown glass pitcher) with smooth rounded corners, clean unobscured subjects, and only one tiny top-left badge "手工制作" on the first photo. Below each photo, strictly left-aligned text within 3 compact lines: regular title ("粗陶手冲咖啡滤杯", "北欧亚麻褶皱桌灯"), bold price with smaller currency symbol ("¥ 268" plus one thin outline tag "包邮", "¥ 420"), and tiny muted gray caption ("1,240 人收藏") paired with an ultra-thin monochrome outline heart icon. Right screen shows a 4:3 hero photo of a stoneware tea pitcher, followed by clean left-aligned bold title "草木灰釉手捏公道杯", bold price "¥ 320", double-spaced concise material note "景德镇原矿陶土 · 容量 280ml · 高温柴烧", and a fixed bottom action bar above the safe area featuring thin outline icons "客服" and "收藏" on the left and one solid deep-charcoal primary button "立即购买" on the right (accent area under 10%).
```

</details>

---

## 05. 金融政务与高频表单风（高可读防呆 + 补丁终极版）—《安心转账》

* **对应模板**：[05-form-finance-enterprise.md](../templates/05-form-finance-enterprise.md)
* **生效亮点**：全程单列大触控高度（`≥48pt`），输入框标题常驻框体正上方不消失；银行卡号 `6222 0210 0100 8888` 四位分段留空防看串行；超限金额框正下方紧贴红标直白说明原因且底部主按钮置灰防误提，右屏二次核对大字号一目了然。

![05 金融政务高可读防呆表单](./assets/05-form-banking-transfer-2k.jpg)

<details>
<summary>点击查看本图 Google Flow 正向英文 Prompt</summary>

```text
Flat 2D front-facing orthographic UI design specification board on a clean studio canvas (#E5E7EB), displaying two side-by-side high-contrast light-mode mobile app screens (Left: Step 1 Form Input & Inline Validation State, Right: Step 2 Large-Type Verification & Ready State) for a mobile banking transfer workflow ("安心转账 — 高可读防呆表单"). Strict single-column top-to-bottom vertical layout on #F5F6F8 neutral background with #FFFFFF grouped cards, top status bar ("9:41") and bottom safe-area padding, and single trustworthy navy-blue accent (#1D4ED8, under 10% screen area). Top header "跨行转账" with a clear 3-step progress bar ("1. 收款信息" -> "2. 核对确认" -> "3. 完成"). Left screen shows at most 4 generous touch-friendly input rows (>=48pt height, >=8pt gap) where bold labels remain permanently fixed above each input box: 1) label "收款人姓名" above input showing "陈明远"; 2) label "收款银行卡号" above input displaying 4-digit grouped tabular numbers "6222  0210  0100  8888" for effortless reading; 3) label "开户银行" above selector "中国工商银行 · 深圳分行"; 4) label "转账金额 (元)" above input "55,000.00" demonstrating accessible inline error prevention: a crisp red exclamation icon and plain Chinese text right below the box reading "超出单笔快捷限额 50,000 元，请调整金额". Secondary destructive action "清空重填" is isolated away as muted small text, while the bottom fixed button "下一步" appears in soft disabled gray until valid. Right screen shows Step 2 clean verification card with grouped card number "6222  0210  0100  8888", adjusted valid amount "¥ 12,000.00", fee note "免手续费 · 预计实时到账", and a high-contrast solid navy-blue bottom primary button "确认转账 ¥ 12,000.00" with keyboard-safe bottom clearance.
```

</details>

---

## 06. 极客暗黑与专业创作工具风（Linear 质感 + 补丁终极版）—《光影暗房》

* **对应模板**：[06-dark-pro-creative-tool.md](../templates/06-dark-pro-creative-tool.md)
* **生效亮点**：避开 `#000000` 死黑配刺眼白字，采用 `#121316` → `#1A1C20` → `#23262C` 三级深炭灰阶配 `1px` 顶光微描边；摄影画布最大化无遮挡，琥珀黄点缀 `<6%`，滑块实时数值（`+0.45`、`-12`、`5400K`）固定最右侧不挡手指。

![06 极客暗黑专业创作工具](./assets/06-dark-pro-photo-editor-2k.jpg)

<details>
<summary>点击查看本图 Google Flow 正向英文 Prompt</summary>

```text
Flat 2D front-facing orthographic UI design specification board on a dark charcoal studio backdrop (#1E2024), displaying two side-by-side native Dark Mode mobile app screens (Left: Maximized Photo Canvas + Half-Sheet Sliders, Right: Histogram & Precision Color Grading Panel) for a professional RAW photo editor app ("光影暗房 — 专业创作深色模式"). Strictly avoids pure #000000 black with harsh #FFFFFF white; uses stepped charcoal elevation (#121316 base canvas, #1A1C20 bottom tool drawer, #23262C active control groups) delineated by crisp 1px semi-transparent inner top highlight borders instead of black drop shadows. Text uses 85% soft off-white titles, 55% mid-gray parameter labels, and 30% dim-gray scale ticks, strictly left-aligned. Top status bar ("9:41") and bottom gesture bar safe-area margins preserved. Left screen centers a clean, unobstructed natural mountain mist photograph across the upper canvas, while a compact bottom half-sheet holds equal-stroke geometric tool icons (active solid warm-amber #F59E0B "光效" icon+label, inactive outline gray "色彩", "曲线", "细节" — total accent color under 6%) and three precision sliders where live tabular values sit fixed on the far right clear of thumb touch zones: "曝光" with "+0.45", "对比度" with "-12", and "色温" with "5400K". Right screen displays a clean monochrome luminance curve and compact segmented presets ("原片", "胶片柔调" selected with 1px amber border, "冷调山野") plus export button "导出无损 RAW" at top right.
```

</details>

---

## 99. 补丁对照实验：普通简单提示词 vs +6 句“去 AI 塑料味急救包”—《毛孩子管家》

* **对应补丁**：[99-anti-ai-slop-patch.md](../templates/99-anti-ai-slop-patch.md)
* **生效亮点**：同一份宠物喂养数据，左屏展示了不加约束时的典型 AI 塑料味（紫粉蓝霓虹渐变、漂浮装饰光球、描边花字、底部导航贴死无安全区）；右屏加上 6 句急救口诀后，立刻收敛为干净的暖灰白底、`<8%` 单一暖橘主按钮、左对齐双字重、双倍组间留白与标准顶底安全区。

![99 去 AI 塑料味急救包 Before vs After](./assets/99-anti-ai-slop-before-after-2k.jpg)

<details>
<summary>点击查看本图 Google Flow 正向英文 Prompt</summary>

```text
Flat 2D front-facing orthographic UI redesign comparison board on a clean light-gray canvas (#E5E5EA), showing two side-by-side mobile app screens for the exact same pet feeding tracker app ("毛孩子管家") to demonstrate a Before vs After prompt engineering transformation. Left screen labeled above as "BEFORE · 普通简单提示词（典型 AI 塑料味）" depicts a cluttered amateur AI-generated look: loud purple-blue-pink neon gradient background, glowing buttons, floating decorative 3D spheres, heavy dark drop shadows, centered mismatched font sizes, and bottom tabs pressed flush against the bottom edge. Right screen labeled above as "AFTER · 加上 6 句去 AI 塑料味急救包" depicts the disciplined redesigned interface: 92% calm warm-neutral grayscale palette (#F5F5F3 background with clean #FFFFFF flat squircle cards separated by subtle tonal contrast), a single warm terracotta-orange accent (#EA580C, under 8% total area) used solely on the "+ 记录投喂" primary action and active "喂养" tab, proper top status bar ("9:41") and bottom Home Indicator safe-area padding, and strictly left-aligned Chinese typography limited to 2 weights (bold and regular): bold header "今日喂养", hero summary card "橘座 · 今日已吃 135g" with regular subtitle "饮水 240ml · 状态达标", followed after a 2x inter-group whitespace gap by a compact grouped list "今日记录": 1) "08:00 冻干鸡肉粮 45g", 2) "12:30 自动饮水机换水", 3) "18:30 主食罐头 90g", and a clean neutral bottom tab bar ("喂养", "健康", "档案").
```

</details>
