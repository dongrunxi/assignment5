# 交接说明（Handoff）

## 一、文件职责

| 文件 | 作用 | 能不能改 |
| --- | --- | --- |
| `index.html` | 首页全部内容与样式、脚本 | 可以，但注意内联贴图很长，别整段覆盖 |
| `index01–08.html` | 八组作品详情页 | 可以，纯静态 |
| `images/` | 插画与项目配图 | 换图保持同名即可 |
| `other/video/` | 首屏视频与 poster；关于板块的三段行星视频 `about-planet-*.mp4`、海报 `*-poster.jpg`、门户静帧 `about-planet-orbit.jpg`；能力板块胶片 `skills-reel.mp4` 与海报 `skills-reel-poster.jpg`；联系板块《赤脉》背景 `contact-crimson.mp4` 与海报 `contact-crimson-poster.jpg` | 换视频注意保留同名 poster |
| `other/avatar/` | 3D 头像（首屏可拉扯软体脸）贴图：`neutral` / `fear` / `pain` / `surprised` 四套表情 + `skin_mask` 皮肤遮罩 | 尺寸需保持 2048×2048；页面里以内联 WebP data URI 使用 |

## 二、常见改动

**改项目文案**：`index.html` 里搜索 `var PROJECTS`，每条包含 `title / sub / desc / points / stats / tags / links`，改完保存即可；`index0X.html` 是独立页面，需要同步改一份。

**调星图观感**：搜索 `uSize`（星点大小）、`cam.dist`（远近，默认 16.3）、`wg-core`（中心光晕强度）、`SPIN`（自转速度）。

**加一组作品**：在 `PROJECTS` 里追加一条，`star` 给一个 `{arm, r, off}`（旋臂 0–3、半径 2.2–7.2），再补一个 `index0X.html`。

**换首屏视频**：替换 `other/video/bg-desktop.mp4` 与 `bg-mobile.mp4`，poster 图同步换。

**调联系板块的背景影像**：`index.html` 里搜 `contactBg`（HTML 的 `<video>` 与末尾的播放脚本）、`.contact-bg` / `.contact.is-live .contact-bg`（CSS）、`.contact::before`（遮罩）。换片同名覆盖 `other/video/contact-crimson.mp4` 与 `contact-crimson-poster.jpg` 即可，细节见下面「二·补」。

**调开场字阵**：`index.html` 里搜 `openGlitch`（`<canvas id="openGlitch">` 与 `GLITCH_COLORS` 所在的那段脚本）、`.opening-glitch` / `.opening-vignette`（CSS）。改三色只动 `GLITCH_COLORS` 一行，细节见下面「二·补7」。

**调能力板块的红幕胶片**：`index.html` 里搜 `skills-reel`（sticky 胶片层、两路 `<video id="reelA">` / `reelB`）与 `__reel`（末尾的播放 / 交叉溶化脚本），CSS 搜 `.skills-reel` / `.skills.is-live`。换片同名覆盖 `other/video/skills-reel.mp4` 与 `skills-reel-poster.jpg`；交叉溶化时长改脚本里的 `FADE`（默认 1.15s）。细节见下面「二·补6」。旧的 Threads 线场（`threadsCanvas`）已删除。

## 二·补 调「联系板块 · 《赤脉》视频背景」

