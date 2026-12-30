# App UI 设计高密度提示词模板库（零玄学 · 去 AI 塑料味）

一套专为移动端 App 界面生成打造的高密度提示词（Prompt）工程模板库。全套 **6 大主流设计规范模板 + 1 套去 AI 塑料味急救包**均已完成**“模板 + 补丁去重合并终极版”**及 **Google Flow（`Nano Banana 3` · `2K`）高保真 Demo 验证**。

**核心设计哲学**：彻底摒弃“高端大气、现代极简、科技感”等无效形容词，全部改用**可量化的几何间距、色彩面积比例、圆角曲率算法与平台原生组件死规矩**，强制 AI 输出干净、可读、符合真实研发规范的专业界面。

---

## 目录与风格速查表

| 编号 | 风格模板（含合并补丁终极版） | 实战 Demo 案例 | 适用 App 场景 | 核心视觉特征 |
| :--- | :--- | :--- | :--- | :--- |
| **01** | [苹果原生风格（iOS HIG）](./templates/01-ios-hig-native.md) | 极简便签 App（浅/深双版） | 备忘录、日常工具、iOS 主力应用 | 连续平滑圆角、同心嵌套、黑白灰底 + `<10%` 强调色、仅导航栏毛玻璃 |
| **02** | [安卓现代原生风（Material Design 3）](./templates/02-android-material-3.md) | 今日日程与习惯打卡（浅/深双版） | 安卓主力应用、跨平台现代工具 | 品牌衍生柔和色板、靠表面色深浅分层无黑影、底部胶囊选中指示器、右下角单一 FAB |
| **03** | [数据看板与效率工具风（Bento Grid）](./templates/03-bento-grid-dashboard.md) | 个人记账财务总览（浅/深双版） | 记账理财、健康运动、智能家居 | 双列等宽便当盒网格、`12pt` 间距 / `16pt` 内边距、等宽数字、极简无网格线趋势图 |
| **04** | [内容社区与品质电商风（媒体优先流）](./templates/04-media-feed-ecommerce.md) | 器物生活买手电商（列表+详情） | 种草社区、买手电商、民宿摄影 | 锁定 `3:4` / `4:3` 摄影大图、去卡片外框落白底、不压主体文字、单卡不超过三行 |
| **05** | [金融政务与高频表单风（高可读防呆）](./templates/05-form-finance-enterprise.md) | 手机银行安心转账（校验+核对） | 银行政务、医疗挂号、企业录入 | 严格单列垂直流、标题常驻框顶、`≥48pt` 热区、卡号四位分段留空、就近直白报错 |
| **06** | [极客暗黑与专业创作工具风（Linear 质感）](./templates/06-dark-pro-creative-tool.md) | 光影暗房 RAW 修图（画布+曲线） | 视频剪辑、修图相机、股票行情 | 拒绝死黑配刺眼纯白、深炭黑逐级提亮灰阶、`1px` 顶光微描边、滑块数值固定右侧 |
| **补丁** | [万能“去 AI 塑料味”急救包（6 句口诀）](./templates/99-anti-ai-slop-patch.md) | 《毛孩子管家》Before vs After | 自写简单业务提示词时的末尾补丁 | 点名封杀紫蓝霓虹渐变与发光球、限制字号档位、双倍组间留白、预留顶底系统安全区 |

---

## 快速上手：版本 A 与版本 B 怎么选？

本仓库 `01` ~ `06` 每份模板文档内均提供两个即插即用版本：

1. **版本 A（UI 设计稿标准版 — 适合 Figma AI / MasterGo AI / Lovart / 前端代码生成）**：
   - 保留末尾的 **`文字、图片和控件分层可编辑，同类组件复用样式。`**，确保产出的图层独立、组件可批量改样式。
2. **版本 B（合并“去 AI 味补丁”生图终极版 — 适合 Google Flow `Nano Banana 3` / Midjourney / 即梦）**：
   - 已将各模板与 [99-anti-ai-slop-patch.md](./templates/99-anti-ai-slop-patch.md) 去重融合，删掉生图模型不支持的图层指令，统一输出 **`正面平铺高保真 2D 界面设计看板图`**，彻底告别歪斜 3D 手机壳样机与霓虹光污染。

---

## 全套实战 Demo 画廊（Google Flow · `Nano Banana 3` · `2K`）

完整的中英文对照生图 Prompt 与设计细节复盘见 👉 [examples/README.md](./examples/README.md)

### 01. 苹果原生风格（iOS HIG + 补丁终极版）—《便签》
![01 苹果原生风便签 App](./examples/assets/ios-notes-google-flow-2k.jpg)

### 02. 安卓现代原生风（Material Design 3 + 补丁终极版）—《今日日程》
![02 安卓 Material Design 3 今日日程](./examples/assets/02-android-material3-schedule-2k.jpg)

### 03. 数据看板与效率工具风（Bento Grid + 补丁终极版）—《财务总览》
![03 数据看板 Bento Grid 财务总览](./examples/assets/03-bento-grid-finance-2k.jpg)

### 04. 内容社区与品质电商风（媒体优先流 + 补丁终极版）—《器物生活》
![04 内容社区与品质电商 器物生活](./examples/assets/04-media-feed-ecommerce-2k.jpg)

### 05. 金融政务与高频表单风（高可读防呆 + 补丁终极版）—《安心转账》
![05 金融政务高可读防呆表单 安心转账](./examples/assets/05-form-banking-transfer-2k.jpg)

### 06. 极客暗黑与专业创作工具风（Linear 暗房质感 + 补丁终极版）—《光影暗房》
![06 极客暗黑专业创作工具 光影暗房](./examples/assets/06-dark-pro-photo-editor-2k.jpg)

### 补丁实验：普通简单提示词 vs 加上 6 句“去 AI 塑料味急救包”—《毛孩子管家》
![99 去 AI 塑料味急救包 Before vs After](./examples/assets/99-anti-ai-slop-before-after-2k.jpg)

---

## 仓库结构

```text
app-ui-prompt-templates/
├── README.md                          # 总导航、选型速查表与全套 2K Demo 画廊
├── templates/                         # 6 大核心风格模板（均含版本 A 标准版 + 版本 B 合并补丁终极版）+ 急救包
│   ├── 01-ios-hig-native.md
│   ├── 02-android-material-3.md
│   ├── 03-bento-grid-dashboard.md
│   ├── 04-media-feed-ecommerce.md
│   ├── 05-form-finance-enterprise.md
│   ├── 06-dark-pro-creative-tool.md
│   └── 99-anti-ai-slop-patch.md
└── examples/                          # 7 套实战案例中英文 Prompt 与多引擎出图资产
    ├── README.md
    └── assets/
        ├── ios-notes-google-flow-2k.jpg
        ├── ios-notes-builtin-generator.jpg
        ├── 02-android-material3-schedule-2k.jpg
        ├── 03-bento-grid-finance-2k.jpg
        ├── 04-media-feed-ecommerce-2k.jpg
        ├── 05-form-banking-transfer-2k.jpg
        ├── 06-dark-pro-photo-editor-2k.jpg
        └── 99-anti-ai-slop-before-after-2k.jpg
```
