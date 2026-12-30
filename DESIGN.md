# 设计规范：全时段自适应 3D 日式禅意庭院 SaaS Hero（电影级分层渲染 + 单通 WebGL 着色器版）

请把下面这份 `DESIGN.md` 当作接下来所有界面与首屏代码的设计规范：严格使用 YAML 里的四时段光学参数、轻字重排版、三层景深夹心结构、实时 GLSL 水波折射/灯笼闪烁/星空遮罩架构与 `1.6s` 开场编排，遵守文末的「反 AI 味约束清单」，不使用任何 Emoji，导航与信任徽标统一使用线性内联 SVG。

<DESIGN.md>
---
version: "3.2"
name: "Koma — Cinema Time-of-Day Crisp Voxel Zen SaaS Hero"
description: "1:1 复刻 @demogrgn_ 的全时段自适应 3D 体素日式庭院 SaaS 首屏：三张像素对齐且天空调和净化的 Blender/Octane 级时段渲染底图（清晨 / 日落 / 午夜）+ 原生 2x 高 DPI 锐利 3D 平面着色体素前景樱花/秋枫垂枝（零虚化、原地逐块结晶进场与独立微风摆动）+ 单 Draw-Call WebGL GLSL 片元着色器（4x4 Bayer 抖动底布 + 中心远山向外扩散粉色像素马赛克开场揭示 + 连续 24h 插值 + 锦鲤池实时正弦波纹 + 纯天空掩码星点 + 石灯笼暖金光晕与水面倒影），配合精准 6 段原地像素溶解 UI 入场编排。"
assets:
  morning: "bg_morning.jpg"   # 1344x756 像素对齐 + C1 调和净化天空（原始备份 bg_morning_orig.jpg）
  sunset: "bg_sunset.jpg"     # 1344x756 像素对齐 + C1 调和净化天空（原始备份 bg_sunset_orig.jpg）
  night: "bg_night.jpg"       # 1344x756 像素对齐 + C1 调和净化天空（原始备份 bg_night_orig.jpg）
  fgBranches: "运行时按 2x DPR 预烘 3 组锐利 3D 平面着色体素枝条精灵（L1 左上主樱花冠 / L2 压字垂枝 / R1 右上秋枫枝）× 晨/暮/夜 3 套光照"
brand:
  accent: "#D6457E"
  accentHover: "#C2386F"
  navSurface: "linear-gradient(180deg, rgba(255,255,255,0.93) 0%, rgba(248,250,252,0.87) 100%)"
  navBorder: "rgba(255, 255, 255, 0.86)"
  navInk: "#27272A"
layers:
  z1_bgGL: "全屏单四边形 WebGL1 GLSL 着色器（2 三角形 / 1 Draw Call）"
  z2_heroUI: "居中排版层（New 公告胶囊 / 轻字重 H1 / 副标题 / 双胶囊 CTA / 5 信任徽标）"
  z3_fgOverlay: "2D 前景层（原生 2x 高 DPI 锐利 3D 体素樱花/红枫垂枝 + 48 片时段染色飘落花瓣与体素碎瓣，pointer-events: none）"
  z10_navbar: "超薄悬浮胶囊顶栏（38px 高，max-width 720px）"
  z20_timeDock: "右下角时段交互条（Replay / Timelapse / Live / Morning / Sunset / Dusk / Night / 24h 滑块 / 时钟 / 实时 FPS，按 H 隐藏）"
shaderUniforms:
  pondOvalMask: { center: [0.485, 0.875], radii: [0.365, 0.072] }
  lanternCoreUV: [0.594, 0.728]
  lanternReflectionUV: [0.592, 0.902]
  skyStarMask: "基于 bg_morning.jpg 纯蓝晴空通道分离（smoothstep(colM.b - colM.r) * smoothstep(colM.b)），零星点穿透前景樱花/红枫"
  nightGrading:
    upperFoliageMul: [0.49, 0.49, 0.60]  # 与 fgSprites.n 像素级同色分级，消除夜态前景树冠过亮
    lowerMeadowMul: 0.48                 # 保护石灯笼暖光池半径内的暖色调
timeKeyframes:
  morning_10_30: { weights: [1.00, 0.00, 0.00], lantern: 0.00, nightGrade: 0.00, stars: 0.00, textLight: 0.00 }
  sunset_17_48:  { weights: [0.00, 1.00, 0.00], lantern: 0.62, nightGrade: 0.14, stars: 0.10, textLight: 0.92 }
  dusk_19_36:    { weights: [0.00, 0.48, 0.52], lantern: 0.90, nightGrade: 0.58, stars: 0.62, textLight: 1.00 }
  night_23_24:   { weights: [0.00, 0.00, 1.00], lantern: 1.00, nightGrade: 1.00, stars: 1.00, textLight: 1.00 }
typography:
  h1:
    fontFamily: "'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', 'PingFang SC', 'Hiragino Sans GB', 'Noto Sans SC', sans-serif"
    fontSize: "clamp(38px, 5.2vw, 66px)"
    fontWeight: "300"
    lineHeight: "1.05"
    letterSpacing: "-0.036em"
    dayColor: "#18181B"
    nightColor: "#FFFFFF"
  subheadline:
    fontSize: "clamp(12.5px, 1.05vw, 14px)"
    fontWeight: "400"
    lineHeight: "1.58"
    maxWidth: "410px"
    dayColor: "#475569"
    nightColor: "#F1F5F9"
  navbar:
    height: "38px"
    maxWidth: "720px"
    linkSize: "11.5px"