- 2026-12-28 改版：联系板块（`#contact`）原先的两层 canvas —— `hyperCanvas`（WebGL 夜路光流着色器）与 `carCanvas`（Canvas2D 公路赛车）——已整段删除（两个 `<canvas>`、CSS `.hypersky` / `.carlayer`、两段 `<script>` 全部移除），换成一支循环视频做背景。想找回旧版：`git checkout 22842e75b5~1 -- index.html`。
- 现在 HTML 里只有一个视频元素：`<video class="contact-bg" id="contactBg" aria-hidden="true" muted loop playsinline preload="none" tabindex="-1" disablepictureinpicture poster="other/video/contact-crimson-poster.jpg" data-src="other/video/contact-crimson.mp4">`。
- 素材：`other/video/contact-crimson.mp4` 是动画《赤脉 CRIMSON ARTERY》的网页转码版（1080p60 / H.264 / 10.26MB / 无音轨 / CRF 23 / +faststart；原片 33.5MB 在 `D:/deepseek工作/crimson-artery/out/`）；`contact-crimson-poster.jpg`（1600×900，约 109KB）作 poster 与 `reduce` 下的静态画面。换片同名覆盖即可，记得同步换 poster。
- CSS：`.contact-bg{ position:absolute; inset:0; width:100%; height:100%; display:block; object-fit:cover; object-position:50% 46%; z-index:0; opacity:0; transition:opacity 1.2s var(--ease); pointer-events:none }`，`.contact.is-live .contact-bg{ opacity:1 }`。遮罩 `.contact::before` 左侧更实、右侧透出画面：桌面 `linear-gradient(96deg, rgba(8,7,10,.95) 0%, .86 30%, .42 58%, .10 100%)` 叠一层上下压暗；`≤900px` 换成更亮的四段竖向遮罩（.88 / .48 / .56 / .88）。想调浓淡改这两处渐变即可。
- 加载与暂停（`index.html` 末尾、`CONTACT` 视频那段 IIFE）：`preload="none"` + `data-src`，`IntersectionObserver`（`rootMargin:'360px 0px'`、`threshold: 0.02`）——首次临近时写入 `src`、`preload='auto'`、`load()` 并 `play()`，给 section 加 `is-live` 淡入；滚出视口移除 `is-live` 并 `pause()`；`visibilitychange` 切后台暂停、回来续播；`prefers-reduced-motion: reduce` 下不自动播放，只显示 poster。调试：控制台 `__contactBg.state()` 返回 `{live, inView, primed, t, d, paused, ready}`。
- 循环是 10s 硬回跳（片尾广角 → 片头俯冲），没有做交叉淡化。

> 说明：下面「二·补2」至「二·补6」保留了迭代当时的源工程路径（`portfolio/tools/…`、`Desktop/assignment5/…`、`Temp\…`、`_backup/…`）。这些目录**不在本仓库**里 —— 仓库只有成品 `index.html`（CSS / JS 全内联）、`index01–07.html` 与素材。要在仓库里改，直接按各节给出的锚点（如 `dome-root`、`SECTION`、`apCanvas`、`skills-reel`）在 `index.html` 里搜索定位；回滚以 git 历史为准（见「三、回滚」）。

## 二·补2 调「数智插画球面画廊（Dome Gallery）」

- 源文件：`portfolio/tools/dome_gallery.js`；改完跑 `python portfolio/tools/inject_dome.py`，脚本会同时写源工程 `index.src.html`（图在 `assets/illustrations/…`）与部署包 `index.html`（图在 `images/…`，脚本自动改写路径）。不要直接改 HTML 里的副本，下次注入会覆盖。
- 密度：球面是 **21 列 × 3 环 = 63 块**（旧版 35 列 × 5 行 175 块）。`SEG = 21`、`STEP = 360 / SEG ≈ 17.14°` 既是列距也是每块的角宽；`ROWS = [-STEP, 0, STEP]` 是三条纬线。每列赤道上都有一块，所以任意一列转到正前方时，它中间那块必然落在正中。CSS 里 `.dome-root{ --segments-x: 21; --segments-y: 21; --tile-radius: clamp(10px, 1.05vw, 17px); }`，`.dome-tile` 的 `inset: clamp(3px, .42vw, 7px)`。半径公式不变：桌面 1488 宽 → `--radius ≈ 743px`，正面瓷砖约 209px（旧版约 127px）。想更疏就把 `SEG` 调小（如 17 → 每块角宽 21.2°、正面约 257px），调大则更密。
- 选图顺序：`WORKS[(c + 4 * r) % 9]`（c 列、r 行）——同列三幅不同、相邻列同一行不重复、整幅排布周期 9 列（154°，在球背面），视野里不会出现「壁纸式」重复。
- 运动（一个 rAF 循环，全部按 `dt` 秒积分：60 / 120 / 240Hz 手感一致；旧版惯性是每帧 ×0.94，高刷屏上会快 4 倍）：
  - `IDLE_SPEED = 9°/s`：无人停留时的怠速漂移，`TAU_IDLE = 0.55s` 缓入缓出；
  - `SEEK_SPEED = 24°/s`：鼠标停进 `.illust-gallery`（整张卡片，含标题区）后**不停**，反而缓加速到 24°/s 继续转（`TAU_HOVER = 0.20s`），并且至少再走过 `SEEK_MIN_STEPS = 0.8` 块（实际 0.8–1.8 块，约 1.0–1.8s）；
  - 进站：`BRAKE = 40°/s²` 匀减速，`v = √(2·BRAKE·剩余角)`，刹停在 `rot.y ≡ 0 (mod STEP)` → 赤道中间那块落进正中（实测误差 < 0.01°，209px 的块中心与舞台中心偏差 < 0.02px）后 `hold` 静止；
  - `hold` 期间：指针小范围移动（累计 < `RESUME_MOVE = 96px`，如挪去点作品）不会打断；累计超过 96px 才重新起步再吸下一幅；指针移出板块立刻回到怠速漂移；
  - 拖拽：`SENS = 20px/°`，松手 `TAU_INERTIA = 0.36s` 指数惯性；仍在板块内则在惯性 < 1.6°/s 后接 `planSeek(0.55)` 吸附到对齐位，不在则回到怠速；`MAX_X = 5°` 上下限，不拖时 `TAU_TILT = 0.55s` 自动回正；
  - 放大查看 / 索引按钮 / Esc / 滚动锁 / 离屏停循环 / `reduce`（不跑循环，静态停在 `rot.y = 0` 的居中原位，拖拽无惯性）全部沿用原逻辑；放大视图打开时循环冻结，关闭后若指针还在板块内会继续转到下一幅居中停稳。
