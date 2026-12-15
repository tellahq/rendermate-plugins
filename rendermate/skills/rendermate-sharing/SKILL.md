---
name: rendermate-sharing
description: Covers previewing, sharing, embedding and exporting Rendermate videos, with create_preview, create_link, list_links, get_link, update_link, get_link_playback, revoke_link, set_alias, update_file, create_export, get_export, list_exports, cancel_export, create_transcode, get_transcode and cancel_transcode. Use when you make or edit a video the user should watch, or when the user wants a link to send, an embed for a website, a review copy for a client, an MP4 or M4A file, an HLS stream for their own player, or to update, expire or take down something already shared.
---

# Sharing and exporting Rendermate videos

Any renderable file in a workspace — `.rmate` compositions, Blender (`.blend`), HyperFrames
(`.html`), Remotion entry points, and video/audio files — can be previewed, shared as a streaming
link, or exported. Pick by what the user needs:

| The user wants | Use | What they get |
| --- | --- | --- |
| To watch a file now, while you keep editing | `create_preview` | A preview page (dedicated viewer for each engine) that works for 12 hours |
| A link to send someone, or an embed | `create_link` | A page, an embed and a 6-second-segment HLS stream, until revoked or expired |
| To play it in their own player | `create_link`, then `get_link_playback` | A signed HLS playlist URL that expires |
| A file to download, save in the workspace, or import into `.rmate` | `create_export`, then `get_export` | An MP4, M4A, or (for projects) WebM with alpha + sound (`save_as` stores it in the workspace) |

For Blender, HyperFrames, and Remotion projects, pass `scene`/`frames` (Blender), `arguments`
(HyperFrames/Remotion), or `composition` (Remotion). Unchanged project files reuse the engine's
content-addressed cache at no render cost. To use a project inside a `.rmate` file, export
it with `format: "webm"` and `save_as` outside the project folder (e.g. `renders/hero.webm`), then
import that `.webm` in `.rmate`. A project's folder includes every folder below it: a `.blend` at
`hero/scene.blend` can't save to `hero/renders/…`, and one at the top of a folder that holds other
scenes' folders reads all of them, so keep each scene in a folder of its own.

While you make or edit a video, the preview is the default: `upload_file` and
`edit_file` return a preview link of the version they saved, and you give the user the newest
one without being asked. Export only when the user asks for a file to download, upload elsewhere or send as a
file, and make a link only when they want one to share or embed. A request to make, finish,
polish, show or send over a video asks for a preview.

In clients that show MCP Apps, these tools and `upload_file` also show the user a card in the
chat; `edit_file` doesn't, so to play an edited version in the chat, call `create_preview` with its
`version`. Still give the
user the URL.

`create_preview`, `create_link` and `create_export` take `path` (the file's path or ID) and either a `version`
(a number) or an `alias` (such as `latest`, the default), never both. The other link tools take the
link's ID, `lnk_…`, as `id`.

## Fixed version or following an alias

Only files with versions, `.rmate` files and Blender `.blend` scenes, take a `version` or `alias`.
A link or preview of a HyperFrames or Remotion project, a video or a sound file always plays the
file as it is now. For a file with versions, decide whether the preview or link plays a fixed
version or follows an alias:

- **A version** never changes: the link plays exactly that cut forever. Use it for a record of
  what was approved, or when the user says "send this version".
- **An alias** follows: the link plays whatever the alias points at now. `latest` moves with
  every edit, so a link on `latest` shows unfinished work as soon as you commit it.

For a video shared outside the user's organization, point the link at a named alias such as
`published` or `client-review` and move that alias with `set_alias` when a new cut is ready.
Everyone with the link sees the new cut, and the link itself never changes. Call `set_alias`
before `create_link`. A link can't follow an alias that doesn't exist yet: `create_link` returns
`alias.not_found`. If you can't call `set_alias`, offer a link fixed to the approved version
instead, and a new link for each later approval. Before you send a client an existing link that
follows `latest`, say that it shows every edit as soon as anyone commits it. A link that follows an
alias, or plays a file without versions, shows each edit, so an edit needs no new link. You can't
change what a link plays. To play something else, move its alias or make a new link.

## Previews

`create_preview` with `path` (and `version` or `alias`) returns a `url` on rendermate.com
that plays the file live in the browser (a `.rmate` file, a Blender, HyperFrames or Remotion project, or a media file), and `expires_at`, 12 hours later. A project's preview renders nothing on Rendermate's side, so it costs no render; only an export or a link's playback renders it. A preview of an alias updates as
the alias moves, so the user can watch your edits as you commit them. A preview shows up in no
list. For anything that must last, make a link.

A preview plays videos larger than 720p as smaller copies sized to how large they're shown, which
Rendermate makes itself, so 4K recordings play smoothly. Exports, frames and filmstrips use the
originals at full quality. Don't make smaller copies of videos for a preview yourself, and don't
swap a lower-resolution copy into the `.rmate` file: it would lower the export's quality too.

## Transcodes

When the user wants a smaller, trimmed or re-encoded copy of a video file itself, such as a 720p
copy of a 4K recording, or a file that seeks slowly or doesn't play in browsers, call
`create_transcode` with its `path` and any of `resolution`, `fps`, `start`, `end` and `audio`, then
`get_transcode` until its `status`, and its `file`'s, are `succeeded`. It saves an H.264 MP4 next to the
video, such as `recordings/camera (720p).mp4`, or at `save_as`, and costs what an export of the
same length costs. A video's file info lists its `warnings` (`video.keyframes_far_apart`,
`video.not_playable_in_browsers`, `video.high_bitrate`, `video.very_large`); when it has one, tell
the user and offer a transcode, but don't start one unasked. Saving a new version over the video itself needs `overwrite: true` (earlier versions stay in its history), and `.rmate` versions saved
after that use the new file, so only do that when the user asks.

