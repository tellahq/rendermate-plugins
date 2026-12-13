---
name: rendermate-documents
description: Covers making and editing `.rmate` video compositions and versioned text files in Rendermate (written as JSX for `.rmate`, versioned like git), with upload_file, get_file, edit_file, update_file, list_files, list_versions, fork_file, set_alias, get_rmate_reference, inspect_file, get_frame, get_filmstrip, get_file_frames, create_export and delete_file. Use when the user wants to make or create a video of any kind, such as a launch video, promo, ad or explainer, even with no media yet, cut, trim, reorder or arrange clips, add titles, images, music or transitions, change an existing Rendermate video or text file, try a variant, roll back, or check what a version looks like, or build or change a Blender `.blend` scene with Python.
---

# Editing `.rmate` videos and versioned text files

A `.rmate` file is a versioned video composition written as JSX: one `<timeline>` element whose
children are the nodes (clips, images, text, shapes, sound), each an element whose tag is its type.
Every other UTF-8 text file in a workspace (JSON, TypeScript, Markdown, etc.) is versioned the same
way. Each change is a **commit**, which makes a new numbered version (`1, 2, 3, …`) with a message.
Every version stays until someone deletes the file. You can read, preview, share or fork any of them.

To make a video, write a `.rmate` file, even when the workspace has no media: text, shapes,
gradients, fonts and animation make a whole video on their own, and the user's clips, images and
music go in as they arrive. Generate footage with a video model (the `rendermate-generation` skill)
only when the user asks for a generated shot, then place the clip in the `.rmate` file. When
generated shots would help, make the video first and offer them.

