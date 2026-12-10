---
name: rendermate-generation
description: Covers generating and transforming video, images and audio with AI models in a Rendermate workspace, with generate_video, generate_image, generate_speech, generate_sound_effect, generate_music, change_voice, isolate_voice, dub_recording, remove_background, segment_objects, correct_eye_contact, measure_audio, measure_video, get_generation, list_generations, cancel_generation, get_frame and get_asset, or list_models, get_model and create_generation where those are offered. Use when the user wants to generate, animate or extend a shot, make b-roll, make an image, sticker, logo or layered SVG, turn an image into a video, draft a shot cheaply, make a voice-over, sound effect or music, clean up or dub a recording, cut people or objects out of an image or video, fix eye contact, or measure a recording or video to edit from data: its loudness, silences and pauses, speech, beats, shots, black frames, faces, on-screen text, lip sync, or a moment that matches a description.
---

# Generating with Rendermate

Each kind of model has its own tool. You pass a tool the assets it works on by their names, and
Rendermate saves what the model makes as new assets in the workspace.

| The user wants | Tool | Inputs |
| --- | --- | --- |
| A video clip | `generate_video` | `prompt`, and optionally `first_frame`, `last_frame`, `reference_image`, `reference_video`, `reference_audio` |
| An image, a transparent sticker or logo, or a layered SVG with editable text | `generate_image` | `prompt`, and optionally `reference` (images to edit or take a subject or style from); `background: transparent`, `format: svg` (declare each `font-family` the SVG names in the document's `fonts`, or its text draws nothing) |
| A voice-over | `generate_speech` | `prompt` (the text to speak), `voice` |
| A sound effect | `generate_sound_effect` | `prompt` |
| Music | `generate_music` | `prompt` |
| A recording in another voice | `change_voice` | `audio`, `voice` |
| Clean speech without noise or echo | `isolate_voice` | `audio` |
| A recording in another language | `dub_recording` | `source`, `target_language` |
| People cut out of an image or a video | `remove_background` | `source` (an image or a video) |
| Picked objects cut out | `segment_objects` | `source`, `picks` |
| The speaker looking at the camera | `correct_eye_contact` | `source` (a video) |
| Measurements of a sound: loudness, levels, silences, speech, beats | `measure_audio` | `source` (audio or a video), and optionally `start`, `end` |
| Measurements of a video: shots, black or frozen frames, faces, on-screen text, lip sync, a moment matching a `prompt` | `measure_video` | `source` (a video), and optionally `start`, `end` |

You can also pass every tool `model`, whose schema lists the choices (the first is the default),
the model's params as their own arguments, and `output`, `overwrite` and `project_id`. Read the
tool's schema for the exact params. Don't guess them. A `voice` is an ID: use one the schema, `get_model`
or the user gives, copied exactly, never one recalled from memory. Where your tools have
`get_model`, it lists a speech model's voices, and its `voice_search`, such as `warm british
narrator`, finds others.

If your tool list has `create_generation` instead of these tools, pick a model with `list_models`
and `get_model`, and pass the same inputs and params to `create_generation`.

## How to run a generation

1. **Put the inputs in the workspace.** Every image, video or audio input must be an asset first
   (see the `rendermate-assets` skill).
2. **Write the prompt** for video: describe the shot's subject, action, setting, camera, light and
   mood in plain sentences. Refer to reference inputs as the tool's schema says, such as `@Image1`
   for the first `reference_image`.
3. **Draft video first.** With `draft: true`, `generate_video` makes a low-resolution draft that
   the organization pays less for. Show it to the user. Once they like it, call it again with `from_draft: "<draft generation
   id>"` and no prompt or inputs for the full shot: it uses the draft's.
4. **Start it** with an `output` such as `launch/shot.mp4`. Rendermate saves any other files the
   model makes next to it, such as `launch/shot.last_frame.png`.
5. **Wait for it.** `get_generation` with its `id` until `status` is `succeeded`, `failed` or
   `cancelled`. On each call, Rendermate waits up to 45 seconds for it to finish, so call again
   right away without pausing. Video takes minutes. Tell the user it's running and check back
   rather than starting another one. `list_generations` finds it again if you lost its `id`.
6. **Show it.** The generation's `outputs` list the assets the model made. Use them in a document
   (see the `rendermate-documents` skill) and `get_frame` to look at them, or `get_asset` for a
   download URL.

## Measuring audio and video

`measure_audio` and `measure_video` save one JSON data file of measurements instead of media, so
you can cut and place things from data instead of guessing. Pick the model for what you need, such
as `rendermate/audio-levels` for loudness and silences, `snakers4/silero-vad` for speech,
`rendermate/beats` for beats, `transnet/transnet-v2` for shots, `opencv/yunet` for faces,
`paddlepaddle/pp-ocrv4` for on-screen text or `google/siglip-base` with a `prompt` to find a moment.
The file's `$schema` URL describes its fields, as does `get_model` where your tools have it. When
it succeeds, read the file from `get_asset`'s
`download_url`. Every time in it is seconds of the source. Each call is billed per minute of the
range, so measure only the range you need with `start` and `end`, and keep the file to read again
instead of measuring again.

## Video params worth knowing

- `duration`: seconds, within the model's range
- `resolution`: `480p` to `4k`, as the model allows
- `ratio`: `16:9`, `9:16`, `1:1`, … or `adaptive`
- `generate_audio`: sound in sync with the picture
- `return_last_frame`: also save the last frame, so you can pass it as the next clip's
  `first_frame` for a continuous sequence of shots
- `seed`: with the same seed and inputs, the model makes a similar result

## Cost and care

- The user's organization pays credits for every generation. It pays the most for video, and
  more for longer, higher-resolution clips. Confirm the model, duration and resolution with the
  user before a full-quality video, and draft first when you can.
- `cancel_generation` asks the provider to stop. If the provider already started, it may finish,
  and the organization still pays for it. Ask before canceling.
- If the name in `output` is taken, the call fails with `asset.name_taken` unless you pass
  `overwrite: true`. Ask before overwriting.
- When a generation fails, its `error` says why. Report it plainly. If the provider rejects a
  prompt under its content rules, write a different prompt instead of retrying.
- Only upload images and videos of people who have consented to appear in AI-generated video.
- Only use images, videos, recordings and voices the user has the right to use.
