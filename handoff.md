# 交接说明（Handoff）

## 一、文件职责

| 文件 | 作用 | 能不能改 |
| --- | --- | --- |
| `index.html` | 首页全部内容与样式、脚本 | 可以，但注意内联贴图很长，别整段覆盖 |
| `index01–06.html` | 六组作品详情页 | 可以，纯静态 |
| `images/` | 插画与项目配图 | 换图保持同名即可 |
| `other/video/` | 首屏与关于区的背景视频、poster | 换视频注意保留 `poster.jpg` |
| `other/avatar/` | 3D 头像四套表情贴图 | 尺寸需保持 2048×2048 |

## 二、常见改动

**改项目文案**：`index.html` 里搜索 `var PROJECTS`，每条包含 `title / sub / desc / points / stats / tags / links`，改完保存即可；`index0X.html` 是独立页面，需要同步改一份。

**调星图观感**：搜索 `uSize`（星点大小）、`cam.dist`（远近，默认 16.3）、`wg-core`（中心光晕强度）、`SPIN`（自转速度）。

**加一组作品**：在 `PROJECTS` 里追加一条，`star` 给一个 `{arm, r, off}`（旋臂 0–3、半径 2.2–7.2），再补一个 `index0X.html`。

**换首屏视频**：替换 `other/video/bg-desktop.mp4` 与 `bg-mobile.mp4`，poster 图同步换。

**调联系板块的夜路背景**：`index.html` 里搜 `uShift`（路面向右偏移，桌面 `-2.90`、移动端 `0.35`）、`uTilt`（移动端俯仰）、`uSpeed`（按压加速）、`uTime`（流速）。路面是双车道双向路：`ISL`（中央隔离带半宽，0.35）、`RW`（路面宽 3.45）、`H`（机位高 1.20）；`u=0.5` 处是双黄线，`u>0.5` 半幅为对向车头灯（`bool cool` 里的青白系），`u<0.5` 半幅为同向尾灯（洋红/红系，和车的尾灯同色）。标线/猫眼道钉/护栏反光钉在同一个片元里程序化绘制，抗锯齿宽度用 `mx / mz`（每像素世界米数）。整段是无依赖的全屏片元着色器（`hyperCanvas`），WebGL 不可用时自动移除画布、回落到纯色底。

**调能力板块的丝线背景**：`index.html` 里搜 `threadsCanvas`。`var lines = isSmall ? 24 : 42`（线条数）、`u_line_width`（线宽，默认 6）、`u_line_blur`（柔化，默认 12）、`uDistance`（0–1 控制铺开范围，1 = 铺满整段高度）、`.skills.is-live .threadsbg{ opacity }`（整体浓淡，桌面 .42 / 移动 .5）、`uColor` 在 `gl.uniform3f(U.color, …)` 里改。垂直分布由片元着色器里的 `float y = mix(0.5, perc, spread) …` 决定，`spread = distance`，把 `distance` 调小线条会收拢成窄带；底部实时淡化由 `mix(1.0, 1.0 - 0.55 * perc, spread)` 控制。

## 二·补 调「联系板块公路赛车」

- 车的一切视觉参数都在 `car_scene.js` 里（注入后的副本在 HTML 的 `<!-- CAR:BEGIN -->` 之间，改源文件后跑一次注入脚本即可覆盖）。视角是**正后方追车视角**（画车尾，不再画侧视车身）。
- 局部坐标：宽 `W=1000`、高 `H=640`、地面线 `GY=560`。车身宽 732（x 134–866）、高 406（y 118–524），车顶正中 y=118。
- 造型：`bodyPath()` 是车尾轮廓真源（车顶 → C 柱 → 后翼子板肩角 → 直腰 → 车底）；`glassPath()` 是梯形后窗；`taillightPath()` 是贯穿式尾灯条（y≈335–383）。自上而下叠的层次：轮胎（`[[150,502],[850,502]]`，只在车身两侧露一点）→ 车身渐变 → 顶部高光带 → 肩部柔光 → 翼子板棱线 → 尾箱折面 → 后窗（渐变 + 斜向天光 + 车内头枕剪影）→ 保险杠面板 + 车牌 → 扩散器 7 片竖鳍 + 双排气 → 鲨鱼鳍天线（`drawBody` 最开头）→ 鸭尾扰流板（尾灯之前）→ 尾灯凹槽 + 光条 + 两端灯组 → 顶部轮廓光。
- 明暗：车身是垂直渐变（`#4a525c → #0a0b0d`），尾灯自带 `shadowBlur` 红色辉光；轮廓光只沿车顶与上侧边走、向下渐隐。
- 交互：`pointermove` 只读 `clientX - rect.left`，夹在 `[minX, maxX]`；弹簧 `k=0.09 / damp=0.87`；横向速度映射成车身倾角 `tilt ±0.055rad` + `sin` 微幅浮动。`drawScene()` 里另有接地阴影、尾灯在路面的红光、半透明倒影（`lighter`，`scale(1,-0.24)`）。
- 版面：桌面车宽 `min(w*0.19, 310)`、地面 `0.815h`、`minX=0.64w`（让开车道中央双黄线，把车停在粉色的同向车道上）、`maxX=0.82w`；移动端车宽 `min(w*0.44, 225)`、地面 `0.705h`、`[0.42w, 0.84w]`。dpr 上限 2，sprite 按 `SS=3` 超采样烘焙。
- 想调浓淡/大小：改 `measure()` 里的尺寸与地面比例；想换车身颜色：改 `drawBody()` 顶部那条 `createLinearGradient` 的色标。

## 三、回滚

原始工程目录保留备份：`_backup/index.src.html.<时间戳>.bak`、`_backup/index.html.<时间戳>.bak`。
需要回到改版前，把 `.bak` 改回原名即可。

## 四、当前已知待办

- [x] 抽屉里的在线作品 / GitHub 外链已接真实地址（详见表下「外链映射」）
- [ ] 详情页 `index04`、`index05` 的配图可选补图
- [ ] 首屏视频建议再压一次码率（当前桌面版 6.9MB）

## 五、环境

- 静态站点，无需 Node 环境
- 本地预览：`python -m http.server 8124`
- 部署：GitHub Pages，`main` 分支根目录

## 六、外链映射

| 项目 | 在线作品 | 代码 |
| --- | --- | --- |
| 01 同饮一河水 | `https://dongrunxi.github.io/hunghe/` | `github.com/dongrunxi/hunghe` |
| 02 沉默的螺旋 | `https://dongrunxi.github.io/assignment3/` | `github.com/dongrunxi/assignment3` |
| 03 软体大头照 | 站内 `#about`（首屏内体验） | 本站仓库 |
| 04 《局外人》案卷 | `https://dongrunxi.github.io/assignment4/` | `github.com/dongrunxi/assignment4` |
| 05 罪与罚 | `https://dongrunxi.github.io/assignment1/` | `github.com/dongrunxi/assignment1` |
| 06 博客双版本 | `https://dongrunxi.github.io/` / `/assignment2/` | `github.com/dongrunxi` |
