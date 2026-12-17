---
name: rendermate
description: Covers Rendermate's MCP server, workspace setup (get_account, get_balance), cloud recorders for recording a website, browser or Linux desktop (start_cloud_recorder), audio and video analysis models, and shared rules for lists, versions, background calls, balance and errors. Use when starting work in Rendermate, when the user mentions Rendermate, asks to make, host, edit, share, export or transcribe a video with it, wants to record a website or app in a cloud recorder, or when a Rendermate tool returns an error. Not a replacement for the focused skills once the task is clear (rendermate-files, rendermate-rmate, rendermate-blender, rendermate-sharing, rendermate-transcription, rendermate-generation).
---

# Working in Rendermate

Everything lives in one **workspace**:

- **Files**: every video, image, audio file, font, `.rmate` composition and text/code file, named by
  a path such as `launch/intro.mp4` or `launch/Q3 update.rmate` and backed by an immutable `fil_…`
  (or migrated `doc_…`) ID. Folders are path prefixes. Every file (text files including `.rmate`
  compositions, Blender `.blend` scenes, and binary media) is versioned: each edit or new upload
  commits a new numbered version (`1, 2, 3, …`), and an **alias** (such as the built-in `latest`)
  points at a version.
- **Links**: a page, an embed and an HLS stream that play a renderable file: a `.rmate` file, a
  Blender, HyperFrames or Remotion project, or a media file. Outside a preview, nothing plays until
  a link exists.
- **Exports**: MP4 or M4A files of a renderable file, to download.
- **Generations**: calls to AI models, such as transcribing a recording. Rendermate saves what each
  one makes as files.

## Before you act

1. Call `get_account` once per conversation. It names the organization, the workspace you act in
   and its region, and, for a signed-in member, their `permissions`. With an API key, you have every permission.
2. In your first reply, name the workspace you're working in, in one short sentence. If you check
   in with the user before the first change, say it then. Otherwise, say it at the top of your
   answer.
3. If the user expected another workspace, tell them to reconnect and pick it, or, if you connect
   with an API key, to use a key created in that workspace. Don't try to switch workspaces from
   inside the conversation.
4. If you use the `rendermate` CLI, it signs in apart from this connection and can be in another
   workspace (see `rendermate-files`).

## Pick the tool for the goal

| The user wants to | Use | Skill with the details |
| --- | --- | --- |
| Put a file from the web into the workspace | `import_file`, then `get_import` | `rendermate-files` |
| Upload files from this machine | `upload_file` or `sync_files` | `rendermate-files` |
| Record or upload from a shell on the user's Mac | The `rendermate` CLI (`rendermate record`, `rendermate sync`) | `rendermate-files` |
| Let a browser or end user upload | `create_upload_token` | `rendermate-files` |
| Get files from the user's device in a chat app | `request_files` | `rendermate-files` |
| Have the user record their screen or camera | `request_recording` | `rendermate-files` |
| Have the user pick files | `choose_files` | `rendermate-files` |
| Find a file by name anywhere in the workspace | `search_files` | `rendermate-files` |
| Browse a folder or inspect a file | `list_files`, `get_file` | `rendermate-files` |
| Make a video, such as a launch video, promo, ad or explainer, even with no media yet | An `.rmate` file: `upload_file`, then `edit_file` | `rendermate-rmate` |
| Edit, cut, caption or add motion graphics to their video, even with ffmpeg or Python on this machine | An `.rmate` file that imports the footage, not a local render | `rendermate-rmate` |
| Make motion graphics, such as animated titles, lower thirds, kinetic type, animated charts, logo stings, 3D text or particles | An `.rmate` file, which Rendermate's own engine draws | `rendermate-rmate` |
| Make, edit, check or render a Blender (`.blend`) scene, or put 3D models or CG into real footage | `edit_blender_file` (omit `code` to inspect, pass `code` to run Python) | `rendermate-blender` |
| Render, preview or share a Remotion, HyperFrames or Blender project the user already has | Upload its folder once, then `create_preview`, `create_link` or `create_export` on its main file | `rendermate-sharing` |
| Make, check or change a `.rmate` video or text file | `upload_file`, `get_file`, `edit_file`, `inspect_rmate_file` | `rendermate-rmate` |
| Generate a shot, b-roll, an image, a voice-over or music for a video (where your tools have a model for it, and only when the user asks for it generated) | The model's tool, then put what it makes in an `.rmate` file | `rendermate-generation` |
| See what a video file looks like, or keep a still of it | `get_file_frames` (`save_as` keeps it as a file) | `rendermate-rmate` |
| See what a `.rmate` version looks like | `get_frame`, or `get_filmstrip` for many moments in one image | `rendermate-rmate` |
| Try a variant without touching the original | `fork_file` | `rendermate-rmate` |
| Watch the video while you make or edit it (the default) | `create_preview` | `rendermate-sharing` |
| Share or embed a finished video | `create_link` (and `set_alias`) | `rendermate-sharing` |
| Download or upload a file, or send it as one (only when they ask) | `create_export`, then `get_export` | `rendermate-sharing` |
| A smaller, trimmed or cleaner copy of a video file, saved in the workspace | `create_transcode`, then `get_transcode` | `rendermate-sharing` |
| Transcribe a recording | `create_generation__elevenlabs__scribe_v2` | `rendermate-transcription` |
| Measure a recording or video to edit from data: loudness, silences, speech, beats, shots, faces, on-screen text | An analysis model's tool, such as `create_generation__rendermate__audio_levels` | this skill |