Before writing or changing a `.rmate` file, read
[the document format reference](references/document-format.md), and call `get_rmate_reference`
whenever you need the exact TypeScript `.d.ts` props for a node tag, visual effect, audio effect,
shader or nested type (`name: "types"` or `https://api.rendermate.com/rmate.d.ts` returns the full
`rmate.d.ts` for local `tsc --noEmit`). [The document format](https://rendermate.com/docs/documents)
has the rest.

## The edit loop

1. **Get the media files in.** Every file a `.rmate` composition shows or plays must be in the
   workspace first (see the `rendermate-files` skill). A `.rmate` file imports it by its path,
   `import intro from "launch/intro.mp4";`, and imports built-in fonts from `"host://font/<slug>"`.
   A `.rmate` file can import another `.rmate` file as a component with arguments: see the format
   reference's Templates. A Blender, Remotion or HyperFrames project the user already has renders
   directly: upload its files to a folder and preview, link or export its main file (see the
   `rendermate-sharing` skill and https://rendermate.com/docs/projects). To use one inside a
   `.rmate` file with transparency and sound, export it to a workspace `.webm` file first (outside
   the project folder, such as `renders/….webm`), then import that video in `.rmate`. Use it when
   the user has one; don't rebuild it unless they ask.
2. **Read before you write.** Find an existing video's path with `list_files`, then
   call `get_file` with it as `path` (`latest` by default). It returns a window of numbered lines
   (each after its number and a tab) with a header showing the version and line range: when more
   lines follow, call it again with `offset` set to the next line. Your edits replace text of those
   lines, without their numbers.
3. **Make one coherent change** with `edit_file`:
   - `path` (such as `launch/Q3 update.rmate`) or the file's ID (`fil_…` / `doc_…`), as `get_file` takes it
   - `message`: why you're making the change, in one line, such as `Shorten the intro to 4 seconds`
   - the change, one of:
     - `edits`: a list of `{"old_text", "new_text"}` replacements in the text you read, which
       Rendermate applies in order to the newest version. Prefer this. Each `old_text` must appear
       exactly once in the text as it stands after the edits before it. To make it unique, include
       the node's `id="…"` or the lines around it.
     - `content`: the whole edited text, for large rewrites, with `base_version`, the version you
       read. Keep the `id` of every node you keep.
4. **Check, then look at the result.** Call `inspect_file` on the new version: it finds cut-off
   or overlapping text, blank frames, missing fonts, 3D objects out of frame and sound problems
   without rendering, and is free. Fix what it finds, then call `get_frame` at a moment the change
   affects (in seconds) and look at the image. To check motion, such as an entrance or a transition, call `get_filmstrip`,
   which shows many moments in one image. Check one or two frames, not every second.
5. **Repeat** from step 2 for the next change.

To start a new video, call `upload_file` with a `path` ending in `.rmate` (such as
`launch/Q3 update.rmate`; no other file may have it), an optional one- or two-sentence `description`
of at most 300 characters (Slack, X and iMessage show it when someone shares a link to the video)
and, when you have it, the whole composition as `content`. Without `content`, the composition starts
empty: 10 seconds of 3840×2160 (4K) at 30 fps. Read it, then fill it in with an edit, setting the
canvas to another shape first if the video needs one, such as 2160×3840 for vertical video. Later,
you can change the description or path with `update_file` (without making a new version).

### An example edit

```json
{
  "path": "launch/Q3 update.rmate",
  "message": "Retitle to Launch night and show it for 4 seconds",
  "edits": [
    {"old_text": "id=\"title\"\n      common={{start: 0, duration: 3,",
     "new_text": "id=\"title\"\n      common={{start: 0, duration: 4,"},
    {"old_text": "text: \"Launch week\"", "new_text": "text: \"Launch night\""}
  ]
}
```

Copy `old_text` from the JSX you read. For `.rmate` files, only two things may differ from the JSX:
the spaces and line breaks between tokens, and a comma before a closing `}`, `]` or `)`. Keep each
object's fields in the order `get_file` printed them, and keep the quotes as they are. Short text
like `duration: 3` occurs in many nodes, so anchor it on the node's `id`. The video's length is in
`canvas={{…duration: 10…}}`, which has no `id`. Anchor it on its own line inside `canvas`.

When you lengthen or shorten the video, check the nodes that should change with it. If a node
should last the whole video, move its `common.duration` too. If an animation should run across the
whole video, move its last keyframe's time.

## When an edit fails

| Code | Meaning | What to do |
| --- | --- | --- |
| `file.version_conflict` | Someone committed after your `base_version`. `newest_version` says which is newest. | Call `get_file` again, redo your change on what's there now and commit on the new version. Never resend the old edits unchanged, because they may undo the changes in the other commit. |
| `jsx.edit.unmatched`, `file.edit_unmatched`, `file.edit_ambiguous` | An `old_text` isn't in the text, or is there more than once, after the edits before it. The message gives the lines it's on, or quotes the nearest match and says how it differs. | Change `old_text` to what the quoted lines have, or include the node's `id="…"` or more surrounding lines. If the file may have changed, read it again. |
| `jsx.unreadable` | Rendermate can't read the JSX. The message shows every problem with its line and column, and `diagnostics` lists them, each with a `code`, `line`, `column`, `node_id` and `hint`. | Fix every one before sending again: write what each `hint` says at its line. For `edits`, the lines are those of the JSX after your edits, and `edit` says where in your `new_text`. |
| `expression.too_large` | Your edit's expressions, such as `.map` calls and constants, expand into more than 8 MB of JSX | Write fewer expressions in one edit, or share a repeated part as a curve. |
| `document.invalid` | Rendermate can't validate the `.rmate` composition. `diagnostics` lists each problem with its `code`, `message`, `hint` and location (`line` and `column` in the JSX, `node_id`, `asset_id` or a `pointer`). | Fix each named node or asset as its `hint` says. Change nothing else. The format reference lists the common codes. |
| `file.media_not_file`, `file.media_not_found` | A source isn't a workspace file, or no file has that path | Import or upload the file (see `rendermate-files`), or fix the path. |
| `file.project_import` | The `.rmate` file imported a Blender, HyperFrames or Remotion project directly | Render it to a workspace `.webm` file first (see `rendermate-sharing`, `format: "webm"`, `save_as: "renders/….webm"`), then import that `.webm` file in `.rmate`. |
| `file.composition_rendering` | A project render is still running | Retry in a minute. |
| `file.composition_failed` | A Blender, Remotion or HyperFrames project didn't build or render; the message says why | Fix the project's files, then retry. |
| `file.remotion_license_required` | Nobody in the organization has confirmed Remotion's licence yet | Ask an organization admin to confirm it under **Remotion licence** in the dashboard's organization settings, then retry. |
| `file.contended` | Too many edits reached the file at once, and Rendermate saved none of yours | Send the same request again. |

## Building and editing a Blender scene

Where Blender editing is on for the organization, an agent builds and changes a `.blend` with
Python instead of text, in a Blender that keeps the scene open between calls, and never runs
Blender itself:

1. **Create or change it with `edit_file` and `code`.** Keep the file in a folder of its own,
   such as `hero/scene.blend`: an export renders a `.blend` from its folder. The code runs with
   `bpy`, `D` (`bpy.data`) and `C` (`bpy.context`); set `result` to return a JSON value, and what
   it prints comes back too. A script that runs to its end saves the scene as the file's newest
   version (`list_versions` lists them). One that fails changes nothing and returns its line and
   traceback: fix that line and send it again. A new path starts from an empty scene, so add a
   camera (set `scene.camera`) and a light before you render. Make several changes per script.
2. **Check it with `inspect_file`.** It returns `scene`: each object's transform, materials and
   modifiers, and its `framing` in the camera's view (`pixels` as `[left, top, right, bottom]` at
   the scene's resolution, `in_frame`, `cropped`), and the simulations that aren't baked
   (`unbaked`). Aim the camera and place objects with it before rendering.
3. **Look with `get_frame` and `quality`.** `draft` (Workbench at half size, no subdivision, under
   a second) shows layout; `preview` (the scene's engine at half size with few samples, about a
   second) shows materials and light. Draft drops subdivision, so check rounded shapes in preview.
   `final` renders exactly as the export will, which takes seconds to minutes with the scene's
   samples: use it once before exporting. `time` counts seconds from the scene's first frame.
4. **Export it when it's done** with `create_export` on the `.blend` (see `rendermate-sharing`),
   which renders every frame at final quality. Bake simulations first: an export refuses unbaked
   ones.

Animate with keyframes (`obj.keyframe_insert("location", frame=24)`), and set
`scene.frame_start`, `scene.frame_end` and `scene.render.fps`. Calls within 5 minutes of each
other use the open scene; after that, the next call opens it again, which takes a few seconds for
a big file. Each call costs the GPU time Blender spends on it.

## Versions, aliases and forks

- `list_versions` returns the history, newest first: number, author, message and time. Use it to
  find the version to go back to.
- **Roll back** by reading the old version (`get_file` with `version`) and committing its
  `content` whole on top of the newest version, with a message such as `Back to v4`.
- **Aliases** name a version: `set_alias` with `path`, `alias` (such as `approved` or `client-review`)
  and `version`. `latest` is built in and always the newest. Links that follow an alias play whatever
  it points at, so when you move `approved`, every link that follows it plays the new version (see
  `rendermate-sharing`).
- **Forks**: `fork_file` copies versions `1..=N` into a new file with its own history, for a
  variant (a vertical cut, a shorter version) or a new video from a template. The original doesn't
  change.

## Checking your work

- Call `inspect_file` after each edit, before rendering anything. It's free and renders nothing.
  Each finding has a `kind` (such as text.clipped, text.overlap, frame.empty, font.fallback,
  scene3d.off_frame, audio.past_end or audio.overlap; limit.echo and the like for limits), the
  node's `path`, when it holds and is worst (`worst_at`), and `source`: the file, version and
  `lines` of the JSX `get_file` shows, an imported `.rmate` file's when the node is written there.
  Fix the lines it points to. `next` is the `get_frame` call that shows it with `outline: true`,
  which draws each node's box and path over the frame, the finding's in red.
- By default `inspect_file` checks every 0.25 seconds and each node's first and last frame. Pass
  `time` for one moment, which also lists every node drawn then, back to front, with its box, or
  `start`, `end` and `interval` for a stretch, and `node` for one node and those under it. Add
  `audio.loudness` to `checks` to measure the mixed sound. Pass `content` to check JSX you haven't
  saved. If it returns `status` `pending`, call it again right away with the same arguments.
- `upload_file` and `edit_file` list `warnings` for an `.rmate` file: what the renderer draws
  with less of than the file asks for, such as a capped blur or echo. Change the file if the
  difference matters to the user.
- Pick the frame tool by what you're looking at: `get_file_frames` for an uploaded video file
  (such as a clip before you edit it), `get_frame` for one moment of an `.rmate` file,
  `get_filmstrip` for many moments or motion of an `.rmate` file, and a preview (see
  `rendermate-sharing`) for the user to watch. `get_frame` and `get_filmstrip` render; don't wrap a video file in a `.rmate`
  file just to see it.
- `get_frame` takes `path`, `time` in seconds, and optionally `version` or `alias`,
  `width`/`height` and `format`. It returns the image, which you can look at, and a signed `url`.
  To use the frame as media, in a composition or as a model's input, pass `save_as` with a path
  such as `stills/intro.png` to also save it as a workspace file. `get_file_frames` takes
  `save_as` too, for a still of a video file.
- The organization pays credits the first time you render a frame. Rendering the same frame of
  the same version again is free.
- `get_filmstrip` returns many moments of a version in one image: 16 spread over the whole
  version by default, or the moments from `start` to `end` every `interval` seconds, at most 24.
  The organization pays for it as one render, by how long the render takes. For small text or
  detail, look at one moment with `get_frame`.
- Look for what the user cares about: is the right clip on screen, is the text readable and
  inside the frame, does the cut land where they asked.
- Once the first version is ready, and after each edit they should see, give the user the preview
  link `upload_file` or `edit_file` returned (see `rendermate-sharing`) without being
  asked. It plays that version, with its timing and sound. Export only when they ask for a file.
- If `get_frame` or `get_filmstrip` returns `frame.rendering`, or `get_file_frames` returns
  `status` `pending`, it isn't ready yet. Call it again right away with the same arguments. The
  organization pays once.
- If `get_frame` fails, say so and don't describe a result you haven't seen. Offer a preview
  instead, and try the frame again later rather than at many other moments.

## Good habits

- One commit per meaningful change, with a message a person would understand in the history.
- Write times in the JSX in seconds, as the user says them.
- When the user's request is ambiguous (which clip, how long, where on screen), ask before you
  commit, or make the change and show a frame so they can correct it.
- `delete_file` on a `.rmate` file removes every version, alias and link, and its links stop playing.
  Confirm first, and prefer leaving old files alone.
