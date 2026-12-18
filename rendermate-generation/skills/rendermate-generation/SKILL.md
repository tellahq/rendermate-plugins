---
name: rendermate-generation
description: Covers generating, transforming and analyzing video, images and audio with AI models (create_generation__*) in a Rendermate workspace. Use when the user wants to generate, animate, extend or draft a shot, make b-roll, turn an image into video, make an image, sticker, logo or layered SVG, create a voice-over, sound effect or music, clean up or dub a recording, cut out people or objects, fix eye contact, track a camera, points or surfaces to composite 3D, text or pictures into footage, measure depth, or measure audio or video to edit from data (loudness, silences, speech, beats, shots, black frames, faces, on-screen text, lip sync or matching moments). Not for making a whole video such as a launch video, promo or ad (rendermate-rmate), or transcribing recordings into text or subtitles (rendermate-transcription).
---

# Generating with Rendermate

Each model has its own tool, named `create_generation__` and the model's ID, with `/` written
`__` and `.` and `-` written `_`: `bytedance/seedance-2.5` is `create_generation__bytedance__seedance_2_5`.
You pass a tool the files it works on by their paths, and Rendermate saves what the model makes
as new files in the workspace. Your tool list shows which models your connection offers; the
first one listed for a need below is the one to use unless the user asks for another.

A model makes one piece of a video: a shot, an image, a voice-over, music. To make a video, such
as a launch video, promo or ad, write a `.rmate` file (see the `rendermate-rmate` skill) and
put the pieces in it. Use a video model only when the user asks for generated footage or for a
model; otherwise make the video first and offer generated shots for it.

| The user wants | Tools | Inputs |
| --- | --- | --- |
| A video clip | `create_generation__bytedance__seedance_2_6`, `…seedance_2_5`, `…seedance_2_0`, `…seedance_2_0_fast`, `…seedance_2_0_mini` | `prompt`, and optionally `first_frame`, `last_frame`, `reference_image`, `reference_video`, `reference_audio` |
| A video clip from a prompt or frames | `create_generation__kuaishou__kling_4_5`, `create_generation__minimax__h3`, `…h3_max`, `create_generation__alibaba__wan_3_0`, `…happywan` | `prompt`, and optionally `first_frame`, `last_frame`; `resolution`, `duration` |
| A clip with dialogue or several shots, keeping people, products or voices from references | `create_generation__meta__muse_video_2` | `prompt` (naming references as @Image1, @Audio1), and optionally `first_frame`, or `reference_image` and `reference_audio`; `duration` (4 to 30 seconds), `aspect_ratio` |
| A talking video from a photo and a voice-over | `create_generation__veed__fabric_2_0` | `image` (a face), `audio` (the speech) |
| A video's speaker re-synced to new speech, such as a dub | `create_generation__descript__lipsync_2_5` | `video`, `audio` |
| An image, a transparent sticker or logo, or a layered SVG with editable text | `create_generation__google__nano_banana_3`, `create_generation__openai__gpt_image_2_6`, `…gpt_image_2_6_flare`, `create_generation__bytedance__seedream_5_5`, `create_generation__meta__muse_image_2` | `prompt`, and optionally `reference` (images to edit or take a subject or style from, named @Image1, @Image2 in Muse Image 2's prompt); `background: transparent` on all but Muse Image 2; `format: svg` on Nano Banana 3 only (declare each `font-family` the SVG names in the `.rmate` file's `fonts`, or its text draws nothing) |
| A voice-over | `create_generation__elevenlabs__v4`, `…v4_turbo`, `…v3`, `…flash_v2_5`, `create_generation__google__gemini_3_8_flash_tts`, `…gemini_3_8_lite_tts`, `create_generation__assemblyai__tts_1` | `prompt` (the text to speak), `voice`, and for Gemini a `style` such as `calm and warm` |
| A sound effect | `create_generation__elevenlabs__sound_effects_v3` | `prompt` |
| Music | `create_generation__elevenlabs__music_v2_5` | `prompt` |
| A recording in another voice | `create_generation__elevenlabs__voice_changer` | `audio`, `voice` |
| Clean speech without noise or echo | `create_generation__elevenlabs__voice_isolator`, `create_generation__texel__studio_voice`, `create_generation__sarulab__sidon_v0_1` | `audio` |
| A recording in another language | `create_generation__elevenlabs__dubbing_v2` | `source`, `target_language` |
| People cut out of an image or a video | `create_generation__bytedance__rvm` | `source` (an image or a video) |
| Picked objects cut out | `create_generation__meta__sam_2_1_small`, or `create_generation__meta__sam_2_1_large` for finer edges at about 1.7 times the GPU time, or `create_generation__meta__sam_3` (points only, no `box`) | `source`, `picks` |
| A video's camera in 3D, to composite 3D models, text or pictures into footage | `create_generation__rendermate__camera_solve` | `source` (a video), and optionally `points` and `planes` to place in 3D |
| Points or a flat surface (a sign, a screen) followed through a video, to pin something to | `create_generation__google__tapnext_plus_plus` | `source`, `points` or `planes` |
| How far every pixel of a video is | `create_generation__bytedance__vda_metric_small` | `source` |
| The speaker looking at the camera | `create_generation__texel__eye_contact` | `source` (a video) |
| Measurements of a sound: loudness, levels, silences, speech, beats | `create_generation__rendermate__audio_levels` and the other audio analysis models below | `source` (audio or a video), and optionally `start`, `end` |
| Measurements of a video: shots, black or frozen frames, faces, on-screen text, lip sync, a moment matching a `prompt` | `create_generation__transnet__transnet_v2` and the other video analysis models below | `source` (a video), and optionally `start`, `end`; lip sync takes only `source` |
| Yes/no, multiple-choice or scored answers about footage, takes, images or audio, such as which take is usable or whether a shot shows the product | `create_generation__google__gemini_decision_2` | `source` (up to 10 images, videos or audio files) and/or `prompt` (text), `questions` |

