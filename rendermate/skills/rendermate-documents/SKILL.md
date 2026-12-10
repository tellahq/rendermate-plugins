---
name: rendermate-documents
description: Covers making and editing videos in Rendermate as documents (versioned video edits written as JSX that work like git), with create_document, get_document, edit_document, update_document, list_documents, list_versions, fork_document, set_alias, get_frame, get_filmstrip and delete_document. Use when the user wants to create a video, cut, trim, reorder or arrange clips, add titles, images, music or transitions, change an existing Rendermate video, try a variant, roll back, or check what a version looks like.
---

# Editing video as Rendermate documents

A document is a video edit, written as JSX: one `<timeline>` element whose children are the
nodes (clips, images, text, shapes, sound), each an element whose tag is its type. You make every
change as a **commit**, which makes a new numbered version with a message. Every version stays
until someone deletes the document. You can read, preview, share or fork any of them.

Before writing or changing a document, read
[the document format reference](references/document-format.md). The JSX `get_document` returns starts with a comment that explains the notation, and
[the document format](https://rendermate.com/docs/documents) has the rest.

## The edit loop

1. **Get the files in as assets.** Every file a document shows or plays must be an asset first
   (see the `rendermate-assets` skill). A document imports it by its name,
   `import intro from "launch/intro.mp4";`, which it stores as `asset://<name>`. A document can
   import another document, a `.rmate` file, as a component with arguments: see the format
   reference's Templates.
2. **Read before you write.** Find an existing video's `document_id` with `list_documents`, then
   call `get_document` (`latest` by default). It returns the `jsx` and
   its `version`: that version is the `base_version` of your next edit, and your edits replace text in
   that JSX.
3. **Make one coherent change** with `edit_document`:
   - `document_id` and `base_version` (the version you read)
   - `message` (required): why you're making the change, in one line, such as `Shorten the intro to 4 seconds`
   - the change, one of:
     - `edits`: a list of `{"old_text", "new_text"}` replacements in the JSX you read, which
       Rendermate applies in order. Prefer this. Each `old_text` must appear exactly once in the
       JSX as it stands after the edits before it. To make it unique, include the node's `id="…"`
       or the lines around it.
     - `jsx`: the whole edited document, for large rewrites. Keep the `id` of every node you keep.
4. **Look at the result.** Call `get_frame` at a moment the change affects (in seconds) and look
   at the image. To check motion, such as an entrance or a transition, call `get_filmstrip`,
   which shows many moments in one image. Check one or two frames, not every second.
5. **Repeat** from step 2 for the next change, using the version `edit_document` returned.

To start a new video, call `create_document` with a `name`, the document's file among the
workspace's assets, ending in `.rmate` (such as `launch/Q3 update.rmate`; no other asset may have
it), a one- or two-sentence `description`
of at most 300 characters (Slack, X and iMessage show it when someone shares a link to the
document) and, when you have it, the whole
document as `jsx`. Write a new document out whole, without `Doc.cut` or `Doc.more`. Without
`jsx`, the document starts empty: 10 seconds of 1920×1080 at 30 fps. Read it, then fill it in
with an edit. Later, you can change the name or description with `update_document`. Changing them
doesn't make a new version; a new name moves the document's `.rmate` file.

### An example edit

```json
{
  "document_id": "doc_…",
  "base_version": 3,
  "message": "Retitle to Launch night and show it for 4 seconds",
  "edits": [
    {"old_text": "id=\"title\"\n      common={{start: 0, duration: 3,",
     "new_text": "id=\"title\"\n      common={{start: 0, duration: 4,"},
    {"old_text": "text: \"Launch week\"", "new_text": "text: \"Launch night\""}
  ]
}
```

Copy `old_text` from the JSX you read. Only two things may differ from the JSX: the spaces and
line breaks between tokens, and a comma before a closing `}`, `]` or `)`. Keep each object's
fields in the order `get_document` printed them, and keep the quotes as they are. Short text like
`duration: 3` occurs in many nodes, so anchor it on the node's `id`. The video's length is in
`canvas={{…duration: 10…}}`, which has no `id`. Anchor it on its own line inside `canvas`.

When you lengthen or shorten the video, check the nodes that should change with it. If a node
should last the whole video, move its `common.duration` too. If an animation should run across the
whole video, move its last keyframe's time.

