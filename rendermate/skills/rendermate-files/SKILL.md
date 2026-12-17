---
name: rendermate-files
description: Covers getting files into a Rendermate workspace and managing them, with request_files, request_recording, choose_files, import_file, get_import, search_connected_files, upload_file, sync_files, create_upload_token, search_files, list_files, get_file, update_file, move_file and delete_file, plus get_file_frames to see a video file, and get_frame and get_file_frames where they save frames as files, and the `rendermate` CLI, whose workspace you check against get_account. Use when the user wants to upload, import, record, host, store, find, pick, download, rename, organize or delete video, audio, image, text or `.rmate` files in Rendermate, or to let a browser or their own users upload recordings.
---

# Files in Rendermate

A file in the workspace has a unique path such as `launch/intro.mp4` or `launch/Q3 update.rmate`
and an immutable ID (`fil_…`, or `doc_…` for migrated `.rmate` files). Folders are path prefixes,
so naming a file `launch/b-roll/city.mp4` makes both folders. A `.rmate` composition imports a
file by its path (`import intro from "launch/intro.mp4";`). Every file in a workspace (text files
including `.rmate`, JSON, code and Markdown, Blender `.blend` scenes, and binary media) is
versioned automatically: uploading new bytes with `overwrite: true` commits the next version and
keeps earlier versions in history. To edit or inspect a `.blend` scene with Python instead of
re-uploading, use `edit_blender_file`.

## Choose how the file gets in

| Where the file is | Use |
| --- | --- |
| At a URL on the public internet | `import_file` |
| In the user's Google Drive or Dropbox | `search_connected_files`, then `import_file` with `connected_file` |
| An HDRI, texture or 3D model on Poly Haven or Sketchfab | `import_file` with the asset's page as `url` |
| On this machine, with the `rendermate` CLI installed | `rendermate files put <file> <path>` (one step) or `rendermate sync ./folder` |
| On this machine, and you can run commands | `upload_file` (one file) or `sync_files` (a folder) |
| Inline text or `.rmate` TSX you want to write | `upload_file` with `content` |
| On the user's device, in a chat app | `request_files` |
| Not made yet: the user wants to record their screen or camera | `request_recording`, or `rendermate record` with a shell on their Mac |
| Already in the workspace, and the user should pick | `choose_files` |
| In a user's browser, such as a recording page | `create_upload_token`, then the page uploads |
| Attached to the chat, with no URL and no shell | `request_files`. Where its card doesn't show, ask for a link to the file, or ask the user to upload it on the dashboard's **files** page. |

Never paste binary file contents into a tool argument. Upload binary files instead.

## Ask the user for files, a recording or a pick

In clients that show MCP Apps, `request_files`, `request_recording` and `choose_files` show the
user a card in the chat. Each takes an optional `folder` (such as `launch/`).

- `request_files`: the user chooses or drops files on the card, and the card uploads each one
  as `<folder><file name>`. When the user is done, the card posts a message in the chat with the
  new files' paths.
- `request_recording`: the card's **record** button opens Rendermate's recorder in the user's
  browser. The recorder uploads the recording into `recordings/` unless you pass a `folder`. It's
  one video, plus a separate camera video when the user records both. When the card says they're
  done, call `list_files` on the folder to find it.
- `choose_files`: the user selects files in the folder, and you get the chosen paths. To look
  through files yourself, use `list_files`.

Wait for the card's message before you use the files. If the user doesn't see a card, follow the
tool's result. `request_files` gives a link to the dashboard's **files** page. For
`choose_files`, ask which files to use. For `request_recording`, ask the user to record with any
app and send the file with `request_files`.

## The `rendermate` CLI

With a shell on the user's computer, the `rendermate` CLI records and uploads; `rendermate --help`
shows how. If it's missing, install it with `curl -fsSL https://rendermate.com/install.sh | sh`
and ask the user to run `rendermate login`, which opens a browser.

- The CLI signs in apart from this connection. Before you use it, check that
  `rendermate whoami --json` shows `get_account`'s workspace. If not, ask the user to run
  `rendermate login` and pick that workspace.
- `rendermate record` (macOS) can't ask you what to record: pick devices from
  `rendermate record --list-devices` and pass `--screen`, `--window`, `--camera` or several (it
  adds the first microphone unless you pass `--mic`), or only `--mic`, `--system-audio` or both
  to record audio only. Repeat a flag to record several screens, windows, cameras or microphones
  at once, each into its own file, numbered in the flags' order when there are several
  (`screen-1.mp4`, `screen-2.mp4`); each track in recording.json names its `device`. A camera
  records with the microphone in the same place in `--mic`'s order, or the first. Run it in the
  background with `--json`, and when the user
  says stop, send its process one `SIGTERM` (`kill <pid>`); a second one abandons the upload. Its
  `done` event names the workspace folder, which you `list_files`.
- The first time, it stops with an error naming the macOS setting the user must turn on. Once
  they have, record again.

## Import from a URL