Before you start that kind of work, load the skill in the last column.

## Measure before you cut

To cut pauses, cut on the beat, find shots or keep a face in frame, measure the file instead of
guessing. Each analysis model has its own tool, named `create_generation__` and the model's ID
with `/` written `__` and `.` and `-` written `_`: `rendermate/audio-levels` for loudness and silences
(`create_generation__rendermate__audio_levels`), `rendermate/beats` for beats,
`transnet/transnet-v2` for shots or `opencv/yunet` for faces. Pass the file path as `source`. Each
saves one JSON data file, which exists only once `get_generation` says the generation
`succeeded`: before that, `get_file` on its path answers `file.not_found`. Wait with
`get_generation` (several generations at once with `list_generations`), then read the file with `get_file`, passing
`json_path` (such as `.summary` or `.silences`) to get just that part as plain JSON. Every time in
it is seconds of the source, and its `$schema` URL describes every field. Each call is billed for the work, so pass `start` and
`end` for the part you need, and keep the file to read again. `rendermate/lip-sync` takes neither:
it reads the whole video and needs one large face on screen for 8 seconds or more at a stretch.

A silence in `rendermate/audio-levels` is quieter than the room, so speech over music or room
noise has none, and its result warns when its threshold is at or below the noise floor. For pauses
in speech there, use `snakers4/silero-vad` (`create_generation__snakers4__silero_vad`), which
gives the `speech` stretches to cut between, or a transcript's word timings. Read the
generation's `warnings` before you edit from a data file: one that couldn't measure says why.

To balance a voice-over and music, measure each file's loudness with `rendermate/audio-levels`
and set the `gain`s from it, or duck the music under the voice with a sidechain `compressor` (a
fixed drop with `range`, starting before the voice with `lookahead`). Don't export the composition
to listen to the mix: the user hears it in the preview.

## Show a preview while you work

When you make or edit a `.rmate` video, `upload_file` and `edit_file` return a preview link that
plays the version they saved. Give the user the newest one without being asked, after the first
version and after each edit they should see, as the main result of your reply. It costs no render and plays at once with motion and sound, so
the user watches exactly that edit and tells you what to change. For another version or an alias,
call `create_preview`. Frames can't show pacing, timing or sound, so let the user judge those in the preview.

Call `create_export` only when the user asks for a file: to download the video, upload it
somewhere or send it as a file. Call `create_link` only when they want a lasting link to share or
embed. A request to make, animate, improve, finish, polish, show or send over a video asks for a
preview, not an export. An export request covers only the version it was for: don't export later
edits unless the user asks again. Don't offer an export or ask whether the user wants one: they ask
when they want a file.

## Conventions every tool shares

- **Paths and IDs.** You can refer to a file by its workspace path (such as `launch/intro.mp4` or
  `launch/Q3 update.rmate`) or by its immutable ID (`fil_…`, or `doc_…` for migrated `.rmate`
  files). Everything else has an ID with a type prefix, such as `lnk_…` or `ws_us_…`. Copy IDs
  exactly from tool results. Never build or guess one.
- **Argument names.** A tool that works on one file takes it as `path` (its path or ID), except
  `move_file`, which takes `from` and `to`. `list_files` and `sync_files` take a folder as
  `prefix`, such as `launch/`, not `path`. A tool that takes one other ID calls it `id`, such as `get_export`, `revoke_link` or `browser_scroll` with
  the export's, link's or cloud recorder's ID. A tool that takes two IDs names both, such as
  `stop_recording` with `cloud_recorder_id` and `recording_id`. Read a tool's schema rather than
  reusing the names another tool took.
