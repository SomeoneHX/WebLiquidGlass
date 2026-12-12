# WebLiquidGlass

A Web port of Android [`Kyant0/AndroidLiquidGlass`](https://github.com/Kyant0/AndroidLiquidGlass), covering its *Web Liquid Glass* demo set: blur, refraction, deformation, highlights, ripple and spring animation are re-implemented on native browser capabilities, with no WebGL.

- Demo: <https://someonehx.github.io/WebLiquidGlass/>
- Userscript: <https://someonehx.github.io/WebLiquidGlass/liquid-glass-refract.user.js> (see §8)
- 中文: [`README.md`](./README.md)

## 1. Running

Requires Node.js (developed on Node 24) and npm.

```bash
npm install
npm run dev        # http://127.0.0.1:5173
npm run typecheck  # vue-tsc --noEmit
npm run build      # vue-tsc + vite build, output in dist/
npm run preview    # http://127.0.0.1:4173
```

`density = 1`, so Kotlin `xx.dp` maps 1:1 to CSS `px`.

## 2. Project structure

```
WebLiquidGlass/
├── index.html
├── package.json
├── vite.config.ts                    # base:'./', alias '@' → './src', dev bound to 127.0.0.1:5173
├── tsconfig.json
├── src/
│   ├── main.ts
│   ├── App.vue                       # shell: destination state machine, theme, back button, layout epoch
│   ├── style.css                     # globals, safe-area vars, light/dark theme, user-select:none
│   ├── assets/                       # wallpaper_light.webp, clock_sdf.webp
│   ├── core/                         # framework-agnostic core
│   │   ├── animation.ts              # shared rAF loop + animationRevision (ref)
│   │   ├── glass-filter.ts           # refraction: Canvas SDF → feImage + feDisplacementMap
│   │   ├── sdf-texture.ts            # decoding of the baked SDF texture (clock plate)
│   │   ├── highlight-map.ts          # pixel-wise highlight intensity bake + cache
│   │   ├── interactive-highlight.ts  # press highlight
│   │   ├── backdrop.ts / draw-backdrop.ts
│   │   ├── destinations.ts           # CatalogDestination (14)
│   │   ├── math.ts / geometry.ts / shapes.ts / color.ts
│   │   ├── damped-drag-animation.ts / drag-gestures.ts / transform-gestures.ts
│   │   └── velocity-tracker.ts / progress-converter.ts / assets.ts
│   ├── components/
│   │   ├── GlassSurface.vue          # the five-layer glass container
│   │   ├── LiquidButton.vue / LiquidToggle.vue / LiquidSlider.vue
│   │   ├── LiquidBottomTabs.vue / LiquidBottomTab.vue
│   │   ├── RippleSurface.vue         # ripple (via native @click)
│   │   ├── BackdropDemoScaffold.vue
│   │   └── FlightIcon.vue
│   ├── composables/
│   │   ├── useFrameValue.ts          # animationRevision → reactive ref
│   │   ├── useElementMetrics.ts      # layout epoch, getBoundingClientRect un-transform
│   │   └── useTap.ts / useWallpaper.ts / backdrop-context.ts
│   └── views/                        # Home + 13 demo pages
│       ├── HomeContent.vue
│       ├── ButtonsContent.vue / ToggleContent.vue / SliderContent.vue
│       ├── BottomTabsContent.vue / DialogContent.vue
│       ├── LockScreenContent.vue / ControlCenterContent.vue
│       ├── MagnifierContent.vue / GlassPlaygroundContent.vue
│       ├── AdaptiveLuminanceGlassContent.vue / ProgressiveBlurContent.vue
│       └── ScrollContainerContent.vue / LazyScrollContainerContent.vue
├── userscript/
│   └── liquid-glass-refract.user.js  # standalone script extracted from src/core/glass-filter.ts (§8)
├── scripts/
│   ├── check-userscript.mjs          # textual invariants of the userscript
│   └── stamp-userscript.mjs          # writes @version on release
└── .github/workflows/deploy.yml      # Pages deploy: builds the demo + publishes the userscript
```

## 3. Relationship to the original

| Aspect | Android original | This port |
| --- | --- | --- |
| Language | Kotlin + Compose + AGSL | TypeScript + Vue 3 + Canvas 2D + CSS/SVG |
| Blur | `RenderEffect` (API ≥ 31) | CSS `backdrop-filter: blur()` |
| Refraction | `RuntimeShader` | Canvas-built displacement map + SVG `feDisplacementMap` |
| Deformation | manual `InverseLayerScope` | CSS `transform`, inverted by the browser |
| Highlights | AGSL runtime shader + `BlendMode.Plus` | Canvas 2D bake + `mix-blend-mode: plus-lighter` |
| Page switching | `CatalogDestination` state machine | `src/core/destinations.ts` + Vue component swap |

Upstream layout: the demo in `app/src/commonMain/kotlin/com/kyant/backdrop/catalog/`, the library in `backdrop/src/commonMain/kotlin/com/kyant/backdrop/`. Every ported file names its Kotlin counterpart in a header comment.

There are 14 destinations: `Home` plus 13 demo pages. Vue provides only the shell (component tree, props, lifecycle); the logic lives in `src/core/`, coupled to Vue solely through `animationRevision` in `animation.ts`. No `vue-router`, `Pinia` or `<Transition>`: page switching is a hand-written state machine and deformation is driven by a hand-written `requestAnimationFrame` loop.

## 4. Rendering architecture

### 4.1 Five layers (GlassSurface)

Bottom to top:

1. **shadow canvas** — drop shadow.
2. **lens div** — an empty node carrying only `backdrop-filter` and `clip-path`. `backdrop-filter` establishes a backdrop root that excludes descendants from sampling, so this layer must have no children.
3. **overlay canvas** — surface wash and the non-additive `Ambient` highlight.
4. **additive canvas** — press highlight and `BlendMode.Plus` rings, additively blended via `mix-blend-mode: plus-lighter`.
5. **content** — the real DOM.

The highlights sit on two canvases: Canvas cannot add, `globalCompositeOperation = 'lighter'` only affects pixels already in the canvas, so on a clean canvas it interpolates toward white (`dst + a·(255−dst)`) instead of adding (`dst + a·255`). Everything upstream writes as `BlendMode.Plus` is painted on the `plus-lighter` canvas.

### 4.2 Refraction (glass-filter.ts)

`backdrop-filter` samples what is painted behind the element, so the glass keeps no copy of the wallpaper. Blur, saturation and brightness map directly to CSS functions; refraction has no CSS primitive and goes through an SVG filter:

- the displacement map is built on a Canvas from a rounded-rect SDF, isomorphic to upstream's `RoundedRectRefractionShaderString`;
- `feDisplacementMap` reads `R = dx` and `G = dy` from that map (128 means no offset) and shifts each pixel;
- dispersion keeps all 7 upstream samples: seven branches, each with a displacement map `base·(1+k·i)` (`k ∈ {1, 2/3, …, −1}`) and an `feColorMatrix` spectral-weight matrix, chained through `feComposite arithmetic`; the weights per channel sum to 1.

Maps are cached by `(width × height × corner radii × refraction depth × chromatic?)`, so identical shapes share one bitmap; per frame only `feDisplacementMap`'s `scale` changes.

The same chain handles the refraction of a baked SDF texture (§5): the displacement map is decoded from the texture's `r` / `gb` channels and the shape is cut with a `mask-image` off its alpha.

### 4.3 Highlights (highlight-map / interactive-highlight)

Upstream draws the `Default` / `Ambient` highlights with an AGSL shader, and Paint modulates the shader output by the colour alpha: ring alpha = `colourAlpha · |⟨SDF outer normal, (cos angle, sin angle)⟩| ^ falloff`.

- Straight edges are constant `0.707`; each round cap is `1.0` on one side and 0 on the other, where the highlight breaks.
- `Highlight.angle` / `falloff` are parameters of that formula (`ControlCenterContent` passes `falloff = 2`), not decoration.
- `Ambient`'s shader returns premultiplied `half4(t,t,t,1)·intensity`, so the `d<0` half is full-intensity black; with `SrcOver` one side brightens and the other darkens, giving a bevel. `Default` is a uniform white stroke with additive blending. Same colour, different result.

Implementation: the intensity field is baked pixel by pixel and cached, and `paintRing` multiplies it into the stroke with `source-in`. Blur the geometry first, then multiply; reset `scratch.filter` to `'none'` before the multiply.

The press highlight has two branches: upstream `SDK_INT ≥ 33` paints a `White@0.08·progress` flat fill plus a pointer-following radial glow, otherwise a single `0.25·progress` layer; the Web build paints both. The pointer coordinate is un-transformed with `localPointerPosition()`, because `getBoundingClientRect()` returns the transformed box and a direct subtraction drifts with the stretch.

### 4.4 Animation and invalidation

- Animation values are plain JS objects stepped by a shared `rAF` loop.
- The DOM / canvas invalidation signal is `animationRevision`, wrapped into a Vue `ref` by `useFrameValue`. It has to be a `ref`: as a plain `number` Vue never marks dirty, the maths still runs, the picture never updates, and nothing errors.

### 4.5 Deformation

`layerBlock` and `offset` collapse into one CSS `transform`: `GlassSurface.currentCssTransform()` = `translate(offset)` + `layerTransformToCss(t)`.

`backdrop-filter` combined with `transform` does not magnify the background. Under Filter Effects Module Level 2 the border box is transformed into screen space and clipped, so the sampling region grows with the quad; the inverse transform is then applied to the content, leaving the content scale unchanged and the background pinned to the screen. The net effect is deformation, not magnification; the `InverseLayerScope` inversion upstream does by hand is already performed by the browser, so `transform: scale()` works directly as deformation and is a compositor operation, cheaper than mutating `width/height`.

## 5. The clock plate: refracting a baked SDF texture (LockScreenContent)

The "12:45" on the lock screen is a baked SDF texture (`clock_sdf`, 1599×515) pushed on screen by `SdfShader.apply(48.dp, 45f)`. Channel conventions:

| Channel | Meaning | Measured |
| --- | --- | --- |
| `r` | signed distance `sd = r/255·2 − 1`, neutral 128 outside | 33.6% inside the shape |
| `gb` | unit normal `normalize(gb/255·2 − 1)` | mean `\|n\|` after remap 1.005 |
| `a` | shape mask `smoothstep(0.5, 1, a)` | 54.7% clear / 31.2% opaque / 14.1% soft edge |

The shader acts only where `sd < 0`: `intensity = circleMap(1 − min(1, −sd·1.5))` is 1 at the boundary and decays to 0 by `sd = −0.667`, so the effective band is `R ∈ (42.5, 127.5)`, the same band shape as `lens()`.

The Web side mirrors this in three substitutions (decoding in `src/core/sdf-texture.ts`, filter branch `spec.sdf` in `glass-filter.ts`):

| Upstream shader | Web | Note |
| --- | --- | --- |
| `content.eval(refractedCoord)` | `feDisplacementMap` over a map decoded from the texture | same bitmap format as `lens()`; only the source of `sd` and the normal changes |
| `content.eval(...) * v.a` | `mask-image: url(clock_sdf.webp)` on the lens | the texture alpha is `v.a`; glyphs keep full resolution |
| two `color.rgb *= 1 + k` terms | one `α` map + `feComposite arithmetic k1=1 k3=1` | collapses to `color·(1+α)`; the cross term is 0, so `α ∈ [0, 0.5]` never clips |

The 25% white in `onDrawBackdrop` is a `feFlood` + `feComposite operator="over"` (`GlassSurface`'s `backdropWash`) and stays inside the filter graph: upstream it is recorded into the same graphics layer and cut to the glyphs by `* v.a`; routed through `onDrawSurface` it becomes a white rectangle over the whole 400×129 box.

### 5.1 Page-level scrim (backdropScrim)

The 30% black scrim is not in the backdrop the plate samples: `BackdropDemoScaffold` puts `layerBackdrop` on the wallpaper `Image` only, the scrim is its later-painted sibling, and `LayerBackdropNode.draw()` records just that one `drawContent()`. So the glyphs refract the raw wallpaper (bright) while everything around them is dimmed. `backdrop-filter` samples everything physically behind, scrim included, so the glyphs get dimmed twice.

The contamination is one constant multiplication (`rgba(0,0,0,a)` over `W` gives `(1−a)·W`), so it is divided back out after sampling: `GlassSurface`'s `backdropScrim` → `RefractionSpec.backdropGain = 1/(1−a)` → one stand-alone diagonal `feColorMatrix` at the head of the chain.

- At the head: the contamination is at the input of the blur, and blur is linear, so undoing it after the blur stays exact.
- Stand-alone: the wash is an `over` composite (it would need a coefficient of `0.75/0.7 > 1`), and the colour matrix below belongs to `colorControls`.
- Nothing clips: the scrim has pushed values to ≤ 178.5 and `× 1/0.7` lands back at ≤ 255; the residue is the scrim's own 8-bit quantisation (≤ 0.7 code values).
- Only a destination that declares a scrim generates the primitive (`hasGain` is part of the graph cache key).

`ControlCenterContent`'s `dimColor` is the other way round: it lives in `drawWithContent { drawContent(); drawRect(dimColor) }`, inside `layerBackdrop`, and is meant to be sampled.

### 5.2 Clock: known differences

- The clock is a static face: upstream bakes exactly this "12:45" texture. A ticking clock spreads the cost by update rate: once a second is about 0.13 ms per frame; per-frame animation is about 468 ms per second and not viable, since changing an `feImage` `href` re-rasterises the whole filter graph.

## 6. Browser compatibility

| Capability | Chromium (Chrome/Edge 76+) | Safari / Firefox |
| --- | --- | --- |
| `backdrop-filter: blur()/saturate()/brightness()` | supported | supported |
| `backdrop-filter: url(#svg)` (refraction) | supported | declaration accepted, nothing painted |
| `mix-blend-mode: plus-lighter` | supported | partial |

`url()` inside `backdrop-filter` is a Chromium extension. Call sites always keep an earlier plain `blur()` declaration as a fallback; other engines ignore `url()` and paint blur only. Capability is probed with `isRefractionSupported()` (`userAgentData.brands` or a UA regex), because `@supports` mis-reports on engines that parse but do not paint.

## 7. Source mapping

| Web | Upstream Kotlin |
| --- | --- |
| `src/core/glass-filter.ts` | `Lens.kt` / `Shaders.kt` (`RoundedRectRefractionShaderString`, `…WithDispersionShaderString`) |
| `src/core/sdf-texture.ts` | `SdfShader.kt` + `SdfShaderString` |
| `src/core/highlight-map.ts` | `HighlightStyle.kt` |
| `src/core/interactive-highlight.ts` | `InteractiveHighlight.kt` |
| `src/core/backdrop.ts` | `LayerBackdrop` family (reduced to Root / Empty) |
| `src/components/GlassSurface.vue` | Compose `Modifier` glass chain |
| `src/App.vue` | `MainContent.kt` + `BackHandler.kt` |
| `src/core/animation.ts` | Compose `Animatable` / `InfiniteAnimationPolicy` |
| `src/core/destinations.ts` | `CatalogDestination` |

## 8. Userscript (Liquid Glass Refraction)

`src/core/glass-filter.ts` has zero dependencies (not a single `import`), so it is extracted into a standalone userscript that turns an element on any site into a refracting lens. It is the filter layer only: no shadow, highlights, press highlight, deformation or gestures.

### 8.1 URLs

| Purpose | URL |
| --- | --- |
| Script (install / `@require` / `@updateURL`) | `https://someonehx.github.io/WebLiquidGlass/liquid-glass-refract.user.js` |
| Demo site | `https://someonehx.github.io/WebLiquidGlass/` |
| Source | `https://github.com/SomeoneHX/WebLiquidGlass/blob/main/userscript/liquid-glass-refract.user.js` |

On the Pages side `@version` is stamped by CI from the workflow run number (`0.2.<run_number>`), so every push updates it and installed copies upgrade on the manager's next check. The in-repo file keeps a hand-written base version.

### 8.2 Including it

```js
// (1) Install: open the script URL; @updateURL receives updates

// (2) @require it from your own userscript:
// @require      https://someonehx.github.io/WebLiquidGlass/liquid-glass-refract.user.js
// @grant        none
const { apply, unglassify } = window.LiquidGlassRefract
apply(document.querySelector('.header'), { blur: 12, refractionAmount: 30 })

// (3) Straight <script> in a page:
// <script src="https://someonehx.github.io/WebLiquidGlass/liquid-glass-refract.user.js"></script>
```

With no configuration the script scans nothing and touches nothing; a second inclusion is ignored by its load guard and does not double-bind listeners. In sandboxed mode the API is on `unsafeWindow.LiquidGlassRefract`.

### 8.3 Configuration

Assign `window.LiquidGlassRefractConfig` before the script runs:

```js
window.LiquidGlassRefractConfig = {
  selectors: ['.header', 'nav'],     // selectors to auto-apply; empty means do nothing
  autoWatch: true,                   // follow SPA-inserted nodes with a MutationObserver (rAF-coalesced)
  hotkeys: { glassify: 'alt+shift+g', unglassify: 'alt+shift+u' },  // or false
  defaults: { blur: 12, refractionHeight: 24 }   // merged over the defaults
}
```

Hotkeys act on the element under the cursor (`document.elementFromPoint`, independent of focus); combos support `alt` / `shift` / `ctrl` / `meta`.

### 8.4 API

| Method | Description |
| --- | --- |
| `apply(el, options?)` | Turn the element into a glass lens; the same function as `glassify` |
| `glassify(el, options?)` | Same; calling it again on the same element updates the options |
| `unglassify(el)` | Undo: restore inline styles, remove the `<filter>`, unregister the `ResizeObserver` |
| `applyAll()` | Sweep `selectors` once; returns the elements newly applied this pass |
| `isRefractionSupported()` | Engine probe (true on Chromium only) |
| `createGlassFilter()` | Low level: the SVG filter graph alone, `{ id, update(spec, amount, zoom?, overlay?), dispose() }` |
| `activeCount()` | Number of live glass surfaces |
| `DEFAULTS` / `FILTER_PAD` / `config` / `version` | Default options, filter pad outset (64px), effective config, version |

### 8.5 Options

| Option | Default | Meaning |
| --- | --- | --- |
| `blur` / `saturate` / `brightness` | `8` / `1.6` / `1.06` | Live in the same `backdrop-filter` as the refraction and must come first; a bare `url()` is ignored by Chromium |
| `refractionHeight` | `18` | How far in from the rim the bend reaches (px) |
| `refractionAmount` | `22` | Largest displacement at the rim (px), fed to `feDisplacementMap@scale` |
| `depthEffect` | `false` | Blend the centripetal direction into the bend gradient |
| `chromaticAberration` | `false` | Seven-branch dispersion: 7 maps, 28 primitives |
| `maxArea` | `490000` | Area ceiling; larger elements are skipped with a warning (the SDF runs per pixel per branch and janks the main thread) |

### 8.6 Constraints

- **The tint is yours**: the script does not touch the element's own styles, so it needs a translucent background (e.g. `background: rgba(255,255,255,.16)`), otherwise there is a lens but no frosted colour.
- **Shape comes from `border-radius`**: the radius is read from computed style, so a capsule is `border-radius: 50%` or a large value. Do not clip the element with `clip-path`: together with `url()` it pushes the surface back onto CPU rasterisation (63.3 → 8.3 fps, §10), and the map still follows `border-radius`.
- **Chromium only**: Safari / Firefox drop the whole declaration containing `url()`; the script writes plain blur for those engines.
- **A CSP that restricts `img-src` fails silently**: a page without `data:` refuses the maps (one `securitypolicyviolation` per `<feImage>`, nothing in the console). The script detects it with a single 1×1 PNG load, degrades every surface to plain frosted glass and `console.warn`s. The degraded picture matches plain `blur()` (0 px difference); what is lost is the lens itself.
- **Ancestors cut off the backdrop**: any ancestor with `filter` / `opacity < 1` / `mask` becomes a backdrop root and the glass samples only what is inside it.
- **Static lens**: intensity changes require the caller to re-apply options.

### 8.7 Generating and releasing

```bash
npm run check:userscript    # syntax, semicolon guards at both ends, version agreement
npm run stage:userscript    # stamp and write dist/liquid-glass-refract.user.js the way CI does
```

After changing `glass-filter.ts`, regenerate by stripping types with the project's tsc rather than hand-copying the algorithm.

```bash
./node_modules/.bin/tsc src/core/glass-filter.ts --target es2022 --module esnext --outDir /tmp/strip
```

Two post-processing steps: drop the leading `export ` (`FILTER_PAD` / `isRefractionSupported` / `createGlassFilter`), and change `svgRoot()` to `document.body || document.documentElement` so the script can run before `<body>` exists (`@require`). Then run `npm run check:userscript`.

The semicolon guards at both ends make the file safe to concatenate: it is an IIFE starting with `(`, which would merge with a preceding `someCall()` into `someCall()(function () {…})()`, and a closing `})()` without a semicolon would swallow a following statement that starts with `(`. Both merges are valid JavaScript and no parser can tell them apart, so `check-userscript.mjs` asserts them textually.

## 9. Measured refraction behaviour

The numbers below come from headless Chromium (ANGLE Metal / AMD Radeon RX 570).

### 9.1 Quantisation and the zero point

`feDisplacementMap` offsets by `scale × (value/255 − 0.5)`, whose zero point is 127.5 — not expressible in an 8-bit channel. Writing 128 leaves a constant `+0.5 LSB = +scale/510 px` over the whole map, sampling toward (+x, +y), so the lens content reads as shifted up-left.

The rasteriser rounds the displacement to whole device pixels and does not interpolate, so the shift is a whole-pixel staircase rather than a sub-pixel drift. Steps are 255 in `amount` (510 in `scale`, which is `2 × amount`):

| amount | ≤126 | 127 | 128 … 382 | 383 … |
| --- | --- | --- | --- | --- |
| Measured shift | 0.000 px | 0.63 px (some pixels only) | 1.01 px | 2.02 px |

Screenshots inside one step are byte-identical (scale 255 and 764 render alike; 2 px starts at 765). No component in the catalog reaches that range; the 256×256 hero card in `GlassPlaygroundContent` does, crossing 255 at fraction 0.5.

Upstream AGSL samples at float coordinates, so its displacement field is continuous, with neither the zero-point bias nor the whole-pixel steps. That is the fidelity ceiling on the Web.

Putting `blur()` after `url()` low-passes that staircase; putting it before leaves it at the rim, where it reads as concentric rings. Upstream has neither layer: its field is continuous to begin with.

### 9.2 Rim cliff and blur

Sample positions are recovered per column with a phase ruler. `amount = 32`, `refractionHeight = 18`:

| dpr | integer offsets inward from the rim (device px, one entry per plateau) | plateaus | largest adjacent jump |
| --- | --- | --- | --- |
| 1 | 32@0 21@1 17@2 14@3 12@4 10@5 8@6 7@7 5@8 4@9 3@10 2@12 1@13 0@16 | 14 | 11.00 px = 11.00 CSS px |
| 2 | 48 59 48 41 37 33 30 28 25 23 21 19 17 16 14 13 11 10 9 8 7 6 5 4 3 2 1 0 | 28 | 11.00 px = 5.50 CSS px |

Every plateau lands on the integer device-pixel lattice. Plateau count scales with `amount × dpr` and each step halves; that is the only gain a high-density display gives here. The leading three columns at dpr 2 (48 / 59 / 48) are not plateaus: the map is a CSS-pixel bitmap, bilinearly upscaled at a non-integer scale, smearing the cliff across the outermost two device columns.

Cliff height depends only on the bezel (`amount = 32`):

| refractionHeight | 6 | 12 | 18 | 24 | 48 |
| --- | --- | --- | --- | --- | --- |
| First step (measured) | 18.00 | 13.00 | 11.00 | 9.00 | 7.00 |
| Plateaus (measured) | 7 | 11 | 14 | 17 | 19 |
| `amount·√(2/bezel)` | 18.5 | 12.8 | 10.5 | 9.1 | 6.5 |

`circleMap`'s `1−√(1−t²)` has infinite slope at `t→1`, so the outermost column takes the whole `amount` while its neighbour takes only `falloff(−1)`; the difference is the cliff. Upstream AGSL has the same one. `refractionHeight` is a Kotlin parameter carried over unchanged.

`blur` runs after the displacement (`blur(0px) url(#…) blur(b) …`), so it lowers the rim staircase and the content's own contrast together. 1 device-pixel checkerboard, 120×120, radius 8, `amount = 30`, `refractionHeight = 20`, peak-to-peak of the red channel over a 100 px vertical run:

| Blur after displacement | 0 px | 0.5 px | 1 px | 2 px | 4 px |
| --- | --- | --- | --- | --- | --- |
| 1 px inside the border | 255 | 139 | 33 | 13 | 7 |
| 10 px inside the border | 255 | 152 | 42 | 34 | 17 |
| Backdrop outside the lens | 255 | 255 | 255 | 255 | 255 |

The third row is the invariant: `blur` only acts on what the lens samples, so the checkerboard outside stays at full contrast. One pixel takes a 1-pixel checkerboard down to 13%, enough to hide the staircase; from 2 px the interior washes out too and only a softer edge is left. `LiquidToggle` / `LiquidSlider` use `blur(dp(8) × (1 − progress))`, so the deepest press zeroes the blur while the lens is at its strongest — exactly the step that shows most.

## 10. Performance

Machine: Intel Xeon E3-1230 v2 (8 threads) + AMD Radeon RX 570, macOS, headless Chromium (ANGLE Metal). Absolute frame rates belong to this machine.

| Scenario | Result |
| --- | --- |
| `ScrollContainer`, 20 full-width glass rows scrolling | 63.3 fps (63.1–63.5 over 3 passes), 474 ms to finish, 17.7% main thread |
| Same, `url(#…)` dropped for blur only | same speed |
| Same, all glass layers hidden | same speed |
| Same, surfaces using `clip-path: path(…)` | 8.3 fps |

The frame budget is set by how the shape is expressed first, then by surface count:

| Shape | fps |
| --- | --- |
| `border-radius` | 63.3 |
| `clip-path: path(…)` | 8.3 |

`clip-path` is a non-rectangular clip, so the compositor cannot treat the surface as a filtered quad and it falls back to the CPU image-filter path at raster time, rasterising everything in software every frame. With the clip in place, disabling the GPU only moves 8.3 to 5.4; without it, 63.3 against 13.4. Glass contours are therefore always `border-radius` (`GlassSurface` writes `shape.cornerRadii`), and irregular outlines use `mask-image`.

Area only sets the work inside one pass, and off-screen surfaces are never drawn: on the same 31-surface page, 8 visible lenses run at 29 fps and 3 visible at 60 fps, while going from 16 to 31 surfaces with the visible count unchanged moves nothing (29.9 / 30.4). The budget is the number of lenses on screen.

### 10.1 Only what a frame needs

Scrolling in the default build is not limited by the filter: 63.3 fps, the same as hiding every glass layer. A surface carrying `clip-path` falls back to CPU rasterisation, and there removing `url(#svgFilter)` takes 8.5 back to 63 fps. The JS side only skips unchanged writes; nothing degrades:

| Where | What it does |
| --- | --- |
| `glassFilter.update()` | remembers the last `feDisplacementMap[scale]` per node and skips a same-value write (identical every frame while scrolling, `fe writes = 0`) |
| `buildMap` | scans only the rows and columns the bound admits, with one `Uint32Array.fill` for the neutral word |
| `MAP_LIMIT` | 96 (one chromatic press asks for 42 entries) |
| `isRefractionSupported()` | memoised |
| `GlassSurface` style writes | transform / border-radius / mask gradient / `backdrop-filter` skipped when unchanged |
| the three decoration canvases | skipped unless the paint signature moved (154 canvas ops over 30 frames) |

The other cost: holding a `Toggle` for 1.5 s rebuilds 15–18 displacement maps, of which 63–80 ms is in `canvas.toDataURL`, a synchronous PNG encode on the main thread. It spreads across a dozen frames, so frame rate does not show it; it is the one place on that screen that comes close to a hitch. Lowering it is a trade-off either way: move the encode off the frame (`OffscreenCanvas.convertToBlob` + `URL.createObjectURL`, but `blob:` is accepted by fewer CSPs, costing the userscript usable sites), or pre-generate a ladder per `refractionHeight`.

### 10.2 Rebuilding: a geometry change reruns the whole map

Displacement maps are cached by `(width × height, corner radii, refractionHeight, flags, branch, padding)`, so any change rebuilds the bitmap outright: the rim-band SDF scan, the normal at every rim pixel, and one synchronous PNG encode. On a 1180×53 surface with `refractionHeight = 20` and `refractionAmount = 30`, an uncached rebuild takes about 10 ms (the §10 machine).

| Cost | Grows with |
| --- | --- |
| PNG encode | bitmap area (element size plus `padding` on both sides) |
| Scan + normal + write | rim pixel count (about 49,000 for that geometry) |

A small surface such as the Toggle thumb is therefore encode-dominated (the 63–80 ms in [§10.1](#101-only-what-a-frame-needs)), and a full-width bar the other way round. While a window is dragged, `ResizeObserver` rebuilds once per frame, and anything past the 16.7 ms budget drops a frame every frame.

### 10.3 What one rim pixel costs

The normal is closed-form: `gradSdf` takes its corner radius from `min(1.5r, min(w, h)/2)` (`Shaders.kt:79`), and outside the corner box the normal is `(max(qx, 0), max(qy, 0))` renormalised, with one component zero on a straight edge.

With a single tap `m = falloff ≤ 1`, the peak does not depend on the geometry, and the encode is written as the scan goes. With chromatic aberration the seven taps peak at a value that depends on the geometry and the tap, so the rim pixels are collected, `vmax` found, and a second pass encodes.

A single-tap map tops out at `127 ×` the peak `falloff`, so a smaller `refractionHeight` means a thinner code density. The visible step at the rim is set by the device pixel ([§9.1](#91-quantisation-and-the-zero-point)), which keeps this invisible until `amount` is far larger than the code count.

### 10.4 Padding follows the blur

Only the blur samples outside the box, and `3σ` is its kernel, so `padding = 3 · blur + 1`: a 1180×53 surface with `blur(3px)` gets 1200×73, one with `blur(16px)` gets 1286×99. `RefractionSpec.padding` overrides the derivation; without it, `FILTER_PAD = 64` applies.

## 11. Host page constraints

These are inherent behaviours of `backdrop-filter` and `mix-blend-mode`, not defects of this library. A host page that violates them loses the refraction, or keeps a correct picture while the surface falls back to CPU rasterisation.

### Not inside a `position: fixed` container

The `additive` layer uses `mix-blend-mode: plus-lighter`, which needs an isolated group bounded by its nearest stacking context ancestor — which is also a backdrop root. `position: fixed` always creates a stacking context, independently of `z-index`, so a glass surface inside a fixed container can only sample that container's own contents and the `url()` refraction stops: blur remains, the edge bend is gone, and the `LiquidBottomTabs` indicator degenerates into a flat grey pill.

To pin a surface to the viewport, use `position: absolute` inside a container that does not scroll and does not create a stacking context, and do not give it a `z-index`.

### No rounded clipping ancestor

An ancestor with `overflow: hidden` (or `clip`) and a non-zero `border-radius` makes Chromium skip the SVG-filter half of `backdrop-filter`, so the `lens` samples nothing. A square clip is unaffected.

### No `clip-path` on the surface itself

`clip-path` with `backdrop-filter: url(…)` falls back to CPU rasterisation (§10). Express contours with `border-radius` and irregular ones with `mask-image`.

### Nested glass in a sibling layer

`GlassSurface`'s content layer carries the shape's `clip-path`, and a clipped ancestor cuts off a nested glass's backdrop capture. Put the inner glass alongside the outer surface, layered on top (as the `LiquidBottomTabs` indicator does), or under an ancestor that does not clip.

## 12. Known issues and limitations

### 12.1 Bug: Toggle (LiquidToggle)

While pressed, the thumb's glass is meant to see a scaled copy of the track, so the real track underneath is punched out along the thumb's outline (`trackClipPath` subtracts a reversed `thumbHolePath` from `TRACK_OUTLINE` under the nonzero rule). The hole is a `clip-path` and its edge is anti-aliased: partially covered pixels still carry track colour, the glass samples them, and a ring of residue is left along the thumb's edge.

### 12.2 Not implemented: Magnifier (MagnifierContent)

The lens magnifies what sits behind the lens itself (`backdrop-zoom` takes 1.5× about the lens centre), while the original magnifies the region around the cursor: the lens floats 80 dp above it, and `withTransform { scale(1.5f); translate(top = -80f.dp.toPx()) }` in `onDrawBackdrop` lands the magnified content, cursor included, on the cursor. `backdrop-filter` only samples pixels inside the element's own rect, so the Web build shows a different piece of content.

### 12.3 Limitations

- Refraction is Chromium-only; other engines degrade to plain blur.
- Displacement maps are capped at 96 entries (`mapCache`).
- A CSP without `img-src data:` refuses the maps silently (§8.6).
- Headless environments (`--dump-dom`) starve `rAF`, so spring animations emit only a few frames; check whether the inline transform changes over time instead of looking at screenshots.
- Upstream's `colorControls` `brightness` is additive (it lands in the colour matrix constant `t = (0.5 − 0.5c + brightness)·255`), CSS `brightness()` is multiplicative, and `contrast(0.75)` carries a constant 25.5 larger than upstream's, so shadows read bright. The clock plate implements it exactly with `feColorMatrix` inside the filter (§5); every other page still uses the CSS form.
- Possible directions: move map generation into a Worker; add a WebGL refraction fallback for non-Chromium engines (which would lift the no-WebGL constraint).
