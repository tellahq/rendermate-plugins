---
name: rendermate-assets
description: Covers getting files into a Rendermate workspace as assets and managing them, with request_files, request_recording, choose_assets, import_asset, get_import, search_connected_files, upload_asset, sync_assets, create_upload_token, search_files, list_assets, get_asset, move_asset and delete_asset, plus get_document and get_frame where they touch assets. Use when the user wants to upload, import, record, host, store, find, pick, download, rename, organize or delete video, audio, image or other files in Rendermate, or to let a browser or their own users upload recordings.
---

# Assets in Rendermate

An asset is a file in the workspace, named by a path such as `launch/intro.mp4`. Folders are name
prefixes, so naming an asset `launch/b-roll/city.mp4` makes both folders. A document refers to an
asset as `asset://<name>`, such as `asset://launch/intro.mp4`.

## Choose how the file gets in

| Where the file is | Use |
| --- | --- |
| At a URL on the public internet | `import_asset` |
| In the user's Google Drive or Dropbox | `search_connected_files`, then `import_asset` with `file` |
| On this machine, and you can run commands | `upload_asset` (one file) or `sync_assets` (a folder) |
| On this machine, with the `rendermate` CLI installed | `rendermate sync ./folder` or `rendermate assets put` |
| On the user's device, in a chat app | `request_files` |
| Not made yet: the user wants to record their screen or camera | `request_recording` |
| Already in the workspace, and the user should pick | `choose_assets` |
| In a user's browser, such as a recording page | `create_upload_token`, then the page uploads |
| Attached to the chat, with no URL and no shell | `request_files`. Where its card doesn't show, ask for a link to the file, or ask the user to upload it on the dashboard's **assets** page. |

Never paste file contents into a tool argument. Upload the file instead.

## Ask the user for files, a recording or a pick

In clients that show MCP Apps, `request_files`, `request_recording` and `choose_assets` show the
user a card in the chat. Each takes an optional `folder` (such as `launch/`).

- `request_files`: the user chooses or drops files on the card, and the card uploads each one
  as `<folder><file name>`. When the user is done, the card posts a message in the chat with the
  new assets' names.
- `request_recording`: the card's **record** button opens Rendermate's recorder in the user's
  browser. The recorder uploads the recording into `recordings/` unless you pass a `folder`. It's
  one video, plus a separate camera video when the user records both. When the card says they're
  done, call `list_assets` on the folder to find it.
- `choose_assets`: the user selects assets in the folder, and you get the chosen names. To look
  through assets yourself, use `list_assets`.

Wait for the card's message before you use the files. If the user doesn't see a card, follow the
tool's result. `request_files` gives a link to the dashboard's **assets** page. For
`choose_assets`, ask which assets to use. For `request_recording`, ask the user to record with any
app and send the file with `request_files`.

## Import from a URL

