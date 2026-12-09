# The Rendermate document format, for editing

`get_document` returns a document as JSX, and `create_document` and `edit_document` take it. The
comment at the top of every `get_document` result explains the notation. For the exact JSX
attributes, defaults and fields of any of the 23 node tags, 50 visual effects, 9 audio effects or
nested types, call `get_document_reference` (omit `name` for the full index, or pass a tag, effect,
category or type name). Full guides live at
[rendermate.com/docs/documents](https://rendermate.com/docs/documents).

## Looking up primitives

| Need | Call |
| --- | --- |
| Full index of every node, effect and common type | `get_document_reference` (no `name`) |
| One node tag's attributes and children | `get_document_reference` with `name: "media"`, `"text"`, `"shape"`, `"audio"`, `"sequence"`, `"repeat"`, `"camera"`, … |
| All 9 audio effects (loudness, limiting, ducking, EQ, reverb) | `get_document_reference` with `name: "audio_effects"` (or `"limiter"`, `"compressor"`, …) |
| All 50 visual effects (blur, glow, masks, color, keying, warps, 3D) | `get_document_reference` with `name: "effects"` (or `"blur"`, `"effect/paint"`, …) |
| Nested types and notation | `get_document_reference` with `name: "common"`, `"Transform"`, `"Paint"`, `"MediaAudio"`, `"Layer3d"`, `"notation"` |

## Structure and core rules

```jsx
export const assets = {
  media: [{id: "intro", source: {type: "uri", uri: "asset://launch/intro.mp4"}}],
  images: [{id: "logo", source: {type: "uri", uri: "asset://brand/logo.png"}}],
  fonts: [{id: "inter", family: "Inter", weight: 700, style: "normal", source: {type: "host", hostId: "font/inter"}}],
};

export default (
  <timeline
    schemaVersion={26}
    canvas={{width: 1920, height: 1080, frameRate: 30, duration: 10, colorSpace: "srgb", alphaMode: "premultiplied"}}
  >
    <fill id="background" common={{order: "a0"}} paint={{style: "fill", source: {type: "solid", color: "#10233f"}}} />
  </timeline>
);
```

- **Keep `schemaVersion`** at the value in the document you read.
- **Units:** times are seconds (or fractions like `1 / 30`), positions are pixels from top-left,
  colors are `"#rrggbb"` / `"#rrggbbaa"`, angles are `Doc.deg(45)` / `Doc.rad(…)`, frame rates are
  numbers or fractions (`30`, `30000 / 1001`).
- **Node IDs and `common`:** every node needs a unique `id` without `/`. `common.start` and
  `common.duration` are in seconds on the parent's clock and cannot exceed `canvas.duration`.
  `common.order` sets sibling paint order (`"a0"` under `"a1"`, `"a1V"` between `"a1"` and `"a2"`;
  `a` takes 1 digit, `b` 2, `c` 3). Omit `order` on `<audio>` nodes and `<sequence>` children.
- **Assets:** upload with `upload_asset` or import with `import_asset` first; `uri` is always
  `asset://…`, never an HTTP or `data:` URL (`document.media_not_asset`). Video and audio go in
  `media`; stills go in `images`; fonts go in `fonts` (built-in variable fonts use
  `source: {type: "host", hostId: "font/…"}`; see `edit_document` for all 20 IDs). Each version pins
  the asset content at commit time.
- **Animation and reuse:** keyframe any animatable number or color with
  `Doc.keys([seconds, value, easing?], …)` timed from the node's start. Use `const` declarations,
  named/function curves, `<Composition>` components, `<repeat count={…} stagger={…}>`, and `.map`
  to avoid duplicating nodes; constants and `.map` expand when saved, so copy `old_text` from a
  fresh `get_document`. Loops, `let` and imports are rejected.

## Key gotchas

- **Video sound:** `<media>` is silent unless you include `audio={{assetId: "…"}}`.
- **Audio loudness and ducking:** any sound node (`<audio>`, `<tone>`, `<media audio={{…}}>`,
  `<sequence>`, `<composition>`) takes `effects` running in `order` before `gain` and `pan`.
  To raise quiet peaky voice without clipping, chain `compressor` (with `makeup`) then `limiter`
  (`ceiling: -1.5`). To duck music under speech, put a `compressor` with `key: {node: "<voice-id>"}`
  on the music track.
- **Sequence transitions:** children of `<sequence>` must start back to back with no gaps or
  overlaps. During a transition, the earlier clip plays past its window by the transition's
  `duration`, so its source file must have that much headroom (check `get_asset`'s `duration`).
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