- 验证脚本：`Temp\test_dome.py`（怠速、悬停续转+刹停误差、停稳保持、小移/大移、离开、重进、拖拽+惯性+吸附、点击放大、fps）、`Temp\shot_dome_mobile.py`（390×844 与 `reduce`）、`Temp\shot_dome1.py` / `shot_dome2.py`（截图）。回归用例 `tests/features.py` 已同步为 63 块与新悬停语义。

## 二·补3 调「项目星图（八组作品的 WebGL 银河）」

- 这段脚本内联在 `index.html` 里（没有单独源文件），锚点是 `var SECTION = document.querySelector('.wg[data-work-galaxy]');`。改动走 `portfolio/tools/patch_wg_smooth.py`（幂等，同时写源工程 `index.src.html` 与部署包 `index.html`，两份的这段脚本完全一致）；改完源工程再跑一次 `python portfolio/tools/build.py` 重建 `portfolio/index.html`。
- 主循环 `frame(ts)` 里所有时间常数都以「秒」为单位、按 `dt` 做指数逼近（`k = 1 - Math.exp(-dt / TAU)`），60 / 120 / 240Hz 手感一致；旧版是每帧固定 ×0.055，在 240Hz 上等效把时间常数砍成 1/4（实测同一段 11° 视差收拢时间：旧版 240Hz 0.41s / 60Hz 1.47s；新版两边都 ≈ 0.88s）。
  - `TAU_CAM = 0.18`：相机 yaw / elev 跟随拖拽与指针视差；`TAU_DIST = 0.34`：镜头远近；`SETTLE_EPS = 0.00035`：离目标多近算停稳（弧度）。
  - `TAU_SPIN = 0.30`：松手惯性衰减；`pointermove` 里按事件间隔采样角速度（`dragVy / dragVp`，0.6 / 0.4 指数平滑），`pointerup` 时若松手前 90ms 内还在动就甩出去：`vYaw = clamp(dragVy·f, ±3.2 rad/s)`、`vElev = clamp(dragVp·f, ±1.0)`，`|v| < 0.02` 归零；停住 90ms 以上再松手不甩；`pointerdown` 会接住正在滑行的银河；`stop()`（离屏 / 切后台）会把 vYaw / vElev 清零，滚回来不会凭空滑一下。
  - `IDLE_FPS = 40`：帧预算。热区（拖拽 / 惯性 / 指针在星图里移动 / 相机还在追目标 / 悬停 / 选中，`markHot(ms)` 记 `hotUntil`）内跟屏幕满帧；真正静止时只按 40fps 重绘（银河自转外圈约 4px/s，40fps 下每帧位移 < 0.1px，肉眼无差）。实测：静止 40 draws/s、指针移动 240 draws/s、停住 1~2s 内回落 40、滚走 0。
  - 其它：`mul4(a, b, o)` 写进复用的 `mvpAll`（不再每帧 new Float32Array(16)）；`#wgCoord` 的 AZ / EL 读数只在变化时才写 DOM。