- **Lists.** Tools that list return one page at a time. Most list newest first, `list_files`
  lists by path and `list_workspaces` lists oldest first. Most take `limit`; `list_exports`
  doesn't, and returns 50 to a page. When a result has `next`, pass it as
  `after` to get the next page, or as `before` for `list_versions`. Stop paging once you have
  what you need.
- **Times** are RFC 3339 strings, such as `2026-12-31T17:00:00Z`.
- **Versions and aliases.** Tools that read a versioned file take either `version` (a number) or
  `alias` (a name), never both. With neither, they use `latest`. For a `.blend` scene,
  `edit_blender_file` and frames with `quality` read only the newest version. They, and every
  other render of a `.blend`, show its active scene unless you pass another's name as `scene`.
- **Expiring URLs.** Rendermate signs download URLs, frame images, preview pages and playback
  playlists, and they expire. Give them to the user to open soon, and fetch a fresh one rather than reusing an old
  one. To share a video for good, make a link. Its `url` doesn't expire unless you set
  `expires_at`.

## Calls that finish in the background

`import_file`, `create_export` and every model's tool, such as `create_generation__elevenlabs__scribe_v2`, return
at once with an import, export or generation that's still running. Check it by passing its `id` to
`get_import`, `get_export` or `get_generation` until its status is final:

- Imports end `succeeded` or `failed`. Exports, transcodes and generations end `succeeded`,
  `failed` or `cancelled`. An export with `save_as` is `succeeded` only once its file is stored.
- On each check, Rendermate waits up to 45 seconds for it to finish before answering, so call
  again right away, without pausing or sleeping. If it's still running after a few minutes, tell the user
  what's running and its ID, and offer to check again later.
- Don't start the same import, export or generation again because the first is slow. The user's
  organization would pay for both.
- When it fails, its `error` says why. Report it in plain words.

## Cloud recorders

A cloud recorder is a remote browser, or with `type` `linux` a whole Linux desktop, for showing
websites and apps in videos. The user pays for every second it runs. macOS and Windows desktops are
coming soon and can't be started yet.

Rendermate's app in ChatGPT, and its plugin from OpenAI's plugin directory, has no cloud recorders
and doesn't create API keys, webhook endpoints, upload tokens or link passwords. That's expected,
not an old tool list: there, offer `request_recording` to record the user's own screen, and send
the user to the Rendermate dashboard for keys, webhooks and link passwords.

A cloud recorder is for showing things in a video, not for doing what Rendermate's tools do: don't
install Blender, ffmpeg or other tools on one to edit the user's files, and never type, paste or copy a
Rendermate API key into one. When a tool you need, such as `edit_blender_file`, isn't in your list,
the user's MCP client has an old copy of Rendermate's tool list: ask the user to refresh or reconnect
Rendermate in it.

1. Call `start_cloud_recorder` with `wait: true`. For an app the desktop doesn't have, pass `setup` with
   a `script` that installs it and a `cache` listing the paths it installs, so the next cloud recorder
   with the same setup restores them instead of running the script.
2. `wait` gives up after 45 seconds, and starting can take a few minutes when a machine has to boot.
   While its `state` is `starting`, call `get_cloud_recorder` with its `id` until it's `ready`, or
   `failed`, whose `error` says why. Each call waits up to 45 seconds; with a time limit on your code,
   make one call per run. Don't stop it to start another, which starts no sooner and bills both. If
   you lose its `id`, `list_cloud_recorders` lists the workspace's cloud recorders, newest first.
3. Drive a browser with the `browser_` tools, or from code at its `cdp_url` with Playwright
   (`connectOverCDP`), Puppeteer or any CDP client. Drive a desktop with the `desktop_` tools.
   These tools, `take_screenshot` and `start_recording` take the cloud recorder's ID as `id`.
4. See it with `take_screenshot`, and record it with `start_recording` and `stop_recording`, which
   takes the IDs as `cloud_recorder_id` and `recording_id`. Both save their files in the cloud
   recorder's folder. While recording, scroll a page with
   `browser_scroll`'s `smooth: true` (a short eased glide) or `duration` (one steady speed, such as
   `to: "bottom"` with `duration: 20` for a whole page), so the video doesn't show it jump. Both
   run on the browser's compositor; a script scrolling the page frame by frame from CDP stalls
   whenever the page's main thread does. To show typing, pass `browser_type` a `delay` between
   characters (such as `0.08`), which also makes each character a real key press for pages that
   listen for keys. To press several keys, make one `browser_press_key` call with `keys`, `repeat`
   and `delay`, not a call per key.
5. Call `stop_cloud_recorder` when you're done. Otherwise it stops itself after `timeout` (1 hour by
   default), or after `idle_timeout` unused (10 minutes by default).

## Balance

