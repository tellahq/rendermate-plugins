# The Rendermate document format, for editing

`get_file` returns a `.rmate` composition as typed TSX, and `upload_file` and `edit_file` accept
typed TSX and type-check it in-process against `rmate.d.ts` (including typed workspace `.rmate`
imports) before saving. For the exact TypeScript `.d.ts` declarations of any of the 23 node tags, 50 visual effects, 9 audio
effects, `Doc.*` / `Doc.exp.*` helpers or nested types (with direct helper types inlined), call
`get_rmate_reference` (omit `name` for the full index, or pass a tag, effect, category or type
name). Full guides live at
[rendermate.com/docs/documents](https://rendermate.com/docs/documents).

## What `.rmate` does

An `.rmate` file is a whole edit and its motion graphics in one: clips cut and trimmed on a
timeline, transitions, speed changes, colour, keying and a sound mix, and around them layers
composited with keyframes, masks, track mattes, effects, adjustment layers, nested compositions and
expressions, for titles, text animation, charts, particles and 3D. Rendermate's GPU renderer draws all of it from the
TSX, with no HTML, React or other project, and the preview plays each version at once. Each row
names what to write and what to pass to `get_rmate_reference` for its fields.
[Motion graphics](#motion-graphics) below shows how to write the motion graphics rows.

### For editing and sound

| To | Write |
| --- | --- |
| Place, trim and cut clips | a `media` node per clip: `common.start` and `common.duration` place it on the timeline, `sourceIn` is its in point |
| Play clips back to back with crossfades, wipes or shader transitions | a `sequence` of `media` or `composition` children, with `transitions` |
| Speed up, slow down, reverse, freeze a frame or ramp the speed | `playbackRate` (negative plays backwards, 0 freezes), or a `sourceTime` curve for ramps; `retime: "blend"` or `"pixelMotion"` smooths slow motion |
| Crop, reframe, zoom, picture-in-picture and split screens | `sourceRect`, `destination`, `fit` and `align` on `media`, and keyframed `common.transform` |
| Nest an edit, or reuse a template with different text and media | a `composition` node with `props`, and `repeat` for one copy per item |
| Grade or correct colour | `curves`, `lut` and `colorMatrix` effects, on a clip or on an adjustment layer (`common.adjustment`) over everything below it |
| Key out a green screen or cut a person out | `screenKey`, `refineMatte`, `snapMatteEdges` and `matteChoker` effects, or `media`'s `matte` with a cut-out of the clip |
| Blend, mask and track-matte clips | `common.blendMode`, `common.masks`, and the `mask` effect with another node as the matte |
| Time things to chapters, beats or cues | `markers` on a node or composition, and `common.bind` to start, end or key a node at a marker |
| Captions timed to speech | a `text` per caption, timed from a transcript's word timings, with `animators` to highlight each word |
| Music, voice-over and sound effects | `audio` nodes and `media`'s `audio`, with `gain` (keyframe it to fade), `pan` and `mute`; `pitch: "preserve"` keeps a voice's pitch at any speed |
| EQ, compress, limit, add reverb or delay, duck music under a voice | `effects` on an `audio` node, a clip's `audio`, a `sequence` or a `composition` (`parametricEq`, `compressor` with `key`, `limiter`, `reverb`, …) |

### For motion graphics

| To make | Write |
| --- | --- |
| Text that types on, or rises, fades, blurs or turns in letter by letter, word by word or line by line | `animators` in a text's `content` (`unit: "grapheme"`, `"word"` or `"line"`, with `stagger`) |
| A number that counts up, such as a stat or a chart label | a text whose `text` is `{type: "number", value: Doc.keys(…), decimals, prefix, suffix}` |
| Vector illustrations, icons, logos and UI mockups whose shapes, colours, paths and text animate | inline `svg` markup between an `svg` node's tags, with `Doc.keys` or expressions in any attribute or text |
| Lines, icons, logos and charts that draw themselves on | a stroked `shape` or `svg` with a `trimPath` effect (or `stroke-dashoffset` in `svg`) |
| Bars, cards, pills and lower thirds | `shape` (`rect`, `roundedRect`, `circle`, `polystar`, `path`) with keyframed `transform`, or `svg` |
| Charts from data: bars, lines, pies, axes and labels | a constant holding the data and a `.map` that writes each bar, point and label, with counting numbers and `trimPath` |
| Glow, blur, drop shadows, motion blur and light streaks | `common.effects` (`glow`, `blur`, `dropShadow`, `motionBlur` and 46 more) and `common.motionBlur: {}` |
| Reveals and video inside text | a `mask` effect, or `common.masks` with a keyframed shape |
| Warps, puppet pins, liquify and echoes | `puppet`, `liquify`, `meshWarp`, `bezierWarp`, `reshape` and `echo` effects |
| Sparks, confetti, snow, dust and bursts | a `particles` node |
| Extruded, bevelled or chrome 3D text and shapes, 3D models, camera moves, depth of field, lights, shadows and reflections | `common.layer3d` (with `extrusion`), `camera`, `light` and `model` nodes |
| Bouncy, springy or custom-curved motion | `Doc.bezier(…)` or a `{type: "spring", …}` easing in `Doc.keys` |
| Motion driven by other values: follow a path, react to the music, wiggle | `Doc.exp.*` expressions (`pointOnPath`, `audioLevel`, `wiggle`, `valueAtTime`, …) |
| Grids, rows and staggered copies | `repeat` with `count` or `.map`, and `stagger` |
| Backgrounds and looks no node draws | your own SkSL or WGSL shader (`Doc.sksl`) as a paint or a `runtimeShader` effect |
| CG over real footage that looks filmed by the same phone: grain, sharpening, compression | the `fx.addGrain` built-in and the shaders in [matching a phone plate](plate-matching.md) |
| A Lottie file the user already has | a `lottie` node; write new animation with the primitives above |

A HyperFrames or Remotion project renders in Rendermate too, but only when the user already has
one. For new motion graphics, write the `.rmate` file.

## Looking up primitives & TypeScript typechecking

| Need | Call |
| --- | --- |
| Full index of every node, effect and common type | `get_rmate_reference` (no `name`) |
| One node tag's props and inlined helper types | `get_rmate_reference` with `name: "media"`, `"text"`, `"shape"`, `"svg"`, `"audio"`, `"sequence"`, `"repeat"`, `"camera"`, … |
| All 9 audio effects (loudness, limiting, ducking, EQ, reverb) | `get_rmate_reference` with `name: "audio_effects"` (or `"limiter"`, `"compressor"`, …) |
| All 50 visual effects (blur, glow, masks, color, keying, warps, 3D) | `get_rmate_reference` with `name: "effects"` (or `"blur"`, `"effect/paint"`, …) |
| Nested types, `Doc.*` helpers, `Doc.exp.*` expressions, and shaders | `get_rmate_reference` with `name: "common"`, `"Transform"`, `"Paint"`, `"MediaAudio"`, `"Layer3d"`, `"notation"`, `"expressions"`, `"shaders"` |
| Complete `rmate.d.ts` for local `tsc --noEmit` | `get_rmate_reference` with `name: "types"` (or public `GET https://api.rendermate.com/rmate.d.ts`) |

`upload_file` and `edit_file` run strict TypeScript typechecking in-process against `rmate.d.ts`,
catching wrong attributes, CSS color names, bare angles (`45` instead of `Doc.deg(45)`), animated
values in static fields (`common.start`, `canvas.width`), bad easings, unknown effects, and wrong
imported-component props before saving. You can also run `tsc` locally alongside a downloaded
`rmate.d.ts`:
`tsc --noEmit --jsx preserve --strict --target ESNext --module ESNext --moduleResolution bundler rmate.d.ts doc.tsx`.
Type annotations, `import type`, `type` / `interface` declarations, `as const`, `satisfies`, and
choice comparisons (`mode === "dark"`) are all supported; pass component arguments directly or with
`{...spread}`, never via `props={{...}}`.

## Structure and core rules

```tsx
import intro from "launch/intro.mp4";
import logo from "brand/logo.png";
import inter from "host://font/inter" with {family: "Inter", weight: "700", style: "normal"};

export default (
  <timeline
    canvas={{width: 3840, height: 2160, frameRate: 30, duration: 10, colorSpace: "srgb", alphaMode: "premultiplied"}}
  >
    <fill id="background" paint={{style: "fill", source: {type: "solid", color: "#10233f"}}} />
  </timeline>
);
```

- **Canvas:** set every `canvas` field, even for audio alone.
- **Size:** `canvas.width` and `canvas.height` are the video's size. An export renders at that size,
  and a link streams every quality up to it, at most 4K. 4K is the default: 3840×2160, 2160×3840 for
  vertical video or 2160×2160 for square. Choose another size when the video calls for one, such as
  a size the user names or one that matches the footage. Positions are in canvas pixels, so choose
  the size before you lay out nodes.
- **Frame rate:** set `canvas.frameRate` to the frame rate of the video clips the document shows,
  such as 24 for AI-generated video clips. A clip at another rate repeats or skips frames and
  stutters.
- **Units:** times are seconds (or fractions like `1 / 30`), positions are pixels from top-left,
  colors are `"#rrggbb"` / `"#rrggbbaa"`, angles are `Doc.deg(45)` / `Doc.rad(…)`, frame rates are
  numbers or fractions (`30`, `30000 / 1001`).
- **Node IDs and `common`:** every node needs a unique `id` without `/`. `common.start` and
  `common.duration` are in seconds on the enclosing composition's clock (the canvas's, or a
  `composition`'s own) and cannot exceed `canvas.duration`. A `group` keeps that clock: its
  children's `start` is not counted from the group's.
- **Paint order:** for static stacking, omit `common.order` and write siblings back to front. If one has a key, give every drawable sibling a key, lowest at the back (`"a0"` to `"az"`, then `"b00"` to `"bzz"`). A fractional tail cannot end in `0`: use `"a0V"`, never `"a00"`. To swap keys, step both at the same `"composition"` time, not `"timeline"`. Audio nodes and children of a sequence take no key.
- **Files, fonts and shaders:** upload with `upload_file` or import with `import_file` first, then
  import each file by its workspace path under a lowercase name its nodes use as the asset `id`
  (`import intro from "launch/intro.mp4";`, then `assetId="intro"`, or `fontId: "inter"` in a text
  style). The extension tells the kind. Where it doesn't, say it with `with {type: "…"}`: one of
  `media`, `image`, `svg`, `lottie`, `model`, `font`, `lut`, `sksl` or `wgsl`, such as
  `import confetti from "fx/confetti.json" with {type: "lottie"};`. Images also accept
  `colorSpace`, LUTs accept `dimension`, and fonts give
  `with {family: "Inter", weight: "700", style: "normal"}`. Built-in fonts import
  from `"host://font/<slug>"` with no upload (the next section lists all 20). A file is always in
  the workspace, never an HTTP or `data:` URL (`file.media_not_file`). Custom SkSL or WGSL shaders
  can be declared once with ``const vignette = Doc.sksl`…`;`` (or ``Doc.wgsl`…`;``) and reused via
  `shaderId: vignette`, written inline at ``shaderId: Doc.sksl`…` ``, or imported from a workspace
  `.sksl`/`.wgsl` file (`import vignette from "shaders/vignette.sksl";`, pinned to its version at
  save time). No manual `sha256` is needed. Each version pins the file content at commit time.
- **Templates:** a `.rmate` file with arguments is
  `export default function ({title = "Title"}) { return (<timeline …>…</timeline>); }` and plays
  with its defaults. Import a `.rmate` file under a PascalCase name,
  `import LowerThird from "templates/lower-third.rmate";`, and place it like a component with its
  arguments as attributes: `<LowerThird id="speaker" common={{start: 4, duration: 4}}
  title="Ada Park" />`. An argument's default sets its kind: a number, a text, a boolean or a list
  of texts as itself, and any other kind named, such as a colour `accent = Doc.color("#ffd84d")`
  (`get_rmate_reference` with `name: "notation"` lists them all). A text default where a colour
  goes is `validation.prop_type_mismatch`. Rendermate saves the import with the version it found (`@3`), and saved
  versions keep rendering it; import it again without `@` to take the newest. The
  `file.import_*` errors name what's wrong at the import's line.
- **Animation and reuse:** keyframe curves, constants, components, `<repeat>` and `.map` (see
  "Animation and reuse" below) expand when saved, so copy `old_text` from a fresh `get_file`.

## Writing each kind of node

Every example here is valid as written. Import workspace files and built-in fonts before
`export default`, under the `id` their nodes use (`assetId="intro"`, `fontId: "inter"`). The
extension tells the kind; add `with {type: "…"}` when it doesn't:

```tsx
import intro from "launch/intro.mp4";
import logo from "brand/logo.png";
import brand from "brand/Brand-Bold.ttf" with {family: "Brand", weight: "700", style: "normal"};
import inter from "host://font/inter" with {family: "Inter", weight: "700", style: "normal"};
```

A font import, built-in (`"host://font/<slug>"`) or a workspace `.ttf`, `.otf`, `.woff` or `.woff2` file, must give all three `with` fields as strings, or it fails with `jsx.import` ("an import of a font gives its `family`"). `family` is the family name the face is registered under, which SVG `fontFamily` names. `weight` is a whole number from 1 to 1000 (400 regular, 700 bold), the weight text asks for when its style gives no `fontWeight`. `style` is `"normal"`, `"italic"` or `"oblique"`. One variable font import covers its full `wght` range: set numeric `fontWeight: 700` rather than `"bold"`. The import's `weight` applies when the text style omits `fontWeight`. Google Fonts' Inter v4.001 supports `fontVariations: {opsz: 32}` (range 14–32). Upload a matching `.ttf` or `.otf` for other axes or static weights.

| Slug | Family | Weight | `fontVariations` axes |
| --- | --- | --- | --- |
| archivo | Archivo | 100–900 | wght, wdth |
| barlow | Barlow | 500 | Static |
| caveat | Caveat | 400–700 | wght |
| dm-sans | DM Sans | 100–1000 | wght, opsz |
| figtree | Figtree | 300–900 | wght |
| inter | Inter | 100–900 | wght, opsz |
| lora | Lora | 400–700 | wght |
| merriweather | Merriweather | 300–900 | wght, wdth, opsz |
| montserrat | Montserrat | 100–900 | wght |
| nunito-sans | Nunito Sans | 200–1000 | wght, wdth, opsz, YTLC |
| open-sans | Open Sans | 300–800 | wght, wdth |
| oswald | Oswald | 200–700 | wght |
| playfair-display | Playfair Display | 400–900 | wght |
| poppins | Poppins | 500 | Static |
| raleway | Raleway | 100–900 | wght |
| roboto | Roboto | 100–900 | wght, wdth |
| roboto-flex | Roboto Flex | 100–1000 | wght, wdth, opsz, slnt, GRAD, XOPQ, YOPQ, XTRA, YTUC, YTLC, YTAS, YTDE, YTFI |
| roboto-mono | Roboto Mono | 100–700 | wght |
| source-sans-3 | Source Sans 3 | 200–900 | wght |
| space-grotesk | Space Grotesk | 300–700 | wght |

Two layers swap at 2 seconds:

```tsx
<fill id="red" common={{order: {type: "steps", timeDomain: "composition",
  steps: [{time: 0, value: "a0"}, {time: 2, value: "a1"}]}}}
  paint={{style: "fill", source: {type: "solid", color: "#ff0000"}}} />
<fill id="blue" common={{order: {type: "steps", timeDomain: "composition",
  steps: [{time: 0, value: "a1"}, {time: 2, value: "a0"}]}}}
  paint={{style: "fill", source: {type: "solid", color: "#0000ff"}}} />
```

A background, a shape and a text:

```tsx
<fill id="bg" paint={{style: "fill", source: {type: "solid", color: "#10233f"}}} />
```

```tsx
<shape id="dot" common={{start: 0, duration: 3}} geometry={{type: "circle", center: {x: 1920, y: 1080}, radius: 200}} paint={{style: "fill", source: {type: "solid", color: "#ffd84d"}}} />
```

```tsx
<text id="title" common={{start: 0, duration: 3, opacity: fadeIn}} content={{type: "paragraph", text: "Hello world", position: {x: 240, y: 1720}, width: 3360, align: "left", style: {fontId: "inter", fontSize: 192, color: "#ffffff"}}} />
```

For a card, use one `radius` for all four corners. It takes a number or an elliptical point like `{x: 20, y: 12}`. Either can animate. For different corners, use `rect: {rect, topLeft, topRight, bottomRight, bottomLeft}` instead, with a point for each corner.

```tsx
<shape id="card" geometry={{type: "roundedRect", rect: {x: 0, y: 0, width: 400, height: 200}, radius: 16}} paint={{style: "fill", source: {type: "solid", color: "#ffffff"}}} />
```

A video or image. A video is silent without `audio`:

```tsx
<media id="clip" common={{start: 0, duration: 4}} assetId="intro" destination={{x: 0, y: 0, width: 3840, height: 2160}} fit="cover" sampling={{filter: "linear", mipmap: "linear"}} sourceIn={1} audio={{assetId: "intro"}} />
```

A group starts no clock. Its children's `start` is on the composition's clock, like the group's
own, not counted from the group's `start`, so this circle shows from 1 to 3 seconds; a child
without `start` begins at the composition's 0, and its `Doc.keys` count from there. The group's
own `common` keys count from the group's `start`, like every node's. Keys that fall outside a
node's window never play, and `upload_file`, `edit_file` and `inspect_rmate_file` warn with
`timing.keys_unreachable`:

```tsx
<group id="cards" common={{start: 1, duration: 3, opacity: 0.9}}><shape id="pip" common={{start: 1, duration: 2}} geometry={{type: "circle", center: {x: 200, y: 200}, radius: 40}} paint={{style: "fill", source: {type: "solid", color: "#ffffff"}}} /></group>
```

Vector graphics are SVG written between the tags of an `svg` node. It draws SVG's shapes, paths, groups, text, gradients, patterns, masks, clip paths,
markers, filters, `use` and `style`. Any attribute or text animates when its value is
`Doc.keys(…)`, an expression, or a string joined with one; SVG's own `animate` elements are not
read. `get_rmate_reference` with `name: "svg"` has the rest.

```tsx
<svg id="badge" common={{start: 0, duration: 3}} destination={{x: 660, y: 240, width: 600, height: 600}} viewBox="0 0 100 100"><circle cx={50} cy={50} r={Doc.keys([0, 10], [1, 45])} fill="#ffd84d" /><path d="M30 52 L45 66 L72 36" fill="none" stroke="#10233f" strokeWidth={6} transform={`rotate(${Doc.exp.time() * 90} 50 50)`} /></svg>
```

Sound. Sound files live in `media`, and `gain` 1 is the original amplitude:

```tsx
<audio id="music" common={{start: 0, duration: 6}} assetId="intro" sourceIn={2} gain={Doc.keys([0, 0], [1, 0.8], [4, 0.8], [6, 0])} />
```

Every sound node (`audio`, `tone`, `media`'s `audio`, `sequence`, `composition`) also takes `pan`,
`mute` and `effects`, the 9 audio effects: `limiter`, `compressor` (with a sidechain `key` for
ducking), `parametricEq`, `shelfEq`, `filter`, `reverb`, `delay`, `chorus` and `vibratoTremolo`.
They run in the order they're written, before `gain` and `pan`. `get_rmate_reference` with
`name: "audio_effects"` shows loudness, limiting and ducking chains.

## Motion graphics

Each of these is one node, valid as written. `get_rmate_reference` with the node's tag or the
effect's name lists every field, and [rendermate.com/docs/documents](https://rendermate.com/docs/documents)
has longer recipes, such as captions timed to speech, chrome text and shaders.

Text that types on letter by letter. `animators` play their keyframes on each unit, delayed by its
place times `stagger`; `unit: "word"` or `"line"` animates words or lines, and an animator can also
`translate`, `scale`, `rotation`, `blur` and `fillColor` each unit:

```tsx
<text id="name" common={{start: 0, duration: 6}} content={{type: "paragraph", text: "Dana Reyes", position: {x: 120, y: 820}, width: 1200, align: "left", style: {fontId: "inter", fontSize: 96, color: "#ffffff"}, animators: [{unit: "grapheme", stagger: 0.06, opacity: Doc.keys([0, 0, "hold"], [0.01, 1])}]}} />
```

Words that rise into place out of a blur, one after another, on a curve of your own:

```tsx
<text id="rise" common={{start: 0, duration: 6}} content={{type: "paragraph", text: "Plan. Build. Ship.", position: {x: 0, y: 200}, width: 1920, align: "center", style: {fontId: "inter", fontSize: 140, color: "#ffffff"}, animators: [{unit: "word", stagger: 0.25, opacity: Doc.keys([0, 0], [0.2, 1]), translate: {x: 0, y: Doc.keys([0, 80, Doc.bezier(0.2, 0.8, 0.2, 1)], [0.5, 0])}, blur: {x: Doc.keys([0, 20], [0.3, 0]), y: 0}}]}} />
```

A number that counts up to $7.9M:

```tsx
<text id="revenue" common={{start: 0, duration: 6}} content={{type: "paragraph", text: {type: "number", value: Doc.keys([0, 0, "easeOutCubic"], [1.5, 7.9]), decimals: 1, prefix: "$", suffix: "M"}, position: {x: 1400, y: 500}, width: 400, align: "right", style: {fontId: "inter", fontSize: 96, color: "#ffd84d"}}} />
```

A line that draws itself on. `trimPath` keeps the part of each stroked path from `start` to `end`,
so the same effect draws on an icon, a logo outline or a chart's line:

```tsx
<shape id="tick" common={{start: 0, duration: 6, effects: [{id: "draw", effect: {type: "trimPath", start: 0, end: Doc.keys([0, 0, "easeInOutCubic"], [1, 1])}}]}} geometry={{type: "path", path: "M300 600 L380 680 L540 500", fillType: "winding"}} paint={{style: "stroke", strokeWidth: 16, strokeCap: "round", strokeJoin: "round", source: {type: "solid", color: "#3ddc97"}}} />
```

Shadow `blur` (shape, text, decoration) and the `blur` and `dropShadow` effects' `radiusX` and `radiusY` take Gaussian sigma in pixels. Halve CSS `box-shadow` and `text-shadow` blur radii (`20px` becomes `10`); copy CSS `blur()` and `drop-shadow()` filter values directly.

A dot that springs in, glows, and blurs as it moves:

```tsx
<shape id="pop" common={{start: 0, duration: 6, origin: {x: 960, y: 640}, transform: {scaleX: Doc.keys([0, 0, {type: "spring", stiffness: 180, damping: 12, mass: 1, initialVelocity: 0}], [0.8, 1]), scaleY: Doc.keys([0, 0, {type: "spring", stiffness: 180, damping: 12, mass: 1, initialVelocity: 0}], [0.8, 1])}, effects: [{id: "glow", effect: {type: "glow", threshold: 0.1, softness: 0.6, radius: 30, intensity: 1.2}}], motionBlur: {}}} geometry={{type: "circle", center: {x: 960, y: 640}, radius: 60}} paint={{style: "fill", source: {type: "solid", color: "#ff6b4a"}}} />
```

A burst of 500 sparks that shrink as they fall. `Doc.keys("life", …)` runs over each particle's
life, from 0 at its birth to 1 at its end:

```tsx
<particles id="sparks" common={{start: 0, duration: 5}} seed={7} maxParticles={1500} stepsPerSecond={60} emitter={{shape: {type: "point"}, position: {x: 960, y: 520}, rate: 0, bursts: [{id: "pop", at: 0.3, count: 500}], velocity: {speed: 750, speedRandom: 0.7, direction: 270, spread: 360}, longevity: 1.8, longevityRandom: 0.4}} particle={{kind: {type: "shape", shape: "softCircle"}, size: 30 * Doc.keys("life", [0, 1], [1, 0]), sizeRandom: 0.5, color: "#ffd84d"}} physics={{gravity: 650, drag: 1.4}} />
```

Solid 3D text, lit from the side and filmed by a camera, turning up into place. A node with
`common.layer3d` joins the 3D scene, where `extrusion` gives it depth, `light` nodes light it and
it casts shadows; a `model` node adds a glTF or USD file to the same scene:

```tsx
<camera id="cam" common={{start: 0, duration: 3, transform: {z: -1500}}} zoom={1500} pointOfInterest={{x: 960, y: 540, z: 0}} />
```

```tsx
<light id="key" common={{start: 0, duration: 3, transform: {translateX: 400, translateY: 0, z: -1000}}} lightType="point" intensity={1} castsShadows={true} />
```

```tsx
<text id="solid" common={{start: 0, duration: 3, origin: {x: 960, y: 540}, layer3d: {castsShadows: "on", extrusion: {depth: 30, bevel: {style: "convex", depth: 4}}}, transform: {xRotation: Doc.deg(Doc.keys([0, 70, "easeOutCubic"], [1.5, 0]))}}} content={{type: "paragraph", text: "NOVA", position: {x: 360, y: 480}, width: 1200, align: "center", style: {fontId: "inter", fontSize: 220, color: "#d8dce4"}}} />
```

A wipe that reveals a node: `common.masks` cuts it to a shape whose keyframes move:

```tsx
<text id="wiped" common={{start: 0, duration: 4, masks: [{id: "wipe", geometry: {type: "rect", rect: {x: 0, y: 0, width: Doc.keys([0, 0, "easeOutCubic"], [1, 1920]), height: 1080}}}]}} content={{type: "paragraph", text: "Launch week", position: {x: 0, y: 460}, width: 1920, align: "center", style: {fontId: "inter", fontSize: 160, color: "#ffffff"}}} />
```

## Animation and reuse

Animate any number or color with `Doc.keys([seconds, value, easing?], …)`, timed from the node's
start, with strictly increasing times. The easings are `linear`, `hold`, `easeIn`, `easeOut` or
`easeInOut` followed by `Sine`, `Quad`, `Cubic`, `Expo` or `Back`, a curve of your own with
`Doc.bezier(x1, y1, x2, y2)`, and a spring. For example:
`Doc.keys([0, 0, {type: "spring", mass: 1, stiffness: 180, damping: 12, initialVelocity: 0}], [1, 75])`.
It runs in seconds until the next keyframe. Allow time to settle. Set `clampOvershoot: true` to
stop at the first boundary it would cross. Omit `stepsPerSecond` for the analytical solution;
set it for fixed steps with optional `precision` (rest threshold for distance and speed).
For a value following multiple targets, use `Doc.spring({spring: {mass, stiffness, damping},
targets: [{time, value}, …], timeDomain, frames: {framesPerSecond}, stepsPerSecond, precision})`.

Expressions use standard JS
operators, `Math.*`, and `Doc.exp.*` (`Doc.exp.time()`, `Doc.exp.canvas.width`, `Doc.exp.index()`,
`Doc.exp.numLayers()`, `Doc.exp.clamp(…)`, `Doc.exp.mod(…)`, etc.). Before `export default`,
declare named curves, function curves, constants and components:

```tsx
const fadeIn = Doc.keys([0, 0, "easeOutCubic"], [0.6, 1]);
```

```tsx
const pulse = (t: Scalar, speed: Scalar) => 0.5 + 0.5 * Math.sin(t * speed);
```

```tsx
const BRAND = "#10233f"; const WORDS = ["Plan", "Record"];
```

```tsx
function Label({text = "Label", y = 0}: {text?: TextValue; y?: Scalar} = {}) { return (<Composition id="label" duration={3} width={1920} height={1080}><text id="t" common={{start: 0, duration: 3, opacity: Doc.keys([0, 0], [0.6, 1]), transform: {translateY: y}}} content={{type: "paragraph", text: text, position: {x: 120, y: 100}, width: 1680, align: "left", style: {fontId: "inter", fontSize: 96, color: "#ffffff"}}} /></Composition>); }
```

Use `Doc.random(seed)` for a constant draw in `[0, 1)` when the document is read. When you save the evaluated document, `Doc.random(...)` becomes a number literal. Vary the seed per item: ``[0, 1, 2].map(i => 40 + 80 * Doc.random(`line-${i}`))``. The algorithm is frozen: 32-bit FNV-1a of the seed's UTF-8 text, then the first Mulberry32 draw. A finite number and its decimal text give the same result. For animated seeds, use `Doc.exp.random("line", Math.floor(Doc.exp.time() * 4))`. It hashes constant strings into numeric seeds and keeps the existing expression algorithm.

Repeat a node 1 to 1024 times with `repeat` and `count`, or a component once for each item of a
list with a `.map` between `repeat`'s tags, each item its copy's `id` and the props it changes.
Outside a `repeat`, `.map` writes one node per item:

```tsx
<repeat id="dots" common={{start: 0, duration: 3}} count={8} stagger={0.1}><shape common={{duration: 2, opacity: pulse(Doc.exp.time(), 2)}} geometry={{type: "circle", center: {x: 200 + Doc.exp.index() * 120, y: 540}, radius: 16}} paint={{style: "fill", source: {type: "solid", color: BRAND}}} /></repeat>
```

```tsx
<repeat id="chips" common={{start: 0, duration: 4}} stagger={0.3}>{[{id: "plan", text: "Plan", y: 300}, {id: "record", text: "Record", y: 500}].map((item) => (<Label {...item} />))}</repeat>
```

```tsx
{WORDS.map((word, index) => (<Label id={"word-" + index} common={{start: index * 2, duration: 3}} text={word} y={400} />))}
```

Constants and `.map` expand when saved; loops, `let` and imports are rejected. Add batches of
nodes to a big document by replacing `  </timeline>`.

Per-frame data, such as a tracker's output, plays as `Doc.samples({start, interval, timeDomain,
values})`: one value every `interval` seconds from `start`, interpolated linearly, holding the
first before and the last after. A corner pin is `common.transform.projective`: it warps the
`source` rectangle of the node's own space onto four `destination` corners, top-left, top-right,
bottom-right, then bottom-left, each `x` and `y` a number, `Doc.keys` or `Doc.samples`. To pin a
graphic to a tracked plane, give each of the 8 corner coordinates its own `Doc.samples` with the
same `start` and `interval`, generated from the track by a script, and put the graphic under a
`group` that carries the pin. `timeDomain: "timeline"` keeps the samples on the canvas clock
however the group is timed:

```tsx
export default (
  <timeline canvas={{width: 1920, height: 1080, frameRate: 24, duration: 0.125, colorSpace: "srgb", alphaMode: "premultiplied"}}>
    <group id="board" common={{start: 0, duration: 0.125, transform: {projective: {source: {x: 0, y: 0, width: 800, height: 450}, destination: [
      {x: Doc.samples({start: 0, interval: 1 / 24, timeDomain: "timeline", values: [612, 615, 619]}), y: Doc.samples({start: 0, interval: 1 / 24, timeDomain: "timeline", values: [300, 302, 305]})},
      {x: Doc.samples({start: 0, interval: 1 / 24, timeDomain: "timeline", values: [1390, 1394, 1399]}), y: Doc.samples({start: 0, interval: 1 / 24, timeDomain: "timeline", values: [280, 281, 283]})},
      {x: Doc.samples({start: 0, interval: 1 / 24, timeDomain: "timeline", values: [1420, 1425, 1431]}), y: Doc.samples({start: 0, interval: 1 / 24, timeDomain: "timeline", values: [760, 763, 767]})},
      {x: Doc.samples({start: 0, interval: 1 / 24, timeDomain: "timeline", values: [590, 593, 596]}), y: Doc.samples({start: 0, interval: 1 / 24, timeDomain: "timeline", values: [740, 742, 745]})}]}}}}>
      <shape id="screen" geometry={{type: "rect", rect: {x: 0, y: 0, width: 800, height: 450}}} paint={{style: "fill", source: {type: "solid", color: "#2f6fed"}}} />
    </group>
  </timeline>
);
```

## Key gotchas

- **Video sound:** `<media>` is silent unless you include `audio={{assetId: "…"}}`.
- **Audio loudness and ducking:** any sound node (`<audio>`, `<tone>`, `<media audio={{…}}>`,
  `<sequence>`, `<composition>`) takes `effects`, which run in the order they're written, before `gain` and `pan`.
  To raise quiet peaky voice without clipping, chain `compressor` (with `makeup`) then `limiter`
  (`ceiling: -1.5`). To duck music under speech, put a `compressor` with `key: {node: "<voice-id>"}`
  on the music track; `range: -12` makes it a fixed 12 dB drop and `lookahead: 0.3` starts it
  before the voice. An `audioLevel` expression in a sound's `gain`, `pan` or effects reads 0.
- **Sequence transitions:** children of `<sequence>` must start back to back with no gaps or
  overlaps. During a transition, the earlier clip plays past its window by the transition's
  `duration`, so its source file must have that much headroom (check `get_file`'s `duration`).
- **Image placement:** use `fit="contain"` and `align={{x: 0.5, y: 0.5}}` inside a `destination`
  box to center an image without cropping.

## Common validation errors

`jsx.unreadable` and `document.invalid` return all issues at once in `diagnostics` (`code`,
`message`, `hint`, `line`, `column`, `pointer`).

| Code | Fix |
| --- | --- |
| `timeline.node_out_of_range` | Shorten the node window or lengthen `canvas.duration`. |
| `timeline.empty_window` | Give the node a positive duration or remove it. |
| `timeline.overlapping_children` | Start each `<sequence>` child where the previous one ends. |
| `timeline.transition_without_adjacent_child` | Ensure a sibling starts where the transition's `after` child ends. |
| `asset.missing_or_wrong_kind` | Declare the asset `id` in the right collection (`media` vs `images` vs `fonts`). |
| `validation.node_id_separator` | Remove `/` from the node `id`. |