- 想调手感：改 `patch_wg_smooth.py` 里 `NEW_LOOP` 的 `TAU_*` / `IDLE_FPS` 后重跑脚本。想回到旧版：`git checkout 9ac944d -- index.html`，或从 `portfolio/_backup/index-before-wg-smooth.html`、`index-src-before-wg-smooth.html` 还原。
- 验收脚本：`Temp\test_wg_smooth.py`（14 项：离屏不画 / 空闲 40fps / 指针移动满帧 / 停住回落 / 点星开面板 / Esc / 快甩惯性约 73° 并按指数衰减 / 停稳 / 慢拖不甩 / 结束回 40fps / 滚走停 / 滚回继续 / 无报错）、`Temp\test_wg_hz.py`（240Hz vs 强制 60Hz 收拢时间对照）、`Temp\shot_wg_final.py`（桌面 / 移动端 / reduce 截图与检查）。

## 二·补4 调「关于板块 · 行星门户（Planet Portal）」

- 整个「关于」板块已换成 Planet Jumping 体验：整屏视频地貌背景（火星 / 地球 / 金星）+ 中央圆角「门户」+ 左下巨型英文单词 + 左上站点列表 + 右下事实表；点门户或左侧列表按 01 Mars → 02 Earth → 03 Venus → 01 循环穿越。旧的双面档案卡与霓虹街景背景（`about-bg.mp4` / `about-bg-mobile.mp4` / `about-bg-poster.jpg`）已删除，原文件留在 `portfolio/_backup/about-bg-old/`。
- 源文件（唯一真源）：`portfolio/tools/about_planet.css`、`about_planet.html`、`about_planet.js`（含 `__DIR__` 占位）。改完跑 `python portfolio/tools/patch_about_planet.py`，脚本幂等，一次同时重写源工程 `portfolio/index.src.html`（资源路径 `assets/video/…`）与部署包 `Desktop/assignment5/index.html`（`other/video/…`）：整段替换 CSS（`/* ---------- About … */` 到 `/* ---------- Work ---------- */`）、`<section id="about">` HTML、JS 里的 `initAboutPlanet()`，并清掉媒体查询里旧的 about/profile/pc 规则。**不要直接改 HTML 里的副本。**
- 素材（`other/video/` 与 `portfolio/assets/video/` 各一份，H.264 yuv420p 1600×900 无音轨，rm 约 0.6 / 1.7 / 1.8MB）：`about-planet-mars.mp4`（火星平原日落）、`about-planet-earth.mp4`（太空地球 → 云层 → 草原日落）、`about-planet-venus.mp4`（熔岩行星 → 隧道 → 火山地表）、`about-planet-orbit.jpg`（金星状态的门户静帧）、三张 `-poster.jpg`（`reduce` 与占位背景）。门户复用：Mars 状态的门户播 earth 视频、Earth 状态播 venus 视频、Venus 状态显示 orbit.jpg；Venus → Mars 的转场复用 mars 视频。
- 文案结构在 `about_planet.js` 顶部的 `STOPS`：三站各含 `no / word / zh / tagline / facts[[k, en, v], …] / next`；改文案只动这里。
- 画面：`#apCanvas` 用 Canvas2D 每帧重画门户——四个圆角各 18 段折线做 3D 投影（persp 850），随指针倾斜（`pointermove`：`targetY=(x/w-.5)·37.4`、`targetX=(y/h-.5)·-33`，`rot += (target-rot)·(1-exp(-dt/120))`），带投影阴影、跟随指针的径向高光、1px 细描边；门户里以 cover 方式画 `#apPortalVideo` / `#apPortalImage` / `#apTransition`（三个 1px 隐藏元素）。循环按 `FRAME_MIN=1000/72` 节流到 ~60fps，240Hz 屏不空转。
- 转场 `travel(to)`：`is-traveling` → 转场视频 `playbackRate 1.3` → 门户 `expansion` 0→1（1050ms）→ 转场播完 → 把末帧 `drawImage` 冻结到隐藏 `scene` 画布（`hasFrozen`）→ 切 state 重绘 → 内容 `is-entering` 升场 + `revealMask`（`maskScale` 0→1，1100ms）→ 冻结帧 900ms 淡出露出真实循环背景 → 暂停非当前背景视频，`busy=false`（转场期间点击被忽略）。
- 生命周期：`IntersectionObserver`（0 / .42 / .75）——可见即 `prime()` 预加载三个视频并起循环，露出 42% 触发进场动画；离屏与 `visibilitychange` 隐藏时停循环、暂停全部视频。`ResizeObserver` + `window.resize` + `fonts.ready` 都会 `sizeCanvas()`。
- `prefers-reduced-motion`：加 `is-reduce`，CSS 隐藏视频改用海报背景，不启循环、不倾斜，点门户 `commitInstant()` 直接切站，门户媒体改用静态图。
- 响应式：>1180 行 20px、≤1180 `clamp(96px,19vw,250px)`；`≤900` 切竖向堆叠（隐藏列表、门户居中在上、文案与事实表在下）；`≤600` 移动端字号；`(max-height:700px) and (min-width:901px)` 矮屏压缩。
- 调试：控制台 `__ap.state()` 看 `stop / busy / rotX / rotY / maskScale / expansion / canvasAlpha / hasFrozen / running / reduce / introStarted / visible / draws`，`__ap.go('venus')` 直接切站。
- 验收脚本（`Temp\`）：`test_ap.py`（离屏不启动 / 进场 / 满屏 / 画布像素 / 帧率 / 视差方向 / 点击转场 / 到达各站 / 列表直达 / 回环 / 离屏暂停恢复 / reduced-motion）、`shot_ap.py W H TAG`（1600×900 主流程截图）、`shot_ap_resp.py`（多视口截图与量尺）、`sc2.py`（内联脚本语法检查）。

## 二·补5 加了一组项目《霓虹雨夜 NEON RAIN》（第 07 组）

- 项目本体是独立仓库 [`dongrunxi/yuye`](https://github.com/dongrunxi/yuye)（本地源目录 `D:/deepseek工作/neon-rain-city`，Three.js 0.169 + esbuild，`dist/app.js` 已内联 three，静态托管在 GitHub Pages：`https://dongrunxi.github.io/yuye/`，物件管理台 `…/yuye/admin.html`，43 件物体）。作品集这边只引用链接，不复制它的代码和素材。
- 作品集的改动由 `portfolio/tools/patch_work_yuye.py` 一次完成（幂等，同时写 `portfolio/index.src.html` 与部署包 `index.html`）：① 在项目星图脚本的 `PROJECTS` 末尾追加第 07 条（`n / kicker / cat / meta / title / sub / desc / points / stats / tags / links / star`）——星点位置 `star: { arm: 3, r: 4.6, off: -0.3 }`，改位置只动这三个数；② 把「六组 → 七组」「06 组作品 → 07 组作品」「06 → 07」等文案与 aria-label 换掉；③ `.wg.is-static .wg-star:nth-child(7)` 无 WebGL 兜底位置；④ `.assign-strip` 末尾追加 `index07.html` 入口。
- 新增详情页 `Desktop/assignment5/index07.html`（模板同 `index06.html`，4 条要点 + 3 个数字 + 5 个标签 + 返回 / 在线体验 / 物件管理台 / GitHub 四个按钮）；同时把 `index01–06.html` 页眉的 `0X / 06` 改成 `0X / 07`。
- `PROJECTS` 的长度是动态的（星点 DOM、编号按钮、计数、上一组 / 下一组都按数组走），再加第 08 组照抄第 07 条即可，只需要记得补 nth-child(8) 兜底和详情页。
- 验收：`Temp/test_wg7.py`（本地 8134：7 星 / 7 编号 / `07 / 07 组作品` / 抽屉标题与三条链接 / 下一组回绕到 01 / 390 宽无横向溢出 / index07 页眉 07 / 07）、`Temp/shot_yuye.py`（线上 yuye 主场景加载到 `is-ready`、WebGL 2、0 报错、Asset Lab 43 张卡片）。