## When an edit fails

| Code | Meaning | What to do |
| --- | --- | --- |
| `version.conflict` | Someone committed after your `base_version`. `newest_version` says which is newest. | Call `get_document` again, redo your change on what's there now and commit on the new version. Never resend the old edits unchanged, because they may undo the changes in the other commit. |
| `jsx.edit.unmatched` | An `old_text` isn't in the JSX, or is there more than once, after the edits before it. The message gives the lines it's on, or quotes the nearest match and says how it differs. | Change `old_text` to what the quoted lines have, or include the node's `id="…"` or more surrounding lines. If the document may have changed, read it again. |
| `jsx.unreadable` | Rendermate can't read the JSX. The message shows every problem with its line and column, and `diagnostics` lists them, each with a `code`, `line`, `column`, `node_id` and `hint`. | Fix every one before sending again: write what each `hint` says at its line. For `edits`, the lines are those of the JSX after your edits, and `edit` says where in your `new_text`. |
| `jsx.cut` | A `Doc.cut` or `...Doc.more` isn't where `get_document` printed it | Leave those where they are, or write the whole string or array in their place. |
| `expression.too_large` | Your edit's expressions, such as `.map` calls and constants, expand into more than 8 MB of JSX | Write fewer expressions in one edit, or share a repeated part as a curve. |
| `document.invalid` | Rendermate can read the JSX, but it breaks a rule of the document format. `diagnostics` lists each problem with its `code`, `message`, `hint` and location (`line` and `column` in the JSX, `node_id`, `asset_id` or a `pointer`). | Fix each named node or asset as its `hint` says. Change nothing else. The format reference lists the common codes. |
| `document.media_not_asset`, `document.asset_not_found` | A source isn't `asset://<name>`, or no asset has that name | Import or upload the file as an asset (see `rendermate-assets`), or fix the name. |
| `document.contended` | Too many edits reached the document at once, and Rendermate saved none of yours | Send the same request again. |

## Versions, aliases and forks

- `list_versions` returns the history, newest first: number, author, message and time. Use it to
  find the version to go back to.
- **Roll back** by reading the old version (`get_document` with `version`) and committing its
  `jsx` whole on top of the newest version, with a message such as `Back to v4`.
- **Aliases** name a version: `set_alias` with `alias` (such as `approved` or `client-review`) and
  `version`. `latest` is built in and always the newest. Links that follow an alias play whatever
  it points at, so when you move `approved`, every link that follows it plays the new version (see
  `rendermate-sharing`).
- **Forks**: `fork_document` copies a version into a new document with its own history, for a
  variant (a vertical cut, a shorter version) or a new video from a template. The original doesn't
  change.

## Checking your work

- `get_frame` takes `document_id`, `time` in seconds, and optionally `version` or `alias`,
  `width`/`height` and `format`. It returns the image, which you can look at, and a signed `url`.
  To use the frame in a document, save it with `import_asset` from that `url`.
- The organization pays credits the first time you render a frame. Rendering the same frame of
  the same version again is free.
- `get_filmstrip` returns many moments of a version in one image: 16 spread over the whole
  version by default, or the moments from `start` to `end` every `interval` seconds, at most 24.
  The organization pays for it as one render, by how long the render takes. For small text or
  detail, look at one moment with `get_frame`.
- Look for what the user cares about: is the right clip on screen, is the text readable and
  inside the frame, does the cut land where they asked.
- Once the first version is ready, and after each edit they should see, give the user the preview
  link `create_document` or `edit_document` returned (see `rendermate-sharing`) without being
  asked. It plays that version, with its timing and sound. Export only when they ask for a file.
- If `get_frame` or `get_filmstrip` returns `frame.rendering`, the render is still going. Call it
  again right away with the same arguments. The organization pays for the render once.
- If `get_frame` fails, say so and don't describe a result you haven't seen. Offer a preview
  instead, and try the frame again later rather than at many other moments.

## Good habits

- One commit per meaningful change, with a message a person would understand in the history.
- Write times in the JSX in seconds, as the user says them.
- When the user's request is ambiguous (which clip, how long, where on screen), ask before you
  commit, or make the change and show a frame so they can correct it.
- `delete_document` removes every version, alias and link, and its links stop playing. Confirm
  first, and prefer leaving old documents alone.
