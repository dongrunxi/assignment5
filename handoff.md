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

**调联系板块的夜路背景**：`index.html` 里搜 `uShift`（路面向右偏移）、`uTilt`（移动端俯仰）、`uSpeed`（按压加速）、`uTime`（流速）；车道与车流颜色在 `pick3(...)` 里的三个 `vec3`，左侧是洋红系、右侧是青蓝系。整段是无依赖的全屏片元着色器（`hyperCanvas`），WebGL 不可用时自动移除画布、回落到纯色底。

**调能力板块的丝线背景**：`index.html` 里搜 `threadsCanvas`。`var lines = isSmall ? 24 : 42`（线条数）、`u_line_width`（线宽，默认 6）、`u_line_blur`（柔化，默认 12）、`uDistance`（0–1 控制铺开范围，1 = 铺满整段高度）、`.skills.is-live .threadsbg{ opacity }`（整体浓淡，桌面 .42 / 移动 .5）、`uColor` 在 `gl.uniform3f(U.color, …)` 里改。垂直分布由片元着色器里的 `float y = mix(0.5, perc, spread) …` 决定，`spread = distance`，把 `distance` 调小线条会收拢成窄带；底部实时淡化由 `mix(1.0, 1.0 - 0.55 * perc, spread)` 控制。

## 二·补 调「联系板块公路赛车」

- 车的一切视觉参数都在 `car_scene.js` 里（注入后的副本在 HTML 的 `<!-- CAR:BEGIN -->` 之间，改源文件后跑一次注入脚本即可覆盖）。
- 局部坐标：车长 `L=1000`、画布高 `H=300`、地面 `GROUND=266`、后轮心 `REAR_X=215 / R_REAR=68`、前轮心 `FRONT_X=795 / R_FRONT=64`。车顶在 y≈34，风挡下沿 100，车身下缘 246–248。
- 造型：`bodyPath()` 是唯一轮廓真源（尾部 → 车顶 → 车头 → 下巴 → 底板闭合）。轮拱用 `destination-out` 挖出 `半径+12` 的圆孔，再用暗色径向渐变填成"轮井"，轮胎就能嵌进去；改轮位必须同步改 `bodyPath` 的轮拱附近控制点，否则会露边。
- 明暗：车身材质是一条垂直渐变（`#3a3d43 → #08090a`），再叠顶部亮度、肩线柔光、路面洋红/青反光；轮廓光是 `bodyPath` 描边 + `shadowBlur` 发光，粗 2px。
- 交互：`pointermove` 只读 `clientX - rect.left`，夹在 `[minX, maxX]`；弹簧 `k=0.10 / damp=0.86`；`st.roll += dx / (R_REAR * scale)` 累积轮胎转角（前轮 ×1.25）。速度大时车身 ±0.05rad 倾斜 + `sin` 微幅浮动。
- 版面：桌面车长 `min(w*0.34, 520)`、地面 `0.845h`、`minX=0.47w`（让开左侧文案）、`maxX=min(0.95w, w-half-10)`；移动端车长 `min(w*0.60, 285)`、地面 `0.675h`。dpr 上限 2，sprite 按 `SS=3` 超采样烘焙。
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