openingChoreography:
  duration: "2.05s (接 0.50s 晨景停顿后自动步入 24h 昼夜延时)"
  camera: "完全静态锁定（零推镜缩放、零位移）"
  startingCanvas: "淡紫蓝 4x4 Bayer 有序抖动粉彩底布 (#DDEAF8 -> #EDE6F5 / #F2ECF6)"
  worldReveal: "0.00s -> 1.00s 从中心远山 (0.49, 0.55) 向外椭圆扩散的 128x72 粉色方形像素马赛克前沿（先远山 -> 绿丘锦鲤池 -> 红桥盆景松 -> 中景体素树与四角）"
  branchCrystallization: "0.44s -> 1.72s 左上樱花与右上秋枫前景枝条原地逐块体素结晶（不从画外滑入），结束后切回 2x 预烘精灵"
  uiInPlaceDissolveOrder:
    1_announcePill: "0.58s -> 0.96s（原地模糊/像素点溶解，无上下位移）"
    2_heroHeadline: "0.66s -> 1.12s（两行同步原地溶解，无分行错落）"
    3_subheadline:  "0.86s -> 1.28s（原地溶解）"
    4_heroCTAs:     "0.98s -> 1.40s（双按钮同步原地溶解）"
    5_trustLogos:   "1.16s -> 1.56s（全徽标原地溶解）"
    6_topNavbar:    "1.32s -> 1.86s（顶部悬浮胶囊栏最后出现）"
    7_timeDock:     "1.56s -> 1.98s"
rounded:
  pill: "9999px"
---

## 1. 三层景深夹心与像素锁定对齐架构

- **Layer 1 — 单通 WebGL 着色器背景 `#bgGL` (`z:1`)**：
  - 仅提交 1 个全屏四边形（6 顶点 / 1 Draw Call），片元着色器实时采样 3 张像素锁定的 Blender/Octane 级渲染图（`bg_morning.jpg` / `bg_sunset.jpg` / `bg_night.jpg`），按 24 小时关键帧 `smoothstep` 连续混合；
  - 严格限定在椭圆锦鲤池遮罩（`center (0.485, 0.875), radii (0.365, 0.072)`）内叠加双频正弦波纹 UV 折射与微弱水面高光，岸线零接缝；
  - 依据 `bg_morning.jpg` 蓝天色彩差计算纯天空掩码 `skyMask`，确保夜晚圆形闪烁星点仅出现在开阔夜空，绝不穿透左上虚化樱花或右上红枫；
  - 午夜态对非天空区域同步实施月光冷靛调压暗，同时精准避让石灯笼核心 `(0.594, 0.728)` 与水面倒影 `(0.592, 0.902)` 暖光池，叠加高频烛火闪烁光晕。
- **Layer 2 — 居中 Hero 排版层 (`z:2`)**：
  - 超薄亮色胶囊顶栏（`z:10`，`38px` 高）、`New` 公告胶囊、轻字重 `300` 主标题（`Let your best ideas / bloom in quiet.`）、双行副标题、双胶囊 CTA（`#D6457E` + 纯白）与 5 枚极简线性 SVG 信任徽标（`Kanso · Northbeam · Lattice · Tidepool · Meridian`）；
  - 文字极性随 `textLight` 平滑从深墨（`#18181B`）切换至纯白（`#FFFFFF`），并在日落/夜晚自动叠加轻量暗紫底影确保亮霞地平线上的高可读性。
- **Layer 3 — 原生 2x 高 DPI 锐利 3D 体素垂枝与飘瓣层 `#fgOverlay` (`z:3`, `pointer-events: none`)**：
  - 底图原有的两处虚化前景树枝已通过 C1 连续调和插值从 `bg_morning.jpg` / `bg_sunset.jpg` / `bg_night.jpg` 中无缝清除并还原纯净天空；
  - 前景改由运行时按最高 `2.0x DPR` 预烘的 3 组锐利 3D 平面着色体素枝条（`L1` 左上主樱冠、`L2` 轻搭 `"L"` / `"b"` 的镂空樱花垂枝、`R1` 右上秋枫枝）渲染，色板与立面光照严格对齐中景 Blender 体素树，晨/暮/夜 3 套材质平滑过渡；
  - 每帧仅 3 次 `drawImage` 叠加独立正弦微风摆动与鼠标 3D 视差（背后天空纯净，彻底消除重影），配 48 片时段染色飘落花瓣与体素碎瓣。

## 2. 120+ FPS 性能铁律

- 严禁在全屏实时 WebGL 画布上方对顶栏、按钮或控制条使用 `backdrop-filter: blur()`（避免 GPU 读回掉帧），改用高质感高不透明度微渐变胶囊表面。
- WebGL 上下文关闭多余 `alpha / antialias / depth / stencil`，`DPR` 上限 `1.5`，DOM 文字极性与滑块更新节流至 `10Hz`（仅在小时变化超过 `0.025` 时写入）。
- 完整支持 `prefers-reduced-motion: reduce` 无障碍降级。

## 3. 反 AI 味约束清单

- 严禁退化成粗糙 2D 纸片折线山或低模玩具几何拼装；必须保持电影级体素层次、浅景深光学虚化与精准水面倒影。
- 主标题必须保持纤细优雅的 `300` 字重与 `-0.036em` 紧字距，禁止粗黑体、渐变描边或廉价外发光。
- 全页面严禁使用 Emoji，所有图标统一 `1.8px–2px` 线性内联 `<svg>`，时钟与帧率读数使用等宽 `tabular-nums`。

</DESIGN.md>

参考实现：`D:\雅思\mutiagent\zen_saas_hero\preview.html`（同目录需包含 `bg_morning.jpg`、`bg_sunset.jpg`、`bg_night.jpg`，零外部 CDN 依赖；原始带虚化前景版已保留为 `*_orig.jpg`）。

原参考来源：https://x.com/demogrgn_/status/2130089792784519559