## 二·补6 能力板块 → 红幕胶片（The Renaissance Edition 背景电影）

- 能力板块原来的「Threads 线场」WebGL 背景已整块删除（CSS `.threadsbg` / `.skills.is-live .threadsbg`、HTML `<canvas id="threadsCanvas">`、JS 里 8.5KB 的 Threads 着色器脚本），换成 30 秒胶片《The Renaissance Edition》：红幕布前三位老学者围着笔记本电脑 → 镜头一路后拉露出幕布支架与画室 → 十二架画架同画一个题材 → 穿过门廊进入宫殿画廊，红幕成了展厅尽头的一幅画。文字内容、字号、栅格布局全部没动。
- 源文件：`portfolio/tools/skills_reel.css` / `skills_reel.html` / `skills_reel.js`，改完跑 `python portfolio/tools/patch_skills_reel.py`（幂等、可重复应用，同时写 `portfolio/index.src.html` 与 `Desktop/assignment5/index.html`：从 `/* ---------- Skills · 红幕胶片` 起整段替换到 `</style>`、把 `skills-reel` 容器整块替换、把胶片 `<script>` 替换为新脚本；`__DIR__` 按端替换成 `assets/video` / `other/video`）。
- 素材（`other/video/` 与 `portfolio/assets/video/` 各一份）：`skills-reel.mp4`（1280×720 / 24fps / 30.0s / H.264 yuv420p / 无音轨 / 3.9MB；源文件 86MB、22Mbps，重编码为 crf31 preset slower + faststart）、`skills-reel-poster.jpg`（t≈2.2s 红底三学者，103KB，作 `poster` 与减少动态效果下的静态画面）。源片来自用户提供的 `素材1.html`（CloudFront 外链），只取了胶片视频与字句灵感，原页的标题、滚动驱动、像素追踪框都没有搬。
- 实现：`.skills-reel` 是 `position: sticky; top:0; height:100svh; margin-bottom:-100svh` 的胶片层（`.skills` 的 `padding-top` 移到 `.wrap`，`min-height:100svh`），板块比一屏高时胶片钉在视口里、文案从上面滚过；手机上也不会因为 section 太高把 16:9 视频裁成一条。两路 `<video>`（`#reelA` / `#reelB`）播同一个文件：B 第一次进入视口才挂 `src` + `load()`；A 距片尾 ≤ `FADE`(1.15s) 时 B 从 0s 起 `play()` 并加 `is-fade` 淡入，`FADE*1000+160ms` 后 A 暂停归零、`cur` 换到 B——片尾（宫殿画廊）与片头（红底学者）是 1.15 秒交叉溶化，不是硬切。`rAF` 只在「在视口里 + 页面可见 + 非减少动态」时跑；离屏/切标签页即停，回来续播。`ended` 事件兜底：rAF 被节流导致没来得及交叠时，片尾直接接回片头。
- 可读性：底色变亮后 `.skills::before` 重写为「上下压暗 + 左列/右缘径向压暗」三层渐变（顶部 .97 与上一板块衔接、腰部 .30），并把本板块内的次级文字与细线提一档（`.skill-sub` .52→.8、`.skill-row p` .68→.88、`.skills-intro p` .86、`.skills-quote` .96、`.sec-top` .82、`.sec-side` .66、`.skill-arrow` .62、分隔线 .14→.2~.3、悬停底色改为暗色玻璃感、正文两层 text-shadow）。`≤900px` 换成单层更强的竖向遮罩（腰 .60）。
- 减少动态效果：不播放，只显示 `poster`，不启 rAF；`is-live` 照常加（胶片层显示）。
- 验收：`Temp/test_reel.py W H TAG`（几何：1600×900 下 section 1268 / reel 900 且 sticky；t=1.2 / 7.5 / 15.5 / 23.5 截图；30s 处 `cur` 0→1 交叉溶化、A 归零暂停、B 播放；滚出视口 paused + is-live 移除、滚回续播；reduced-motion 下 `t=0 paused` 显示海报；0 报错）、`Temp/shot_reel_resp.py`（1920/1440/1280/1024/768/390 六档：reel 始终 [0, vh]、无横向溢出）。调试：控制台 `__reel.state()`。
- 回滚：`portfolio/_backup/index-before-reel.html`、`index-src-before-reel.html` 为换背景前的两份完整 index（含 Threads 旧版）。