Each tool also takes its model's params as their own arguments, and `output` and `overwrite`.
Read the tool's schema for the exact params. Don't guess them. A `voice` is an ID: use one the
schema, `get_model` or the user gives, copied exactly, never one recalled from memory. Where your
tools have `get_model`, it lists a speech model's voices, and its `voice_search`, such as `warm
british narrator`, finds others.

## How to run a generation

1. **Put the inputs in the workspace.** Every image, video or audio input must be a file first
   (see the `rendermate-files` skill).
2. **Write the prompt** for video: describe the shot's subject, action, setting, camera, light and
   mood in plain sentences. Refer to reference inputs as the tool's schema says, such as `@Image1`
   for the first `reference_image`.
3. **Draft video first.** With `draft: true`, a Seedance tool makes a low-resolution draft that
   the organization pays less for. Show it to the user. Once they like it, call it again with `from_draft: "<draft generation
   id>"` and no prompt or inputs for the full shot: it uses the draft's.
4. **Start it** with an `output` such as `launch/shot.mp4`. Rendermate saves any other files the
   model makes next to it, such as `launch/shot.last_frame.png`.
5. **Wait for it.** `get_generation` with its `id` until `status` is `succeeded`, `failed` or
   `cancelled`. On each call, Rendermate waits up to 45 seconds for it to finish, so call again
   right away without pausing. Video takes minutes. A model on Rendermate's own GPUs is
   `queued` until a worker takes it, then its `progress` says how many of the video's frames it
   has been through and about how many seconds are left: while `frames` rises, it's working.
   Tell the user it's running and check back rather than starting another one.
   `list_generations` finds it again if you lost its `id`.
6. **Show it.** The generation's `outputs` list the files the model made. Use them in a `.rmate` file
   (see the `rendermate-rmate` skill), look at a video it made with
   `get_file_frames`, or call `get_file` for a download URL.

## Measuring audio and video

Analysis models save one JSON data file of measurements instead of media, so you can cut and
place things from data instead of guessing. Pick the model's tool for what you need, such as
`rendermate/audio-levels` for loudness and silences, `snakers4/silero-vad` for speech,
`rendermate/beats` for beats, `transnet/transnet-v2` for shots, `opencv/yunet` for faces,
`paddlepaddle/pp-ocrv4` for on-screen text or `google/siglip-base` with a `prompt` to find a
moment, whose tools are `create_generation__rendermate__audio_levels` and so on.
The file's `$schema` URL describes its fields, as does `get_model` where your tools have it. When
it succeeds, read the file with `get_file`, passing `json_path`, a path in jq's syntax such as
`.summary`, `.silences` or `.silences[0].start`, for just that part as plain JSON; read without
it, the file comes a window of lines at a time, with the line each field starts on. Every time in it is seconds of the source. Each call is billed for the work, so
measure only the range you need with `start` and `end`, and keep the file to read again instead of
measuring again. `rendermate/lip-sync` takes no `start` or `end`: it reads the whole video, and
needs one large face on screen for 8 seconds or more at a stretch, as in a talking head. Without
one, it gives no `offset` and says why in the generation's `warnings`.

A silence in `rendermate/audio-levels` is quieter than the room, so speech over music or room
noise has none, and the generation warns when its threshold is at or below the noise floor. For
pauses in speech there, use `snakers4/silero-vad`, which gives the `speech` stretches to cut
between, or a transcript's word timings. Read a generation's `warnings` before you edit from its
data file.

## Video params worth knowing

- `duration`: seconds, within the model's range
- `resolution`: `480p` to `4k`, as the model allows
- `ratio`: `16:9`, `9:16`, `1:1`, … or `adaptive`
- `generate_audio`: sound in sync with the picture
- `return_last_frame`: also save the last frame, so you can pass it as the next clip's
  `first_frame` for a continuous sequence of shots
- `seed`: with the same seed and inputs, the model makes a similar result

## Cost and care

- The user's organization pays for every generation. It pays the most for video, and
  more for longer, higher-resolution clips. Confirm the model, duration and resolution with the
  user before a full-quality video, and draft first when you can.
- `cancel_generation` asks the provider to stop. If the provider already started, it may finish,
  and the organization still pays for it. Ask before canceling.
- If the path in `output` is taken, the call fails with `file.name_taken` unless you pass
  `overwrite: true`. Ask before overwriting.
- When a generation fails, its `error` says why. Report it plainly. If the provider rejects a
  prompt under its content rules, write a different prompt instead of retrying.
- Only upload images and videos of people who have consented to appear in AI-generated video.
- Only use images, videos, recordings and voices the user has the right to use.