1. Call `import_asset` with `name` and `url`. It returns an import whose `status` is `running`.
2. Call `get_import` with its `id` until `status` is `succeeded` (the result includes the `asset`) or
   `failed` (its `error` says why, such as a URL that isn't public or a file over 5 GB). On each
   call, Rendermate waits up to 45 seconds for the import to finish, so call again right away
   without pausing.

The URL must point to the file itself, not a web page about it. An import from a video site's
page, or from a link that needs a sign-in, fails. If the name is taken, the import fails with `asset.name_taken`
unless you pass `overwrite: true`. Ask the user before you overwrite.

## Import from Google Drive or Dropbox

1. Call `search_connected_files` with `connection` (`google_drive` or `dropbox`) and words from the
   file's name as `query`. Each file has an `id`, a `name` and, for Dropbox, a `path`. When
   several files match, ask the user which one they mean.
2. Call `import_asset` with `name` and `file`: `{"connection": "dropbox", "id": "<the file's id>"}`.
   Then follow it with `get_import` as for a URL.

The user connects Google Drive and Dropbox on the Rendermate dashboard's **integrations** page.
If the call fails with `connection.not_connected`, they haven't connected that service yet. If it
fails with `connection.needs_reauthorization`, they need to connect it again. Tell them where, and
try again once they have. `connection.member_required` means the API key belongs to the
workspace, not to a member: these files need a member's own key or a signed-in member. Google
Docs, Sheets and Slides aren't files you can import. Ask the user to download one as a file first.

## Upload a file you have locally

1. Compute the file's SHA-256 (lowercase hex) and size in bytes, for example
   `sha256sum intro.mp4` and `stat -c%s intro.mp4` (`shasum -a 256` and `stat -f%z` on macOS).
2. Call `upload_asset` with `name`, `sha256` and `size`. It returns a `status`:
   - `recorded`: the workspace already had the content. Done.
   - `upload_required`: send the file with exactly the `upload.method`, `upload.url` and every
     header in `upload.headers`, for example
     `curl -X PUT --data-binary @intro.mp4 -H 'content-length: …' -H 'content-type: …' -H 'x-amz-checksum-sha256: …' '<url>'`.
     Then call `upload_asset` again with the same arguments to finish the upload.
   - `multipart_upload_required` (files over 100 MiB): split the file into parts of
     `multipart.part_size` bytes (the last part is the rest), PUT part *n* to `multipart.parts[n-1].url`
     with its headers, and keep the `ETag` response header of each PUT. Then call `upload_asset`
     again with the same arguments plus
     `multipart: {"upload_id": "…", "parts": [{"part_number": 1, "etag": "…"}, …]}`.
3. The upload URL expires at `upload.expires_at`. If it has passed, call `upload_asset` again for a
   fresh one.

If the name is taken, `upload_asset` fails with `asset.name_taken` unless you pass
`overwrite: true`. Ask the user before you overwrite.

To upload a file that's still being written, such as a live recording, as it grows:

1. Call `upload_asset` without `sha256` and `size` to get a multipart upload.
2. PUT every full part.
3. Ask for more part URLs with `multipart: {"upload_id": "…", "from": <next part number>}`.
4. Finish with the `sha256`, the `size` and every part's ETag.

## Upload a folder

`sync_assets` makes a workspace folder match a local one in one call:

1. Call it with `prefix` (the workspace folder, ending in `/`) and `files`: each file's `path`
   relative to the folder, `sha256` and `size`, up to 1000 files.
2. The result lists the files the workspace already has in `recorded`. Upload each file in
   `uploads` with its `upload` (or `multipart`), as above.
3. Call `sync_assets` again with the same files, adding `multipart` to files that had multipart
   uploads, until `uploads` is empty.

`delete_missing: true` also deletes the folder's assets that aren't in `files`. Use it only when
the user asked for an exact mirror, and first say what it deletes.

## Let a browser upload

`create_upload_token` makes a short-lived upload token for a page that uploads on its own, such as
one built with `@rendermate/recorder`. Pass a `prefix` the uploads must start with (such as
`recordings/<user id>/`), and optionally `max_size` and `expires_in`, from 60 to 86400 seconds
(default 900, 15 minutes). The page sends the token as `Authorization: Bearer <token>` to
`PUT https://api.rendermate.com/v1/assets/{name}`. An upload with the token can't replace an existing asset.
Hand the token to the page's code, never to an end user in chat.

## Find, read and organize

- `search_files` finds files by words in their paths, such as `intro final`, best match first,
  across every folder or under `prefix`. Every word must appear in the path. Narrow it with
  `kind` (`document`, `video`, `audio`, `image`, `text` or `other`) or `updated_after`; with only
  those, the newest come first. It returns at most `limit` files (default 25, up to 100) and no
  folders. A file written in the last few seconds may not show yet: list its folder instead.
- `list_assets` lists one folder like a directory: `assets` (files) and `folders`. Pass `prefix`
  (such as `launch/`) to look inside a folder, `delimiter: ""` to list everything under it at once,
  and `after` with the previous page's `next` for more.
- `get_asset` gives an asset's size, content type, SHA-256, `width` and `height` (images and
  videos), `duration` (video and sound), what made it (`source`, such as a generation or an
  import) and a `download_url` that expires soon.
- `move_asset` renames an asset, or moves a folder when both `from` and `to` end in `/`. It moves
  up to 500 of a folder's assets a call; while `more` is true, call it again with the same names.
  Documents keep pointing at the old name. Their committed versions keep playing, but the next
  edit fails with `document.asset_not_found` until you update the name with `edit_document`.
  Before a move, look for `asset://<name>` in the documents you know of (`get_document`). If you
  can't list documents, say so and ask the user whether a video uses the asset.
- `delete_asset` deletes one asset. Versions that use it keep playing, but the next edit of those
  documents fails with `document.asset_not_found`. To delete several, list them, confirm the
  whole list once, then delete them one by one. `delete_asset` returns the record of the asset it
  deleted.

## Naming

- Use readable paths with the real file extension: `launch/intro.mp4`, `brand/logo.png`. Rendermate
  sets the content type from the extension unless you pass `content_type`.
- Keep a video's files under one folder, so they're easy to list and move.
- Rendermate saves a generation's files under `generations/<id>/` unless you give the generation
  an `output`. Frames from `get_frame` aren't assets: to keep one, `import_asset` its `url`.