## 二·补7 开场加载幕布 · LetterGlitch 字阵（2026-12-28）

- 开场幕布 `#opening`（`.opening`，计数 `00 → 100`、进度条、幕布上滑 1.05s 收起）的底由原来的 `#0c090b` 纯色 + 竖线纹理，换成全屏 Canvas 字阵 `#openGlitch`，是 React 版 `LetterGlitch` 组件的原生 JS 移植（无依赖）。新增元素：`<canvas class="opening-glitch" id="openGlitch">` 与 `<div class="opening-vignette">`；旧的 `.opening::before` 竖线已删。
- 脚本位置：`index.html` 里 `<!-- ============ 开场背景：LetterGlitch ============ -->` 那段 `<script>`，在「作品集交互」脚本之前。可调参数都在顶部：
  - `GLITCH_COLORS = ['#4c0b1d', '#c9184a', '#c084d1']`（酒红 / 绯红 / 紫兰；最初是组件默认的墨绿三色，2026-12-28 晚按用户给的参考图换成现在的红紫三色）；
  - `GLITCH_SPEED = 50`（毫秒 / 次）、`SMOOTH = true`（颜色逐帧插值，`false` 直接跳色）；
  - `CHARACTERS`（字库）、`FONT_SIZE = 16`、`CHAR_W = 10`、`CHAR_H = 20`（字格 10×20px，等宽字体）。
