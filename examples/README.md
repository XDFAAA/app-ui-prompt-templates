# 实战案例：苹果原生风格“极简便签 App”双引擎生图对比

本案例使用 [01-ios-hig-native.md](../templates/01-ios-hig-native.md) 中的**版本 B（生图预览终极合并版）**，测试同一套设计规范在不同生图通道下的真实还原度。

---

## 一、 中文业务与规范提示词（输入母本）

```text
请根据【极简便签 App 的首页便签列表页】需求，设计 iOS 原生风格移动端界面。
沿用 iOS 原生控件，保留原有文案和操作路径，预留顶部状态栏与底部手势横条安全区留白。
用底部标签栏切换主要分区（便签、清单、文件夹），图标与文字同步选中。
每屏突出用户最关心的一项内容（顶部“置顶”核心便签卡片），弱化次要信息。
用系统无衬线字体，标题加粗，正文常规，注释小一档，正文左对齐。
左右边缘对齐，组内紧凑，组间留白约为组内的两倍。
背景用黑白灰中性色，强调色（琥珀橙 #FF9500）控制在全屏 10% 以内，只留给“+”新建主操作和选中状态。
去掉多余的描边、厚阴影和装饰色块，严禁使用紫蓝霓虹渐变与发光效果，保留内容原色。
卡片用连续平滑圆角，嵌套圆角保持同心，内半径按外半径减去内缩量设置。
只给导航栏加半透明毛玻璃与背景模糊，正文用实色底；开启减少透明度后用实色背景承托。
并排输出浅色、深色两版正面平铺高保真界面预览图，检查按钮和选中态的对比度。
```

---

## 二、 Google Flow（`Nano Banana 3` · `2K` · `16:9`）正向英文 Prompt

> 针对 Google Flow 生图模型的特性，将全部否定句转化为精确的正向几何与色值指令，并锁定具体中文 UI 文案：

```text
Flat 2D front-facing orthographic UI design specification board on a clean light cool-gray studio canvas (#E5E5EA), displaying two side-by-side iOS mobile app screens (Left screen: Light Mode, Right screen: Dark Mode) for a minimalist native iOS Chinese Notes app ("便签"). Strictly follows Apple Human Interface Guidelines. Both screens feature native iOS status bar at the top ("9:41", Dynamic Island, cellular and battery icons) and generous bottom Home Indicator safe-area padding. Left Light Mode screen uses #F2F2F7 neutral system grouped background with pure white #FFFFFF continuous-curvature squircle cards; Right Dark Mode screen uses #121214 deep charcoal background with elevated #1C1C1E dark gray squircle cards. Strict neutral grayscale surfaces with warm amber-orange (#FF9500) accent color covering less than 8% of the screen, used exclusively for the top-right circular "+" compose button and the active bottom tab item. Clean PingFang SC system sans-serif Chinese typography, strictly left-aligned with three clear hierarchy levels: bold titles, regular body text, and smaller muted gray captions. Top header displays bold large title "便签" on the left and the amber-orange "+" circle button on the right, followed by a native rounded search bar reading "搜索便签". First section labeled "置顶" highlights one prominent primary pinned note card with a subtle pin icon: bold title "产品改版核心待办", regular body "确认首页层级与深浅色对比度验收标准", and small gray caption "今天 09:20 · 工作". Below a double-height inter-group whitespace gap (2x the compact intra-group spacing), the second section labeled "最近便签" shows a clean grouped card stack of three notes aligned strictly to the left and right margins: 1) bold "周末露营装备清单", regular "天幕、折叠椅、手冲咖啡壶与保暖睡袋", small gray "昨天 · 生活"; 2) bold "设计规范读书摘录", regular "组内紧凑，组间留白约为组内的两倍", small gray "周一 · 灵感"; 3) bold "家庭宽带续费提醒", regular "月底前联系运营商办理套餐升级", small gray "12月20日 · 琐事". Concentric nested corner radii where inner radius equals outer radius minus padding, clean flat elevation without drop shadows or borders. Only the bottom navigation tab bar uses subtle translucent frosted-glass background blur, displaying three tabs: active "便签" (amber-orange icon and label synchronized), inactive gray "清单", and inactive gray "文件夹", with crisp high-contrast legibility across both Light and Dark themes.
```

---

## 三、 出图结果与提示词生效细节复盘

### 1. Google Flow 版（`Nano Banana 3` · `2K`）

![Google Flow 2K 苹果原生风便签 App 设计预览](./assets/ios-notes-google-flow-2k.jpg)

* **中文字体锐度**：在 `2K` 分辨率与 High Thinking 模式下，所有小号中文摘要（如“天幕、折叠椅、手冲咖啡壶与保暖睡袋”）及灰阶时间注释均 100% 清晰无粘连。
* **纯画板规范感**：去掉了厚重的金属手机外壳，直接以 Figma Design Board 形式展示无框纯界面，并在底部自动对齐标注了 `#F2F2F7`、`#FFFFFF`、`#121214`、`#1C1C1E`、`#FF9500` 五枚主题色卡。
* **卡片独立平滑圆角**：每张便签卡片独立采用平滑连续圆角，浅色模式无阴影靠灰白底色微差区分，深色模式靠深炭底与提亮灰卡片分层。

### 2. 内置常规生图版（`1K` 快速草图对比）

![内置生图引擎苹果原生风便签 App 预览](./assets/ios-notes-builtin-generator.jpg)

* **版式与色彩约束一致性**：同样精准执行了 `<10%` 琥珀橙强调色、置顶组与最近便签组之间的双倍留白、三档左对齐字阶以及底部半透明毛玻璃标签栏与安全区留白。