1. Call `import_file` with `path` and `url`. It returns an import whose `status` is `running`.
2. Call `get_import` with its `id` until `status` is `succeeded` (the result includes the `file`) or
   `failed` (its `error` says why, such as a URL that isn't public or a file over 5 GB). On each
   call, Rendermate waits up to 45 seconds for the import to finish, so call again right away
   without pausing.

The URL must point to the file itself, not a web page about it. An import from a video site's
page, or from a link that needs a sign-in, fails. If the path is taken, the import fails with
`file.name_taken` unless you pass `overwrite: true`, which saves the new file as the next version
(earlier versions stay in history). Ask the user before overwriting an unrelated file.

## Import an HDRI, texture or model from Poly Haven or Sketchfab

Find an asset on polyhaven.com or sketchfab.com (both have open search APIs:
`https://api.polyhaven.com/assets?t=hdris` and `https://api.sketchfab.com/v3/search?type=models&downloadable=true&q=chair`),
then call `import_file` with its page as `url`, and follow it with `get_import` as for any URL:

- **Poly Haven** (`https://polyhaven.com/a/<id>`, CC0): `resolution` is `1k`, `2k` (default),
  `4k`, `8k` or `16k`. An HDRI is one file: `format` `exr` (default) or `hdr`, and `path` names
  the file, such as `scene/sky.exr`. A texture or model is several files: `format` `blend`
  (default), `gltf`, `fbx`, `usd` or `mtlx` gives the file with its textures in `textures/`, and
  `jpg`, `png` or `exr` gives just its texture maps. `path` names the folder they go in.
- **Sketchfab** (`https://sketchfab.com/3d-models/<name>-<id>`): `format` `glb` (default) is one
  file at `path`; `gltf` is the model and its textures in the folder at `path`. Downloading needs
  the user's own Sketchfab account, which they connect on the dashboard's **integrations** page;
  without it the call fails with `connection.not_connected`.

A Blender scene renders without network, so import into the scene's own folder, such as
`scene/textures/rock_wall_08` next to `scene/hero.blend`, and load the files from Python by their
path relative to the `.blend`. Every imported file keeps the asset's `attribution`: its creator,
licence and a `credit` line, shown by `get_file` and in the dashboard. Crediting the asset where the
video is shown is up to the user, so tell them its credit line. When the import has a `warning`
(a licence that forbids commercial use or changes, for example), tell the user before using it.

## Import from Google Drive or Dropbox

1. Call `search_connected_files` with `connection` (`google_drive` or `dropbox`) and words from the
   file's name as `query`. Each file has an `id`, a `name` and, for Dropbox, a `path`. When
   several files match, ask the user which one they mean.
2. Call `import_file` with `path` and `connected_file`: `{"connection": "dropbox", "id": "<the file's id>"}`.
   Then follow it with `get_import` as for a URL.

The user connects Google Drive and Dropbox on the Rendermate dashboard's **integrations** page.
If the call fails with `connection.not_connected`, they haven't connected that service yet. If it
fails with `connection.needs_reauthorization`, they need to connect it again. Tell them where, and
try again once they have. `connection.member_required` means the API key belongs to the
workspace, not to a member: these files need a member's own key or a signed-in member. Google
Docs, Sheets and Slides aren't files you can import. Ask the user to download one as a file first.

## Upload a file you have locally

For short text you write in the call (including `.rmate`, JSON, TypeScript, Markdown), pass
`content` to `upload_file` with `path`. For a file on disk, binary or text (including `.rmate`,
up to 64 MiB for text), send its hash instead of pasting it:

1. Compute the file's SHA-256 (lowercase hex) and size in bytes, for example
   `sha256sum intro.mp4` and `stat -c%s intro.mp4` (`shasum -a 256` and `stat -f%z` on macOS).
2. Call `upload_file` with `path`, `sha256` and `size`. It returns a `status` and, when the
   upload needs more work, `next_step`:
   - `recorded`: the workspace already had the content, at this path or another. Done.
   - `upload_required` for a text file: send the file with exactly the `upload.method`,
     `upload.url` and every header in `upload.headers`, for example
     `curl -X PUT --data-binary @scene.py -H 'content-type: …' '<url>'`. That PUT saves the
     file and answers with it (`"status": "recorded"`), so there's no second call. If it answers
     with an error, such as a `.rmate` that doesn't check, fix the file and start again from step 1.
   - `upload_required` for a binary file: PUT it the same way, with every header (such as
     `x-amz-checksum-sha256`). That PUT only stages the bytes: call `upload_file` again with the
     same `path`, `sha256` and `size` to save the file. It doesn't exist until that call answers
     `recorded`, so an `.rmate` import or a Blender script can't read it before then.
   - `multipart_upload_required` (binary files over 100 MiB): split the file into parts of
     `multipart.part_size` bytes (the last part is the rest), PUT part *n* to `multipart.parts[n-1].url`
     with its headers, and keep the `ETag` response header of each PUT. Then call `upload_file`
     again with the same arguments plus
     `multipart: {"upload_id": "…", "parts": [{"part_number": 1, "etag": "…"}, …]}`.
3. The upload URL expires at `upload.expires_at`. If it has passed, call `upload_file` again for a
   fresh one.

Upload the user's media as it is, at full size: don't re-encode, compress, split or trim it first
(the `rendermate-rmate` skill says why). If the PUT can't reach `upload.url` from this machine,
as in a sandbox that blocks outside hosts, don't retry, shrink the files or ask the user to allow
a host in their settings: call `request_files`
for the folder and ask the user to choose the original files on its card.

If the path is taken, `upload_file` fails with `file.name_taken` unless you pass
`overwrite: true`, which saves the upload as the next version (earlier versions stay in history).
Ask the user before overwriting an unrelated file.

To upload a binary file that's still being written, such as a live recording, as it grows:

1. Call `upload_file` without `sha256` and `size` to get a multipart upload.
2. PUT every full part.
3. Ask for more part URLs with `multipart: {"upload_id": "…", "from": <next part number>}`.
4. Finish with the `sha256`, the `size` and every part's ETag.

## Upload a folder

`sync_files` makes a workspace folder match a local one in one call:

1. Call it with `prefix` (the workspace folder, ending in `/`) and `files`: each file's `path`
   relative to the folder, `sha256` and `size`, up to 1000 files.
2. The result lists the files the workspace already has in `recorded`. Upload each file in
   `uploads` with its `upload` (or `multipart`), as above. Here a text file's PUT only sends its
   bytes, as a binary file's does.
3. Call `sync_files` again with the same files, adding `multipart` to files that had multipart
   uploads, until `uploads` is empty.

`delete_missing: true` also deletes the folder's files that aren't in `files`. Use it only when
the user asked for an exact mirror, and first say what it deletes.

## Let a browser upload

`create_upload_token` makes a short-lived upload token for a page that uploads on its own, such as
one built with `@rendermate/recorder`. Pass a `prefix` the uploads must start with (such as
`recordings/<user id>/`), and optionally `max_size` and `expires_in`, from 60 to 86400 seconds
(default 900, 15 minutes). The page sends the token as `Authorization: Bearer <token>` to
`PUT https://api.rendermate.com/v1/files/{path}`. The token can create binary and UTF-8 text
files (such as `.vtt`, `.srt` or `.json`) within its prefix and byte limit. It can't upload
`.rmate` compositions or replace existing files.
Hand the token to the page's code, never to an end user in chat.

## Find, read and organize

- `search_files` finds files by words in their paths, such as `intro final`, best match first,
  across every folder or under `prefix`. Every word must appear in the path. A file named exactly
  the words, with or without its extension, comes first (`camera` finds `camera.mp4`), then names
  that start with them, then other names and folders that have them. Narrow it with
  `kind` (`document`, `video`, `audio`, `image`, `text` or `other`) or `updated_after`; with only
  those, the newest come first. It returns at most `limit` files (default 25, up to 100) and no
  folders; `more: true` means more match, so add words, a `prefix` or a `kind` to see them. A file
  written in the last few seconds may not show yet: list its folder instead.
- `list_files` lists one folder like a directory: `files` and `folders`. Pass `prefix`
  (such as `launch/`) to look inside a folder, `delimiter: ""` to list everything under it at once,
  and `after` with the previous page's `next` for more.
- `get_file` gives a file's ID, size, content type, SHA-256, `etag`, `width` and `height` (images
  and videos), `duration` (video and sound), `version` and `content` (text files), what made it
  (`source`, such as a generation or an import), and a `download_url` that expires soon. Of a
  JSON file, `json_path` (a path in jq's syntax, such as `.summary`) returns just that part as
  plain JSON. It isn't a search: to find files, use `search_files`.
- `update_file` sets a file's `description` (shown on link unfurls for `.rmate` files) or moves it
  to `new_path`.
- `move_file` renames a file, or moves a folder when both `from` and `to` end in `/`. It moves
  up to 500 of a folder's files a call; while `more` is true, call it again with the same paths.
  `.rmate` files keep pointing at the old path. Their committed versions keep playing, but the next
  edit fails with `file.media_not_found` until you update the path with `edit_file`.
  Before a move, look for imports of `<path>` in the `.rmate` files you know of (`get_file`). If you
  can't check them, say so and ask the user whether a video uses the file.
- `delete_file` deletes one file. Versions that use a media file keep playing, but the next edit of
  those `.rmate` files fails with `file.media_not_found`. Deleting a `.rmate` file removes every
  version, alias and link. To delete several, list them, confirm the whole list once, then delete
  them one by one. `delete_file` returns the record of the file it deleted.

## Naming

- Use readable paths with the real file extension: `launch/intro.mp4`, `brand/logo.png`,
  `launch/Q3 update.rmate`. Rendermate sets the content type from the extension unless you pass
  `content_type`.
- Keep a video's files under one folder, so they're easy to list and move.
- Rendermate saves a generation's files under `generations/<id>/` unless you give the generation
  an `output`. Frames aren't files: to keep one, pass `save_as` to `get_file_frames` (a still of
  a video file) or `get_frame` (a still of an `.rmate` file), such as `stills/intro.png`.
