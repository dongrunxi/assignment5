# 董润曦 · 个人作品集（assignment5）

> 个人简历 + 作品集 —— 把数据新闻、3D 交互实验与插画课程作业，收进一个可以自己走进去的页面。

- 作者：董润曦 · 西北大学新闻传播学院 · 2025 级 网络与新媒体
- 站点：单页应用，`index.html` 为首页，`index01.html` – `index08.html` 为八组作品的详情页
- 部署：GitHub Pages（本项目根目录即站点根目录）

## 一、这个站是什么

一个「一个人能读完」的作品集：打开先是一层 **LetterGlitch 字阵开场幕布**（黑底红紫三色，计数 00 → 100 后上滑揭开首页）；首屏是一段自动驾驶视角的暮色公路（视频背景，人像立在右侧），往下依次是**关于我**、**八组精选项目**、**能力**与**联系方式**（背景是 10 秒红色实验动画《赤脉》的循环影像）。

项目板块没有用卡片网格，而是一片**会自转的银河**：八颗星对应八组作品，拖动可以旋转星图，点星星或项目名从右侧滑出详情抽屉。这是整站交互的重点，也是这次改版的主要工作。

## 二、目录结构

```
assignment5/
├── index.html            首页（含银河星图、插画球面、3D 头像）
├── index01.html          01 同饮一河水（数据新闻 H5）
├── index02.html          02 沉默的螺旋（Three.js 互动叙事）
├── index03.html          03 软体大头照实验室（WebGL 软体交互）
├── index04.html          04 《局外人》当法庭遇见报纸（视觉讲义）
├── index05.html          05 罪与罚 · 名著导读（出版物）
├── index06.html          06 个人博客双版本（Astro × Jekyll）
├── index07.html          07 霓虹雨夜 NEON RAIN（Three.js 城市，独立仓库 yuye）
├── index08.html          08 东坡行迹 · 苏轼的一生（交互长卷，独立仓库 sushi）
├── images/               插画九宫格素材与项目配图
├── other/                视频背景、头像贴图、抽帧参考图
├── readme.md             本文件 · 说明书
├── brief.md              任务书
├── prd.md                产品需求文档
├── plan.md               项目计划
├── design.md             设计规范
├── skills.md             技能说明
├── agent.md              Agent 行为准则
├── handoff.md            交接说明
└── info.md               简历信息（info.md + photo）
```

## 三、技术栈

- **HTML / CSS / 原生 JavaScript**，无框架、无构建依赖，双击 `index.html` 即可运行
- **手写 WebGL**：银河星图（对数螺旋 + 差速自转 + 加法混合辉光 + 手写矩阵运算），未引入 three.js
- **Canvas 2D 字阵**：开场 LetterGlitch 幕布（原生 JS 移植，10×20px 等宽字格、三色逐帧插值、退场即停）
- **视频背景**：静态站点内嵌 `other/video/` 循环视频，联系板块《赤脉》10s 循环（懒加载 + 进出视口自动播放/暂停 + poster 降级）
- **外部作品链接**：第 07 组《霓虹雨夜》与第 08 组《东坡行迹》本体在各自独立仓库（`yuye` / `sushi`），作品集只引用在线地址，不复制它们的代码与素材
- **Canvas 2D**：插画球面（Dome Gallery），按经纬切分贴图并做透视投影
- **WebGL 网格变形**：3D 头像（80×80 细分网格、纹理坐标抓取、弹簧回弹）
- **构建脚本**：把头像贴图压成无损 WebP 并以 data URI 内联，避免贴图请求失败

## 四、本地预览

```
cd assignment5
python -m http.server 8124
# 打开 http://127.0.0.1:8124/index.html
```

## 五、部署

推送到 GitHub 后，在仓库 Settings → Pages 里选择 `main` 分支、目录选 `/ (root)`，站点地址为：

```
https://dongrunxi.github.io/assignment5/
```

## 六、文档索引

| 文档 | 内容 |
| --- | --- |
| [brief.md](brief.md) | 任务书：题目、目标、交付物、验收标准 |
| [prd.md](prd.md) | 产品需求：用户、场景、页面模块、交互、验收 |
| [plan.md](plan.md) | 项目计划：阶段划分、产出、状态 |
| [design.md](design.md) | 设计规范：色板、字体、栅格、动效、组件 |
| [skills.md](skills.md) | 技能说明：用到的技术与能力边界 |
| [agent.md](agent.md) | Agent 行为准则：协作方式与红线 |
| [handoff.md](handoff.md) | 交接说明：文件职责、怎么改、怎么回滚 |
| [info.md](info.md) | 简历信息：基础资料、方向、作品链接 |