- 机制：按 `.opening` 尺寸 × dpr（上限 2）设画布，列 `ceil(w/10)`、行 `ceil(h/20)` 铺满；每 50ms 随机挑 5% 字符换字、换目标色，颜色以 `progress += 0.05`/帧（约 0.33s）从当前色插值到目标色；每帧重绘整屏 `fillText`。`window.__openingGlitch = { start, stop, running }`。
- 可读性：`.opening` 底色 `#000`、`overflow:hidden`；`.opening-vignette` 叠三层 —— 外暗角（radial 40%→.80）、左侧压暗（90° .86→.64→.24→.02→0）、上下渐隐（.68 / .72）；`≤760px` 换成单层竖向压暗（.74 / .30 / .20 / .36 / .78），并给 `.opening-word` 加一条从左到右渐隐的暗带（`align-self:stretch` + `padding:7px 10px`）。大字、页眉、页脚、标语都补了深色 `text-shadow`。
- 生命周期：脚本加载即 `start()`；主脚本 `finishOpening()` 在幕布收起后（有动画时 1120ms 的 `setTimeout` 里，`instant / reduce` 分支立刻）调用 `__openingGlitch.stop()`，`cancelAnimationFrame` 并保留最后一帧，之后不再占用主线程。`prefers-reduced-motion: reduce` 只 `build()+draw()` 一帧静态字阵，随后 `finishOpening(true)` 隐藏幕布。`resize` 防抖 100ms 重建字阵。
- 回滚：字阵之前的纯色开场 `git checkout 068dfd45af~1 -- index.html`；绿色字阵版 `git checkout 068dfd45af -- index.html`。

## 二·补8 新增第 08 组项目《东坡行迹 · 苏轼的一生》（2026-12-29）

