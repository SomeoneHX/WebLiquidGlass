# WebLiquidGlass

Android [`Kyant0/AndroidLiquidGlass`](https://github.com/Kyant0/AndroidLiquidGlass) 的 Web 移植，对应其 *Web Liquid Glass* 演示集：模糊、折射、形变、高光、涟漪与弹簧动画都在浏览器原生能力上重新实现，不使用 WebGL。

- 演示：<https://someonehx.github.io/WebLiquidGlass/>
- 用户脚本：<https://someonehx.github.io/WebLiquidGlass/liquid-glass-refract.user.js>（见 §8）
- English: [`README.en.md`](./README.en.md)

## 1. 运行

需要 Node.js（开发环境为 Node 24）与 npm。

```bash
npm install
npm run dev        # http://127.0.0.1:5173
npm run typecheck  # vue-tsc --noEmit
npm run build      # vue-tsc + vite build，产物在 dist/
npm run preview    # http://127.0.0.1:4173
```

`density = 1`，Kotlin 中的 `xx.dp` 按 1:1 映射为 CSS `px`。

## 2. 项目结构

```
WebLiquidGlass/
├── index.html
├── package.json
├── vite.config.ts                    # base:'./'、别名 '@' → './src'、dev 绑定 127.0.0.1:5173
├── tsconfig.json
├── src/
│   ├── main.ts
│   ├── App.vue                       # 外壳：目的地状态机、主题、返回按钮、布局 epoch
│   ├── style.css                     # 全局样式、安全区变量、明暗主题、user-select:none
│   ├── assets/                       # wallpaper_light.webp、clock_sdf.webp
│   ├── core/                         # 框架无关的核心
│   │   ├── animation.ts              # 共享 rAF 循环 + animationRevision（ref）
│   │   ├── glass-filter.ts           # 折射：Canvas SDF → feImage + feDisplacementMap
│   │   ├── sdf-texture.ts            # 烘焙 SDF 纹理的解码（时钟板）
│   │   ├── highlight-map.ts          # 高光强度场逐像素烘焙 + 缓存
│   │   ├── interactive-highlight.ts  # 按压高光
│   │   ├── backdrop.ts / draw-backdrop.ts
│   │   ├── destinations.ts           # CatalogDestination（14 个）
│   │   ├── math.ts / geometry.ts / shapes.ts / color.ts
│   │   ├── damped-drag-animation.ts / drag-gestures.ts / transform-gestures.ts
│   │   └── velocity-tracker.ts / progress-converter.ts / assets.ts
│   ├── components/
│   │   ├── GlassSurface.vue          # 五层玻璃容器
│   │   ├── LiquidButton.vue / LiquidToggle.vue / LiquidSlider.vue
│   │   ├── LiquidBottomTabs.vue / LiquidBottomTab.vue
│   │   ├── RippleSurface.vue         # 涟漪（走原生 @click）
│   │   ├── BackdropDemoScaffold.vue
│   │   └── FlightIcon.vue
│   ├── composables/
│   │   ├── useFrameValue.ts          # animationRevision → 响应式 ref
│   │   ├── useElementMetrics.ts      # 布局 epoch、getBoundingClientRect 反解
│   │   └── useTap.ts / useWallpaper.ts / backdrop-context.ts
│   └── views/                        # Home + 13 个演示页
│       ├── HomeContent.vue
│       ├── ButtonsContent.vue / ToggleContent.vue / SliderContent.vue
│       ├── BottomTabsContent.vue / DialogContent.vue
│       ├── LockScreenContent.vue / ControlCenterContent.vue
│       ├── MagnifierContent.vue / GlassPlaygroundContent.vue
│       ├── AdaptiveLuminanceGlassContent.vue / ProgressiveBlurContent.vue
│       └── ScrollContainerContent.vue / LazyScrollContainerContent.vue
├── userscript/
│   └── liquid-glass-refract.user.js  # 从 src/core/glass-filter.ts 提取的独立脚本（§8）
├── scripts/
│   ├── check-userscript.mjs          # 用户脚本的文本不变量
│   └── stamp-userscript.mjs          # 发布时写入 @version
└── .github/workflows/deploy.yml      # Pages 部署：构建演示 + 发布用户脚本
```

## 3. 与原版的对应关系

| 维度 | Android 原版 | 本移植 |
| --- | --- | --- |
| 语言 | Kotlin + Compose + AGSL | TypeScript + Vue 3 + Canvas 2D + CSS/SVG |
| 模糊 | `RenderEffect`（API ≥ 31） | CSS `backdrop-filter: blur()` |
| 折射 | `RuntimeShader` | Canvas 生成的位移图 + SVG `feDisplacementMap` |
| 形变 | `InverseLayerScope` 手动反演 | CSS `transform`，由浏览器反演 |
| 高光 | AGSL runtime shader + `BlendMode.Plus` | Canvas 2D 烘焙 + `mix-blend-mode: plus-lighter` |
| 页面切换 | `CatalogDestination` 状态机 | `src/core/destinations.ts` + Vue 组件切换 |

上游源码位置：演示在 `app/src/commonMain/kotlin/com/kyant/backdrop/catalog/`，库在 `backdrop/src/commonMain/kotlin/com/kyant/backdrop/`。每个移植文件的头注释写明对应的 Kotlin 文件。

目的地共 14 个：`Home` 加 13 个演示页。Vue 只做外壳（组件树、props、生命周期）；逻辑在 `src/core/`，与 Vue 唯一的耦合是 `animation.ts` 里的 `animationRevision`。没有 `vue-router`、`Pinia`、`<Transition>`：页面切换是手写状态机，形变由手写 `requestAnimationFrame` 循环驱动。

## 4. 渲染架构

### 4.1 五层结构（GlassSurface）

自下而上：

1. **shadow canvas**：投影。
2. **lens div**：空节点，只承载 `backdrop-filter` 与 `clip-path`。`backdrop-filter` 会建立 backdrop root，把子节点排除在取样范围之外，所以这一层不能有子节点。
3. **overlay canvas**：表面染色，以及非加法的 `Ambient` 高光。
4. **additive canvas**：按压高光与 `BlendMode.Plus` 的高光环，靠 `mix-blend-mode: plus-lighter` 实现加法混合。
5. **content**：真实 DOM。

高光分两张画布：Canvas 自身不能做加法，`globalCompositeOperation = 'lighter'` 只作用于画布内已有像素，干净画布上等于朝白插值（`dst + a·(255−dst)`），不是加法（`dst + a·255`）。上游写 `BlendMode.Plus` 的部分都画在带 `plus-lighter` 的 additive 画布上。

### 4.2 折射（glass-filter.ts）

`backdrop-filter` 采样元素背后已绘制的内容，玻璃不保存壁纸副本。模糊、饱和、亮度直接对应 CSS 函数；折射没有对应的 CSS 原语，走 SVG 滤镜：

- 位移图在 Canvas 上按圆角矩形 SDF 生成，与上游 `RoundedRectRefractionShaderString` 同构；
- `feDisplacementMap` 从图中读 `R = dx`、`G = dy`（128 表示不偏移），据此移动像素；
- 色散保留上游的全部 7 次采样：7 个分支，每支一张位移图 `base·(1+k·i)`（`k ∈ {1, 2/3, …, −1}`）和一个 `feColorMatrix` 频谱权重矩阵，用 `feComposite arithmetic` 链式相加，各通道权重和为 1。

位移图按 `(宽 × 高 × 圆角 × 折射深度 × 是否色散)` 缓存，同形状共享一张位图；每帧只改 `feDisplacementMap` 的 `scale`。

同一条链也处理烘焙 SDF 纹理的折射（§5）：位移图从纹理的 `r` / `gb` 通道解码，形状裁剪用纹理 alpha 做 `mask-image`。

### 4.3 高光（highlight-map / interactive-highlight）

上游用 AGSL shader 画 `Default` / `Ambient` 高光，Paint 用颜色 alpha 调制 shader 输出：高光环 alpha = `颜色alpha · |⟨SDF外法线, (cos angle, sin angle)⟩| ^ falloff`。

- 直边恒为 `0.707`；圆帽一侧为 `1.0`，另一侧为 0，高光在此断开。
- `Highlight.angle` / `falloff` 是这条公式的参数（`ControlCenterContent` 传 `falloff = 2`），不是装饰。
- `Ambient` 的 shader 返回预乘值 `half4(t,t,t,1)·intensity`，`d<0` 部分是满强度黑，配 `SrcOver` 后一侧提亮、一侧压暗，效果是斜面；`Default` 是均匀白描边，走加法混合。两者只差颜色，效果不同。

实现：逐像素烘焙强度场并缓存，`paintRing` 用 `source-in` 把强度图乘进描边。顺序是先模糊几何、再乘强度图；乘图前要把 `scratch.filter` 复位为 `'none'`。

按压高光有两个分支：上游 `SDK_INT ≥ 33` 时画 `White@0.08·progress` 平面铺底加跟随指针的径向光晕，否则单层 `0.25·progress`；Web 端两支都画。指针坐标用 `localPointerPosition()` 反解 CSS 变换，`getBoundingClientRect()` 返回的是变换后的盒子，直接相减会随拉伸量偏移。

### 4.4 动画与失效

- 动画值是普通 JS 对象，由共享 `rAF` 循环步进。
- DOM / canvas 的失效信号是 `animationRevision`，`useFrameValue` 把它包成 Vue `ref`。它必须是 `ref`：若是普通 `number`，Vue 不会置脏，数学照算而画面一帧不更新，也不报错。

### 4.5 形变

`layerBlock` 与 `offset` 合并为一个 CSS `transform`：`GlassSurface.currentCssTransform()` = `translate(offset)` + `layerTransformToCss(t)`。

`backdrop-filter` 与 `transform` 组合不放大背景。按 Filter Effects Module Level 2，元素 border box 先被变换到屏幕空间并裁剪，取样区随四边形放大，随后对内容施加逆变换：内容尺度不变，取样范围变大，背景固定在屏幕上。净效果是形变，不是放大；上游需要手动做的 `InverseLayerScope` 反演，浏览器内部已经完成，所以 `transform: scale()` 可以直接当形变用，且是合成层操作，比改 `width/height` 便宜。

## 5. 时钟板：烘焙 SDF 纹理的折射（LockScreenContent）

锁屏上的 "12:45" 是一张烘焙好的 SDF 纹理（`clock_sdf`，1599×515），由 `SdfShader.apply(48.dp, 45f)` 上屏。通道约定如下：

| 通道 | 含义 | 实测 |
| --- | --- | --- |
| `r` | 有符号距离 `sd = r/255·2 − 1`，形状外为中性 128 | 形状内占 33.6% |
| `gb` | 单位法线 `normalize(gb/255·2 − 1)` | remap 后 `\|n\|` 均值 1.005 |
| `a` | 形状掩码 `smoothstep(0.5, 1, a)` | 全透明 54.7% / 全不透明 31.2% / 软边 14.1% |

shader 只在 `sd < 0` 时生效：`intensity = circleMap(1 − min(1, −sd·1.5))` 在边界为 1，到 `sd = −0.667` 衰减为 0，有效折射带是 `R ∈ (42.5, 127.5)`，与 `lens()` 的边缘带同构。

Web 侧对应三处替换（解码在 `src/core/sdf-texture.ts`，滤镜分支是 `glass-filter.ts` 的 `spec.sdf`）：

| 原版 shader | Web | 说明 |
| --- | --- | --- |
| `content.eval(refractedCoord)` | `feDisplacementMap` 读纹理解码出的位移图 | 位图格式与 `lens()` 相同，只换了 `sd` 与法线的来源 |
| `content.eval(...) * v.a` | lens 上 `mask-image: url(clock_sdf.webp)` | 纹理 alpha 就是 `v.a`，字形保持全分辨率 |
| 两段 `color.rgb *= 1 + k` | 一张 `α` 乘法图 + `feComposite arithmetic k1=1 k3=1` | 合并为 `color·(1+α)`，交叉项为 0，`α ∈ [0, 0.5]` 不裁切 |

`onDrawBackdrop` 里的 25% 白由 `feFlood` + `feComposite operator="over"` 实现（`GlassSurface` 的 `backdropWash`），留在滤镜图内：上游它被录制进同一个 graphics layer，随 `* v.a` 一起裁进字形；画到 `onDrawSurface` 会变成盖住整个 400×129 盒子的白矩形。

### 5.1 页级遮罩（backdropScrim）

整屏 30% 黑遮罩不在板子采样的 backdrop 里：`BackdropDemoScaffold` 只把 `layerBackdrop` 挂在壁纸 `Image` 上，遮罩是绘制在后的兄弟节点，`LayerBackdropNode.draw()` 只录那一个 `drawContent()`。于是字形内折射原始壁纸（亮），字形外是压暗的壁纸（暗）。`backdrop-filter` 采的是物理上位于其后的一切，遮罩在内，字形会被压暗两次。

遮罩的污染是一次常数乘法（`rgba(0,0,0,a)` 覆盖 `W` 得 `(1−a)·W`），可以在采样后除回去：`GlassSurface` 的 `backdropScrim` → `RefractionSpec.backdropGain = 1/(1−a)` → 链首一个独立的对角 `feColorMatrix`。

- 位置在链首：污染发生在 blur 输入端，blur 是线性的，求逆放在 blur 之后仍精确。
- 独立成一个图元：wash 是 `over` 合成（需要 `0.75/0.7 > 1` 的系数，表达不了），下面的色彩矩阵归 `colorControls` 用。
- 不削顶：遮罩已把值压到 ≤ 178.5，乘 `1/0.7` 回到 ≤ 255，残差是遮罩自身的 8-bit 量化（≤ 0.7 码值）。
- 只有声明了遮罩的目的地生成该图元（`hasGain` 参与图结构缓存键）。

`ControlCenterContent` 的 `dimColor` 语义相反：它位于 `drawWithContent { drawContent(); drawRect(dimColor) }` 里，在 `layerBackdrop` 之内，应当被玻璃采样。

### 5.2 时钟的已知差异

- 时钟是静态字形：原版烘焙的就是 "12:45" 这一张纹理。改成走时按更新频率摊成本：每秒一次约 0.13 ms/帧；逐帧动画约 468 ms/秒，不可行，因为 `feImage` 的 `href` 一变，整条过滤器图要重新光栅化。

## 6. 浏览器兼容性

| 能力 | Chromium（Chrome/Edge 76+） | Safari / Firefox |
| --- | --- | --- |
| `backdrop-filter: blur()/saturate()/brightness()` | 支持 | 支持 |
| `backdrop-filter: url(#svg)`（折射） | 支持 | 声明被接受，不绘制 |
| `mix-blend-mode: plus-lighter` | 支持 | 部分支持 |

`url()` 进 `backdrop-filter` 是 Chromium 扩展。调用点始终保留一条更早的纯 `blur()` 声明作降级，非 Chromium 引擎忽略 `url()` 而只画模糊。能力探测用 `isRefractionSupported()`（`userAgentData.brands` 或 UA 正则），因为 `@supports` 在能解析但不绘制的引擎上会误报。

## 7. 源码对照

| Web | 上游 Kotlin |
| --- | --- |
| `src/core/glass-filter.ts` | `Lens.kt` / `Shaders.kt`（`RoundedRectRefractionShaderString`、`…WithDispersionShaderString`） |
| `src/core/sdf-texture.ts` | `SdfShader.kt` + `SdfShaderString` |
| `src/core/highlight-map.ts` | `HighlightStyle.kt` |
| `src/core/interactive-highlight.ts` | `InteractiveHighlight.kt` |
| `src/core/backdrop.ts` | `LayerBackdrop` 体系（简化为 Root / Empty） |
| `src/components/GlassSurface.vue` | Compose `Modifier` 玻璃链 |
| `src/App.vue` | `MainContent.kt` + `BackHandler.kt` |
| `src/core/animation.ts` | Compose `Animatable` / `InfiniteAnimationPolicy` |
| `src/core/destinations.ts` | `CatalogDestination` |

## 8. 用户脚本（Liquid Glass Refraction）

`src/core/glass-filter.ts` 零依赖（整个文件没有 `import`），因此被提取成一个独立用户脚本，把任意网站上的元素变成折射透镜。它只包含滤镜层：没有投影、高光、按压高光、形变与手势。

### 8.1 地址

| 用途 | 地址 |
| --- | --- |
| 脚本（安装 / `@require` / `@updateURL`） | `https://someonehx.github.io/WebLiquidGlass/liquid-glass-refract.user.js` |
| 演示站点 | `https://someonehx.github.io/WebLiquidGlass/` |
| 源码 | `https://github.com/SomeoneHX/WebLiquidGlass/blob/main/userscript/liquid-glass-refract.user.js` |

Pages 侧的 `@version` 由 CI 按 workflow run number 写入（`0.2.<run_number>`），每次推送都会更新，安装者按管理器检查周期自动升级。仓库内保留手写的基础版本号。

### 8.2 引入方式

```js
// ① 安装：打开上面的脚本地址即可，@updateURL 接收更新

// ② 在自己的用户脚本里 @require：
// @require      https://someonehx.github.io/WebLiquidGlass/liquid-glass-refract.user.js
// @grant        none
const { apply, unglassify } = window.LiquidGlassRefract
apply(document.querySelector('.header'), { blur: 12, refractionAmount: 30 })

// ③ 普通页面里直接引入：
// <script src="https://someonehx.github.io/WebLiquidGlass/liquid-glass-refract.user.js"></script>
```

脚本没有配置时不扫描、不修改任何元素；重复引入由加载守卫忽略，不会重复绑定监听。沙箱模式下 API 在 `unsafeWindow.LiquidGlassRefract`。

### 8.3 配置

在执行脚本前赋值 `window.LiquidGlassRefractConfig`：

```js
window.LiquidGlassRefractConfig = {
  selectors: ['.header', 'nav'],     // 自动应用的选择器；留空则什么都不做
  autoWatch: true,                   // 用 MutationObserver 跟进 SPA 插入的节点（rAF 合并）
  hotkeys: { glassify: 'alt+shift+g', unglassify: 'alt+shift+u' },  // 或 false
  defaults: { blur: 12, refractionHeight: 24 }   // 合并进默认参数
}
```

热键作用于鼠标当前指向的元素（`document.elementFromPoint`，不依赖焦点），组合键支持 `alt` / `shift` / `ctrl` / `meta`。

### 8.4 API

| 方法 | 说明 |
| --- | --- |
| `apply(el, options?)` | 把元素变成玻璃透镜，与 `glassify` 是同一个函数 |
| `glassify(el, options?)` | 同上；对同一元素重复调用是更新参数 |
| `unglassify(el)` | 撤销：恢复 inline 样式、移除 `<filter>`、注销 `ResizeObserver` |
| `applyAll()` | 按 `selectors` 扫描一次，返回本次新应用的元素 |
| `isRefractionSupported()` | 引擎探测（仅 Chromium 为真） |
| `createGlassFilter()` | 低层接口：只给 SVG 滤镜图 `{ id, update(spec, amount, zoom?, overlay?), dispose() }` |
| `activeCount()` | 当前存活的玻璃面数量 |
| `DEFAULTS` / `FILTER_PAD` / `config` / `version` | 默认参数、滤镜外扩边距（64px）、生效配置、版本号 |

### 8.5 参数

| 参数 | 默认 | 含义 |
| --- | --- | --- |
| `blur` / `saturate` / `brightness` | `8` / `1.6` / `1.06` | 与折射同处一条 `backdrop-filter`，必须靠前，裸 `url()` 会被 Chromium 忽略 |
| `refractionHeight` | `18` | 从边缘向内多深开始弯曲（px） |
| `refractionAmount` | `22` | 边缘最大位移（px），直接作为 `feDisplacementMap@scale` |
| `depthEffect` | `false` | 把向心方向混进弯折梯度 |
| `chromaticAberration` | `false` | 七分支色散：7 张位移图、28 个图元 |
| `maxArea` | `490000` | 面积上限，超过则跳过并 warn（SDF 逐像素逐分支，大元素卡主线程） |

### 8.6 使用约束

- **染色要自己给**：脚本不改元素自身样式，元素需要半透明背景（如 `background: rgba(255,255,255,.16)`），否则只有透镜没有磨砂色。
- **形状由 `border-radius` 决定**：圆角从 computed style 读取，胶囊形状写 `border-radius: 50%` 或大圆角；不要用 `clip-path` 裁这个元素，它与 `url()` 一起会把面推回 CPU 光栅化（63.3 → 8.3 fps，§10），且位移图仍按 `border-radius` 生成。
- **仅 Chromium**：Safari / Firefox 会丢掉含 `url()` 的整条声明，脚本对这类引擎只写纯模糊。
- **CSP 限制 `img-src` 时不报错**：不允许 `data:` 的页面会拒绝位移图（每个 `<feImage>` 触发一次 `securitypolicyviolation`，控制台没有报错）。脚本用 1×1 PNG 试加载一次检出后整体降级为纯磨砂并 `console.warn`。降级后画面与纯 `blur()` 相同（实测 0 px 差异），失去的是透镜本身。
- **祖先元素会截断 backdrop**：带 `filter` / `opacity < 1` / `mask` 的祖先会成为 backdrop root，玻璃只能采到它内部的内容。
- **静态透镜**：强度变化需要调用方重新设参数。

### 8.7 生成与发布

```bash
npm run check:userscript    # 语法、首尾分号守卫、版本一致性
npm run stage:userscript    # 按 CI 的方式打版到 dist/liquid-glass-refract.user.js
```

`glass-filter.ts` 改动后重新生成：用项目自带 tsc 剥类型，不手抄算法。

```bash
./node_modules/.bin/tsc src/core/glass-filter.ts --target es2022 --module esnext --outDir /tmp/strip
```

后处理两步：去掉行首的 `export `（`FILTER_PAD` / `isRefractionSupported` / `createGlassFilter` 三处），以及 `svgRoot()` 里改成 `document.body || document.documentElement`，使其能在 `<body>` 之前执行（`@require` 的场景）。改完跑 `npm run check:userscript`。

首尾的分号守卫用于拼接安全：脚本是一个 IIFE，以 `(` 开头，前一行若是 `someCall()` 会被解析成 `someCall()(function () {…})()`；结尾 `})()` 不带分号会吞掉后面以 `(` 开头的语句。两种合并都是合法 JS，解析器分不出来，所以 `check-userscript.mjs` 按文本断言这两处。

## 9. 折射的实测行为

以下数据来自 headless Chromium（ANGLE Metal / AMD Radeon RX 570）。

### 9.1 量化与零点

`feDisplacementMap` 的偏移是 `scale × (value/255 − 0.5)`，零点 127.5，8 位通道写不出来。写 128 时整幅位移图带一个常数项 `+0.5 LSB = +scale/510 px`，取样朝 (+x, +y)，透镜内容看起来往左上偏。

光栅器把位移取整到整设备像素，取样不插值，所以位移是整像素阶梯，不是随参数增长的亚像素漂移。台阶按 `amount` 每 255 一档（`scale = 2 × amount` 时 510）：

| amount | ≤126 | 127 | 128 … 382 | 383 … |
| --- | --- | --- | --- | --- |
| 实测位移 | 0.000 px | 0.63 px（仅部分像素） | 1.01 px | 2.02 px |

同一台阶内的截图逐字节相同（scale 255 与 764 渲染一致，765 起跳到 2 px）。目录里的组件到不了这个量级；`GlassPlaygroundContent` 的 256×256 hero 卡能到 `amount = 256`，fraction 0.5 时越过 255。

上游 AGSL 在浮点坐标上取样，位移场连续，没有零点偏差也没有整像素台阶；这是 web 端保真度的上限。

把 `blur()` 放到 `url()` 之后，这条整像素阶梯会被低通掉；放在之前，它原样留在边缘，看起来就是一圈圈等值线。原版两层都没有：它的位移场本来就是连续的。

### 9.2 坑口与模糊

采样位置可用相位标尺逐列反解。`amount = 32`、`refractionHeight = 18`：

| dpr | 沿边框向内的整数偏移（设备 px，每项为一段起点） | 段数 | 相邻最大跳 |
| --- | --- | --- | --- |
| 1 | 32@0 21@1 17@2 14@3 12@4 10@5 8@6 7@7 5@8 4@9 3@10 2@12 1@13 0@16 | 14 | 11.00 px = 11.00 CSS px |
| 2 | 48 59 48 41 37 33 30 28 25 23 21 19 17 16 14 13 11 10 9 8 7 6 5 4 3 2 1 0 | 28 | 11.00 px = 5.50 CSS px |

每段都落在整数设备像素上。段数随 `amount × dpr` 翻倍、跳幅减半；高密度屏在这里唯一的收益。dpr 2 的头三列（48 / 59 / 48）不是平台段：位移图是 CSS 像素分辨率，非整数缩放下被双线性放大，坑口被抹到最外约两个设备列。

坑口高度只由边框高度决定（`amount = 32`）：

| refractionHeight | 6 | 12 | 18 | 24 | 48 |
| --- | --- | --- | --- | --- | --- |
| 首跳（实测） | 18.00 | 13.00 | 11.00 | 9.00 | 7.00 |
| 段数（实测） | 7 | 11 | 14 | 17 | 19 |
| `amount·√(2/bezel)` | 18.5 | 12.8 | 10.5 | 9.1 | 6.5 |

`circleMap` 的 `1−√(1−t²)` 在 `t→1` 处斜率无穷，最外一列取到整个 `amount`，紧邻一列只取到 `falloff(−1)`，差值就是坑口。上游 AGSL 同样如此。`refractionHeight` 是照搬 Kotlin 的参数。

`blur` 排在位移之后（`blur(0px) url(#…) blur(b) …`），所以它同时压低坑口的台阶和内容本身的对比度。1 设备像素棋盘背景、120×120、圆角 8、`amount = 30`、`refractionHeight = 20`，红通道在 100 px 竖直区间上的峰峰值：

| 位移后的 blur | 0 px | 0.5 px | 1 px | 2 px | 4 px |
| --- | --- | --- | --- | --- | --- |
| 边框内 1 px | 255 | 139 | 33 | 13 | 7 |
| 边框内 10 px | 255 | 152 | 42 | 34 | 17 |
| 透镜外的背景纹理 | 255 | 255 | 255 | 255 | 255 |

第三行是不变量：`blur` 只作用于透镜采到的像素，透镜外的棋盘始终满对比。1 px 把 1 像素棋盘压到 13%，台阶已经看不见；2 px 起内部一起糊掉，只剩更软的边缘。`LiquidToggle` / `LiquidSlider` 用 `blur(dp(8) × (1 − progress))`，按下到最深处 blur 归零而透镜最强，正是台阶最明显的一格。

## 10. 性能

测试机：Intel Xeon E3-1230 v2（8 线程）+ AMD Radeon RX 570，macOS，headless Chromium（ANGLE Metal）。绝对帧率只属于这台机器。

| 场景 | 结果 |
| --- | --- |
| `ScrollContainer` 20 条整宽玻璃行滚动 | 63.3 fps（3 遍 63.1–63.5），滚完 474 ms，主线程 17.7% |
| 同上，去掉 `url(#…)` 只留模糊 | 同速 |
| 同上，隐藏全部玻璃层 | 同速 |
| 同上，玻璃面改用 `clip-path: path(…)` | 8.3 fps |

帧预算由形状的表达方式决定，其次才是面的数量：

| 形状写法 | fps |
| --- | --- |
| `border-radius` | 63.3 |
| `clip-path: path(…)` | 8.3 |

`clip-path` 是非矩形裁剪，合成器无法把它当作带滤镜的 quad，整个面退回 raster 阶段的 CPU 图像滤镜，每帧全量软件光栅化。带 `clip-path` 时关掉 GPU 只从 8.3 掉到 5.4；不带时 63.3 对 13.4。因此玻璃轮廓一律用 `border-radius`（`GlassSurface` 写 `shape.cornerRadii`），不规则轮廓用 `mask-image`。

面积只决定单次 pass 的工作量，离屏的面不会被画：同一个 31 面的页面，可见 8 个透镜 29 fps，可见 3 个 60 fps；总数从 16 加到 31 而可见数不变时帧率不变（29.9 / 30.4）。预算按同屏可见的透镜面算。

### 10.1 每帧只做必要的事

默认构建的滚动不受滤镜限制：63.3 fps，与隐藏全部玻璃层同速。带 `clip-path` 的面退回 CPU 光栅化，此时去掉 `url(#svgFilter)` 会从 8.5 回到 63 fps。JS 侧只跳过同值写入，不做降级：

| 位置 | 做法 |
| --- | --- |
| `glassFilter.update()` | 按节点记住上次的 `feDisplacementMap[scale]`，同值不写（滚动时每帧相同，`fe 写入 = 0`） |
| `buildMap` | 只扫描边界允许的行列，中性灰一次 `Uint32Array.fill` 写入 |
| `MAP_LIMIT` | 96（一次带色散的按压就要 42 个条目） |
| `isRefractionSupported()` | 记忆化 |
| `GlassSurface` 样式写入 | transform / border-radius / 遮罩梯度 / `backdrop-filter` 同值跳过 |
| 三层装饰画布 | 绘制签名不变则跳过（30 帧共 154 次画布操作） |

按压的另一处开销：按住 `Toggle` 1.5 s 会重建 15–18 张位移图，其中 63–80 ms 在 `canvas.toDataURL`（主线程同步 PNG 编码）。它分散在十几帧里，帧率上看不出，是这一屏按下时唯一接近卡顿的地方。要再降有两条路，都是取舍：把编码挪出帧（`OffscreenCanvas.convertToBlob` + `URL.createObjectURL`，但 `blob:` 的 CSP 接受面比 `data:` 窄，影响用户脚本可用站点），或按 `refractionHeight` 预生成阶梯。

### 10.2 重建：几何一变就整张重跑

位移图按 `(宽 × 高, 圆角, refractionHeight, 标志, 分支, padding)` 缓存，任何一项变了就整张重来：带内 SDF 扫描、每个边缘像素的法线、一次同步 PNG 编码。`refractionHeight = 20`、`refractionAmount = 30` 的 1180×53 面上，一次未命中的重建约 10 ms（§10 的测试机）。

| 成本项 | 随什么增长 |
| --- | --- |
| PNG 编码 | 位图面积（元素尺寸 + `padding` 两侧） |
| 扫描 + 法线 + 写图 | 边缘像素数（该几何约 4.9 万个） |

Toggle 拇指那种小面是编码占大头（[§10.1](#101-每帧只做必要的事) 的 63–80 ms），整宽的栏反过来。拖拽窗口时 `ResizeObserver` 每帧触发一次重建，超过 16.7 ms 的帧预算就是每帧掉一帧。

### 10.3 每个边缘像素要算什么

法线是闭式的：`gradSdf` 的圆角半径取 `min(1.5r, min(w, h)/2)`（`Shaders.kt:79`），角盒之外的法线即 `(max(qx, 0), max(qy, 0))` 归一化，直边上一分量为零。

单 tap 时 `m = falloff ≤ 1`，峰值与几何无关，编码在扫描时直接写入；带色散时七个 tap 的峰值依赖几何与每个 tap，先收集边缘像素求 `vmax`，再编码一遍。

单 tap 的码值上限是峰值 `falloff` 的 127 倍，`refractionHeight` 越小密度越低。坑口的可见台阶由设备像素决定（[§9.1](#91-量化与零点)），`amount` 远大于码值数之前看不出来。

### 10.4 padding 按 blur 推导

采样盒外的只有模糊，`3σ` 就是它的核，所以 `padding = 3 · blur + 1`：`blur(3px)` 的 1180×53 面是 1200×73，`blur(16px)` 的是 1286×99。`RefractionSpec.padding` 可以直接覆盖这个推导，不传时用 `FILTER_PAD = 64`。

## 11. 宿主页面约束

下面几条是 `backdrop-filter` 与 `mix-blend-mode` 在浏览器中的固有行为，不是本库的缺陷。宿主页面违反时，玻璃会失去折射，或画面正确但整层退回 CPU 光栅化。

### 不能放在 `position: fixed` 容器里

`additive` 层用 `mix-blend-mode: plus-lighter`，它需要一个隔离组，隔离组的边界是最近的 stacking context 祖先，同时也是 backdrop root。`position: fixed` 无条件创建 stacking context（与 `z-index` 无关），玻璃面被 `fixed` 容器包住后，`lens` 只能采到容器内部的内容，`url()` 折射不生效：只剩模糊，没有边缘弯折，`LiquidBottomTabs` 的指示器退化成一块灰药丸。

要固定在视口，用 `position: absolute` 放进不滚动、自身不创建 stacking context 的容器，并且不给它 `z-index`。

### 祖先不能带圆角裁切

`overflow: hidden`（或 `clip`）加非零 `border-radius` 的祖先会让 Chromium 跳过 `backdrop-filter` 的 SVG 滤镜路径，`lens` 采不到背景。直角裁切不受影响。

### 玻璃面自身不能用 `clip-path`

`clip-path` 配 `backdrop-filter: url(…)` 会退回 CPU 光栅化（§10）。轮廓用 `border-radius`，不规则轮廓用 `mask-image`。

### 嵌套玻璃放在玻璃面的兄弟层

`GlassSurface` 的 content 层带形状的 `clip-path`，被裁切的祖先会截断内层玻璃的 backdrop 捕获。内层玻璃应与外层玻璃面平级叠放在上（`LiquidBottomTabs` 的指示器），或放在不受裁切的祖先下。

## 12. 已知问题与限制

### 12.1 Bug：Toggle（LiquidToggle）

按压时拇指玻璃要采"缩小的轨道副本"，下层的真实轨道按拇指轮廓挖空（`trackClipPath` 用 nonzero 规则把 `TRACK_OUTLINE` 与反向的 `thumbHolePath` 相减）。挖孔是 `clip-path`，孔沿有抗锯齿，半覆盖像素仍带轨道色，玻璃一并采进来，拇指边缘留一圈残留像素。

### 12.2 未完成：放大镜（MagnifierContent）

透镜放大的是它自己后方的内容（`backdrop-zoom` 以透镜中心为轴取 1.5×），原版放大的是光标附近的区域：透镜悬在光标上方 80 dp，`onDrawBackdrop` 里 `withTransform { scale(1.5f); translate(top = -80f.dp.toPx()) }` 把镜下内容对到光标周围，连被放大的光标一起显示。`backdrop-filter` 只能采元素自身矩形内的像素，web 端镜下内容不同。

### 12.3 限制

- 折射只在 Chromium 可用，其他引擎降级为纯模糊。
- 位移图缓存上限 96 条（`mapCache`）。
- 站点的 CSP 不允许 `img-src data:` 时位移图被静默拒绝（§8.6）。
- 无头环境（`--dump-dom`）会饿死 `rAF`，弹簧动画只出极少帧；判断动画是否在跑应看 inline transform 是否随时间变化。
- `colorControls` 的 `brightness` 在原版是加法（进颜色矩阵常数项 `t = (0.5 − 0.5c + brightness)·255`），CSS `brightness()` 是乘法，`contrast(0.75)` 的常数比原版大 25.5，暗部偏亮。时钟板已在滤镜内用 `feColorMatrix` 精确实现（§5），其余页面仍是 CSS 版。
- 可探索的方向：位移图生成移入 Worker；为非 Chromium 引擎加 WebGL 折射回退（需放开零 WebGL 的约束）。