## Links

1. `create_link` with `path`, the target, and optionally `name` (such as "For Acme's
   review"), `description`, `autoplay`, `controls`, `expires_at` (RFC 3339) and `password`.
   Without `expires_at`, the link doesn't expire. When someone pastes the link into Slack, X or
   iMessage, the unfurl shows the link's name and description, or the file's when the link
   has none. Set the file's description with `update_file`. A link with a password unfurls without
   either.
2. Give the user `url`, the link's page, to send, or `embed_url` to put in an iframe on their site:
   `<iframe src="<embed_url>" allow="autoplay; fullscreen" allowfullscreen></iframe>`.
3. `list_links` returns a file's links, newest first, with what each plays (`version` or `alias`),
   its `url` and `embed_url`, and `revoked_at` on revoked ones. `get_link` returns one. Neither says
   which version an alias plays now: `get_link_playback`'s `version` does (1 for a file without
   versions). While that version is still rendering, `get_link_playback` returns
   `link.preparing`, naming the version: call it again in a few seconds.
4. `update_link` changes `name`, `description`, `autoplay`, `controls`, `expires_at` or
   `password`. Pass `null` to remove any of them except `autoplay` and `controls`. It can't change
   what the link plays.
5. `revoke_link` stops the page, embed and HLS stream for everyone, for good. Confirm with the
   user first. To pause sharing for a while, set `expires_at` instead.

When someone watches through a link, the organization pays for rendering each part the
first time and for serving the video. Don't open or test-play links on the user's behalf.

`get_link_playback` returns a signed HLS (`.m3u8`) `playlist_url` for the user's own player,
such as hls.js or a native player, with a `poster_url` image and a `storyboard_url` of thumbnails
for scrubbing. The URL expires, so the user's app should fetch a fresh one each time it plays
instead of storing it.

## Exports

1. `create_export` with `path` and the target. Rendermate makes an MP4, or with
   `format: "m4a"` the sound alone as an M4A. Rendermate always exports a version that has only
   sound as an M4A. The tool returns the export, `running`, or `succeeded` when an identical
   export already finished.
2. `get_export` with its `id` until `status` is `succeeded`, then give the user `download_url` and
   `file_name`. With `save_as`, it's `succeeded` once the file is stored too. On `failed`,
   its `error` says why. On each call, Rendermate waits up to 45 seconds
   for the export to finish, so call again right away without pausing. A long video takes a while
   to render. If it's still running after a few minutes, tell the user, give the export's `id` and offer to
   check later.
3. The download URL expires in about a day. For a fresh one later, call `get_export` again.
   Lost the export's `id`? `list_exports` lists the workspace's exports, newest first.

If you export the same version again, the organization doesn't pay to render it again.
`cancel_export` stops an export that's still rendering. The organization still pays for the
segments Rendermate already rendered or was rendering, but not again if you export the same
version later.

## What to give the user

- Links: the link's `url`, and the `embed_url` when the user mentioned a website. Say which
  version or alias it plays.
- Exports: the `download_url` and that it expires in about a day.
- Previews: the `url` and that it works for 12 hours.
- Never give out a signed URL (download, playback, frame) as a permanent link.