- 项目本体是独立仓库 [`dongrunxi/sushi`](https://github.com/dongrunxi/sushi)（静态托管 `https://dongrunxi.github.io/sushi/`）：仓库里只有单文件 `index.html`（91KB）、`.nojekyll`、`README.md`。作品集这边只引用链接，不复制它的代码与素材。
- 作品集的改动全部在 `index.html` 里（这次没有外部脚本，直接改成品，提交 `4d1e4089`）：① 在项目星图脚本的 `PROJECTS` 末尾追加第 08 条（`n / kicker / cat / meta / title / sub / desc / points / stats / tags / links / star`）——星点位置 `star: { arm: 0, r: 6.1, off: 0.36 }`（`arm` 旋臂 0–3、`r` 半径 2.2–7.2、`off` 角度偏移，改位置只动这三个数）；② 七组→八组文案：「2026 · 08 组项目 · 09 幅插画」「八组作品，一条从内容到交互的路。」「项目星图：八组作品」「八颗星分别对应八组作品」「八组作品的星点」「<b>08</b> / 08 组作品」，work 引言里补上「一卷苏轼行迹地图」；③ `.wg.is-static .wg-star:nth-child(8){left:68%;top:28%}` 无 WebGL 兜底位置；④ `.assign-strip` 末尾追加 `index08.html` 入口。
- 新增详情页 `index08.html`（模板同 `index07.html`：`08 / INTERACTIVE SCROLL`、4 条要点、3 个数字 `12 / 1 / 0`、5 个标签、返回首页 / 在线体验 / GitHub 三个按钮）；同时把 `index01–07.html` 页眉的 `0X / 07` 改成 `0X / 08`。
- 项目内容（写文案的依据，来自 sushi 仓库 README 与线上页面）：十二站年表 眉山 1037 → 常州 1101（眉山、汴京、凤翔、杭州、密州、徐州、湖州、黄州、登州、惠州、儋州、常州），每站含公元纪年与年号、古今地名、GCJ-02 坐标、事迹与代表名句，数据集中在 `STATIONS` 数组；点朱印或年表 → 地图飞向该地并展开浮层诗笺（年份 / 事迹 / 名句）；「开始漫游」→ Q 版东坡沿朱砂行迹逐站走，每到一站自动弹卡、聚焦、高亮年表；暂停 / 继续 / 重播 / 返回全景；纸色底、朱砂印、卷轴边框、inline SVG；腾讯地图 GL 通过 `window._TMapSecurityConfig` 接入地图代理，SDK 地址不带 key，`file://` 双击时进入纸色兜底。
- 验收（本地 1440×900 与 390×844）：`wg-chip` / `wg-star` 各 8 个、`wg-bar-count` 为 `08 / 08 组作品`、点 08 打开面板（标题 / 3 条要点 / 3 个数字 / 5 个标签 / 在线体验与 GitHub 两条链接）、上一组 = 07、下一组回绕 01、底部 8 个详情入口、`index08.html` 页眉 `08 / 08`、无横向溢出、0 console error。
- 再加第 09 组：照第 08 条追加到 `PROJECTS`，补 `.wg.is-static .wg-star:nth-child(9)` 兜底与 `index09.html`，把所有「08 / 八组 / 八颗」文案 +1，并把 `index01–08.html` 页眉改成 `0X / 09`。

## 三、回滚

本仓库内回滚一律用 git 历史（`index.html` 是单文件成品，CSS / JS 全内联）：

- 第 08 组《东坡行迹》接入之前（七组作品）：`git checkout 3683e34ccd -- index.html index01.html index02.html index03.html index04.html index05.html index06.html index07.html`，再 `git rm index08.html`
- 联系板块《赤脉》之前的赛车公路版：`git checkout 22842e75b5~1 -- index.html`
- 开场字阵之前的纯色开场：`git checkout 068dfd45af~1 -- index.html`
- 开场字阵最初的绿色三色版：`git checkout 068dfd45af -- index.html`
- 能力板块红幕胶片之前（Threads 线场）：`git checkout 256e2396ed~1 -- index.html`
- 关于板块行星门户之前：`git checkout 4760897212~1 -- index.html`

迭代当时的本地工作目录另有 `_backup/`、`portfolio/_backup/`（`index-before-planet.html`、`about-bg-old/` 等）和源工程 `portfolio/`，均不在本仓库。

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
| 07 霓虹雨夜 NEON RAIN | `https://dongrunxi.github.io/yuye/`（物件管理台 `/yuye/admin.html`） | `github.com/dongrunxi/yuye` |