The user's organization pays from its prepaid balance for renders (frames, filmstrips, link playback and exports),
generations, cloud recorders, storage, and each file that uploads and imports write or that playback and
downloads serve. Data transfer by the GB is free. Edits are free, and previews cost no render; the files they
play bill as downloads, and the smaller copies of large videos they play bill as renders the first time. If you render the same frame, version or segment again, the organization
doesn't pay twice, so reuse what you have rather than re-create it.

- Ask before a transcription the user didn't explicitly request, and before canceling one. If the
  provider already started, the organization may still pay for the transcription.
- Prefer one `get_frame` at a meaningful moment over many frames of the same version.

## Changes that can't be undone

Before you call one of these, confirm with the user and name what stops working. When the user's
request already says to go ahead (such as "yes, delete it"), that is the confirmation. Act, then
name what may stop working.

- `delete_file`: on a media file, versions you already committed keep playing, but the next edit of
  a `.rmate` file that uses it fails with `file.media_not_found` until you remove it or point at
  another file. On a versioned file (such as a `.rmate` file or a `.blend` scene), deletes every
  version, alias and link, so its links stop playing.
- `revoke_link`: the page, embed and HLS stream stop working for everyone, for good.
- `delete_alias`: links that follow the alias stop playing.
- `sync_files` with `delete_missing: true`: deletes files under the prefix that aren't listed.
- `move_file` with `overwrite: true`: replaces the destination file and discards its earlier
  history. (By contrast, `upload_file`, `import_file`, `create_export`, `create_transcode` and
  generations with `overwrite: true` save a new version and keep earlier versions in history.)

You can undo a `move_file` by moving the file back. `.rmate` files keep the old path after a rename.
Their committed versions keep playing, but the next edit fails with `file.media_not_found`
until you change the path in the TSX or move the file back. Tell the user that when you rename.

To delete many things, list them all, get one confirmation for the whole list, then call the
delete tool once per item. Never use `sync_files` with an empty `files` list to clear a folder.

To find out whether something exists, use a read tool, not one the organization pays for,
such as `create_export`.

## Errors

A failed call returns `{"error": {"code", "message", "doc_url", "request_id"}}`. Read the code, then act on it
as below. For a code not listed here, the page at `doc_url` explains it.

| Code | What it means | What to do |
| --- | --- | --- |
| `forbidden` | The member's role doesn't include this permission | Tell the user which permission is missing. A workspace admin can grant it. Only an organization admin, or a call with an organization key, can create, delete or restore workspaces or rename the organization. |
| `unauthorized` | The sign-in has expired or the API key no longer works | Ask the user to reconnect Rendermate. |
| `internal` | Something failed on Rendermate's side | Retry once. If it fails again, tell the user which step failed, with its `request_id`, and carry on with what works. |
| `invalid_request` | An argument is wrong | Read the message, fix the argument and try once more. |
| `rate_limited` | The workspace made 1,000 calls in the last minute, a limit every agent, key and sign-in in it shares. The call didn't run, so nothing changed and its arguments weren't checked | Wait `retry_after` seconds, then make the same call again. This doesn't count toward the one retry below. Make calls one after another rather than many in parallel. |
| `file.version_conflict` | Someone committed a new version after your `base_version` | Read the file again and redo the edit (see `rendermate-rmate`). |
| `balance.empty` | The organization's balance is empty, so frames, filmstrips, playback, generations, cloud recorders, upload tokens, uploads of new files and imports can't start, and an export that needs a new render fails with this error | Don't retry, and don't try another rendering tool in its place. Give the user `billing_url` from `get_balance`, where an organization admin adds funds on the dashboard's **billing** page. Carry on with edits, which are free. |
| `billing.card_required` | The organization has no card on file, which video and image generations need, and so do new files once it has added 50 GB | Don't retry. Give the user `billing_url` from `get_balance`, where an organization admin adds a card on the dashboard's **billing** page (adding funds saves one too), and say what the card is for. Carry on with work that neither makes video or images nor stores new files; analysis, transcription and audio models don't need a card. Never shrink, re-encode or cut the user's footage on this machine to fit under the limit: ask them to add a card or to choose fewer files. |
| `file.name_taken` | The path is in use and `overwrite` wasn't set | Pass `overwrite: true` to save a new version at that path (earlier versions stay in history), or pick a new path. |
| `file.not_found`, `…not_found` | Nothing has that path or ID | List to find the right one. Don't guess. If you got the ID from another tool, and other calls with it work, don't retry. Tell the user which step failed. |

After one corrected retry, explain the problem to the user instead of retrying again. When the
tool you'd use to recover (such as a list) isn't available either, say what you couldn't check
and ask the user, rather than guessing.
