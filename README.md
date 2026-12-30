# App UI 设计高密度提示词模板库（零玄学 · 去 AI 塑料味）

一套专为移动端 App 界面生成打造的高密度提示词（Prompt）工程模板库。

**核心设计哲学**：彻底摒弃“高端大气、现代极简、科技感”等无效形容词，全部改用**可量化的几何间距、色彩面积比例、圆角曲率算法与平台原生组件死规矩**，强制 AI 输出干净、可读、符合真实研发规范的专业界面。

---

## 目录与风格速查表

| 编号 | 风格模板 | 适用 App 场景 | 核心视觉特征 |
| :--- | :--- | :--- | :--- |
| **01** | [苹果原生风格（iOS HIG）](./templates/01-ios-hig-native.md) | 备忘录、日常工具、全品类 iOS 主力应用 | 连续平滑圆角、同心嵌套、黑白灰底 + `<10%` 强调色、仅导航栏毛玻璃 |
| **02** | [安卓现代原生风（Material Design 3）](./templates/02-android-material-3.md) | 安卓主力应用、跨平台现代工具 | 动态衍生色板、靠表面色深浅分层而非黑阴影、底部胶囊选中指示器、右下角 FAB |
| **03** | [数据看板与效率工具风（Bento Grid）](./templates/03-bento-grid-dashboard.md) | 记账理财、健康运动、智能家居、个人效率 | 双列等宽便当盒网格、等宽对齐数字、极简无网格线趋势图、一卡一核心指标 |
| **04** | [内容社区与品质电商风（媒体优先流）](./templates/04-media-feed-ecommerce.md) | 种草社区、买手电商、民宿旅游、摄影图文 | 锁定 `3:4` / `4:3` 大图、去卡片边框、文字不压主体与人脸、单卡信息不超过三行 |
| **05** | [金融政务与高频表单风（高可读防呆）](./templates/05-form-finance-enterprise.md) | 银行政务、医疗挂号、企业审批、信息录入 | 严格单列垂直流、输入框标题常驻顶部、`≥48pt` 防误触热区、底部主按钮避让键盘 |
| **06** | [极客暗黑与专业创作工具风（Linear 质感）](./templates/06-dark-pro-creative-tool.md) | 视频剪辑、修图相机、股票行情、AI 生产力 | 拒绝死黑配刺眼纯白、深炭黑逐级提亮灰阶、`1px` 顶光微描边、画布最大化 |
| **补丁** | [万能“去 AI 塑料味”急救包（6 句口诀）](./templates/99-anti-ai-slop-patch.md) | 自写简单业务提示词时的末尾增强补丁 | 点名封杀紫蓝霓虹渐变与发光球体、限制字号档位、双倍组间留白、预留系统安全区 |

---

## 快速上手：两类 AI 工具怎么选版本？

在使用本仓库模板时，请根据你手头的工具类型微调最后一句交付指令：

1. **可编辑 UI 设计稿工具**（如 Figma AI、MasterGo AI、Lovart、v0 / Claude 前端代码生成）：
   - 保留末尾的 **`文字、图片和控件分层可编辑，同类组件复用样式。`**，确保产出的图层独立、组件可批量改样式。
2. **纯图像生成预览工具**（如 Google Flow `Nano Banana 3`、Midjourney、即梦、Flux）：
   - 图像模型无法输出设计软件图层，建议采用**“生图预览终极版”**——删掉“分层可编辑”，改为 **`并排输出浅色、深色两版正面平铺高保真界面预览图`**，避免 AI 画成歪斜的 3D 手机壳透视样机。

---

## 实战出图效果对比（苹果原生风 · 极简便签 App）

详细的中英文生图 Prompt 与复盘说明见 👉 [examples/README.md](./examples/README.md)

### 1. Google Flow（`Nano Banana 3` · `2K` 原生画质 · `16:9`）
> 中文小字 100% 锐利零粘连，纯界面画板自动附带规范色板标注（`#F2F2F7` / `#FFFFFF` / `#121214` / `#1C1C1E` / `#FF9500`）。

![Google Flow 2K 苹果原生风便签 App 设计预览](./examples/assets/ios-notes-google-flow-2k.jpg)

### 2. 内置常规生图引擎（1K 预览对比）
> 整体色调比例、双倍组间留白与底部毛玻璃导航结构同样严格生效，适合快速验证版式草图。

![内置生图引擎苹果原生风便签 App 预览](./examples/assets/ios-notes-builtin-generator.jpg)

---

## 仓库结构

```text
app-ui-prompt-templates/
├── README.md                          # 总导航、选型速查表与使用指南
├── templates/                         # 6 大核心风格提示词模板 + 万能去 AI 味急救包
│   ├── 01-ios-hig-native.md
│   ├── 02-android-material-3.md
│   ├── 03-bento-grid-dashboard.md
│   ├── 04-media-feed-ecommerce.md
│   ├── 05-form-finance-enterprise.md
│   ├── 06-dark-pro-creative-tool.md
│   └── 99-anti-ai-slop-patch.md
└── examples/                          # 实战出图案例与多引擎效果对比
    ├── README.md
    └── assets/
        ├── ios-notes-google-flow-2k.jpg
        └── ios-notes-builtin-generator.jpg
```
