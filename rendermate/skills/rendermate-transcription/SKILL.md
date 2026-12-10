---
name: rendermate-transcription
description: Covers transcribing recordings in a Rendermate workspace into text with word timings and speakers, with a transcription model's own tool (create_generation__elevenlabs__scribe-v2, create_generation__assemblyai__universal-2 or create_generation__nvidia__parakeet-tdt-0_6b-v3), get_generation, list_generations, list_assets and get_asset. Use when the user wants a transcript, subtitles or captions text, show notes, a summary or quotes from a video or audio file, or word timings to cut a video by what was said.
---

# Transcribing with Rendermate

A transcription is a generation. You pass the recording as an asset, and Rendermate saves the
transcript as a new asset, `transcript.json`.

## How to transcribe a recording

1. **Have the recording as an asset.** If it isn't one yet, import or upload it first (see the
   `rendermate-assets` skill). You can pass a video file, and the model transcribes its sound.
2. **Start it.** Call `create_generation__elevenlabs__scribe-v2` with the arguments below.
   `create_generation__assemblyai__universal-2` and
   `create_generation__nvidia__parakeet-tdt-0_6b-v3` take the same ones:
   - `audio`: the recording's asset name
   - `speakers: true` for an interview, meeting or anything with more than one voice, and
     `speakers_expected` when the user says how many
   - `language`, such as `en`, when the user names it. Without it, the model detects the language.
   - `output`: where to save it, such as next to the recording at
     `interviews/ceo.transcript.json`. Without it, Rendermate saves the
     transcript under `generations/<id>/`.
   - another model's tool only when the user asks for one, or when the first failed (step 3)
3. **Wait for it.** It returns a generation. Call `get_generation` with its `id` until
   `status` is `succeeded`, `failed` or `cancelled`. On each call, Rendermate waits up to 45
   seconds for the transcription to finish, so call again right away without pausing. A
   transcription usually takes a fraction of the recording's length. If it's still running after
   a few checks, tell the user and offer to check again.
   - When it `failed`, its `error` says why. If the error names the model's provider, such as
     `no provider took it (…)` or `assemblyai: …`, try another model's tool once. If that fails too, tell the user. An empty
     `usage` means the provider reported no usage.
4. **Read it.** The generation's `outputs` list the transcript asset. Call `get_asset` on it
   for a `download_url`. If you can make web requests, fetch that URL to read the JSON.

The user's organization pays credits for each transcription, by the length of the audio. Before
you transcribe a recording, look for an earlier transcript, so the organization doesn't pay twice.
Check `list_generations` for a transcription of the same asset, and `list_assets` in the
recording's folder.

## What the transcript contains

```json
{
  "language": "en",
  "duration_ms": 61450,
  "text": "Welcome to launch week. …",
  "words": [
    {"text": "Welcome", "start_ms": 120, "end_ms": 480, "speaker": "A", "confidence": 0.98}
  ]
}
```

- `text` is the whole transcript. `words` has every word in order, with its times in
  milliseconds from the start of the recording.
- `speaker` appears when you passed `speakers: true`: a label such as `A` or `B`, not a name. Ask the user
  who is who before naming speakers.
- `confidence` (0 to 1) appears when the model scores words.

## Using the transcript

- **Quotes and summaries**: work from `text`, and cite times from `words` so the user can find them.
- **Captions**: group `words` into lines of a few words, each from the first word's `start_ms` to
  the last word's `end_ms`.
- **Cutting by what was said**: find the words to keep, and use their `start_ms` and `end_ms`
  for the clip's `sourceIn` and duration in a document, divided by 1000, since a document's
  times are seconds (see the `rendermate-documents` skill). Leave 100 to 200 ms around each cut
  so the cut doesn't clip words.
- Report what the transcript says. Where it's unclear, say so. Don't fill gaps or fix words you
  can't hear.
