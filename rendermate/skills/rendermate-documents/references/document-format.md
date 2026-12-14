# The Rendermate document format, for editing

`get_file` returns a `.rmate` composition as typed TSX, and `upload_file` and `edit_file` accept
typed TSX and type-check it in-process against `rmate.d.ts` (including typed workspace `.rmate`
imports) before saving. For the exact TypeScript `.d.ts` declarations of any of the 23 node tags, 50 visual effects, 9 audio
effects, `Doc.*` / `Doc.exp.*` helpers or nested types (with direct helper types inlined), call
`get_rmate_reference` (omit `name` for the full index, or pass a tag, effect, category or type
name). Full guides live at
[rendermate.com/docs/documents](https://rendermate.com/docs/documents).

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
    schemaVersion={29}
    canvas={{width: 3840, height: 2160, frameRate: 30, duration: 10, colorSpace: "srgb", alphaMode: "premultiplied"}}
  >
    <fill id="background" paint={{style: "fill", source: {type: "solid", color: "#10233f"}}} />
  </timeline>
);
```

- **Keep `schemaVersion`** at the value in the document you read. A new document writes
  `schemaVersion={29}` and sets every `canvas` field, even when it only has sound, where width and
  height draw nothing.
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
- **Paint order:** siblings draw in the order they're written, so a later node draws over an
  earlier one. To bring a node forward, move its element. Write no `common.order`. Older documents
  give every node an `order` key (`"a0"` under `"a1"`, `"a1V"` between `"a1"` and `"a2"`), and
  siblings have keys all or none (`validation.partial_order`): in one of those, give a node you add
  a key too.
- **Files, fonts and shaders:** upload with `upload_file` or import with `import_file` first, then
  import each file by its workspace path under a lowercase name its nodes use as the asset `id`
  (`import intro from "launch/intro.mp4";`, then `assetId="intro"`, or `fontId: "inter"` in a text
  style). The extension tells the kind. Where it doesn't, say it with `with {type: "…"}`: one of
  `media`, `image`, `svg`, `lottie`, `model`, `font`, `lut`, `sksl` or `wgsl`, such as
  `import confetti from "fx/confetti.json" with {type: "lottie"};`. Images also accept
  `colorSpace`, LUTs accept `dimension`, and fonts give
  `with {family: "Inter", weight: "700", style: "normal"}`. Built-in variable fonts import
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
  title="Michiel" />`. An argument's default sets its kind: a number, a text, a boolean or a list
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

Built-in variable fonts need no upload; import `"host://font/<slug>"` with `family`, `weight` and
`style`:
font/archivo (Archivo), font/barlow (Barlow), font/caveat (Caveat), font/dm-sans (DM Sans),
font/figtree (Figtree), font/inter (Inter), font/lora (Lora), font/merriweather (Merriweather),
font/montserrat (Montserrat), font/nunito-sans (Nunito Sans), font/open-sans (Open Sans),
font/oswald (Oswald), font/playfair-display (Playfair Display), font/poppins (Poppins),
font/raleway (Raleway), font/roboto (Roboto), font/roboto-flex (Roboto Flex),
font/roboto-mono (Roboto Mono), font/source-sans-3 (Source Sans 3),
font/space-grotesk (Space Grotesk).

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

A video or image. A video is silent without `audio`:

```tsx
<media id="clip" common={{start: 0, duration: 4}} assetId="intro" destination={{x: 0, y: 0, width: 3840, height: 2160}} fit="cover" sampling={{filter: "linear", mipmap: "linear"}} sourceIn={1} audio={{assetId: "intro"}} />
```

A group, whose children's times are on the same clock as the group's, not counted from its
`start`, so this circle shows from 1 to 3 seconds:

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

## Animation and reuse

Animate any number or color with `Doc.keys([seconds, value, easing?], …)`, timed from the node's
start, with strictly increasing times. The easings are `linear`, `hold`, and `easeIn`, `easeOut`
or `easeInOut` followed by `Sine`, `Quad`, `Cubic`, `Expo` or `Back`. Expressions use standard JS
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

## Key gotchas

- **Video sound:** `<media>` is silent unless you include `audio={{assetId: "…"}}`.
- **Audio loudness and ducking:** any sound node (`<audio>`, `<tone>`, `<media audio={{…}}>`,
  `<sequence>`, `<composition>`) takes `effects`, which run in the order they're written, before `gain` and `pan`.
  To raise quiet peaky voice without clipping, chain `compressor` (with `makeup`) then `limiter`
  (`ceiling: -1.5`). To duck music under speech, put a `compressor` with `key: {node: "<voice-id>"}`
  on the music track.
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
