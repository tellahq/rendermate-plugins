# Rendermate

Rendermate makes, edits, hosts and shares videos. Its MCP server lets an AI model work in your
Rendermate workspace with your permissions.

This plugin connects Claude, ChatGPT or Codex to Rendermate's MCP server and adds skills that
teach the model to use it.

With it, the model can:

- import and upload files into your workspace, and organize them in folders
- create and edit `.rmate` video compositions (cut and trim clips, add titles, images, music and transitions) and other text files, with every change kept as a numbered version you can go back to
- render a still frame of any moment to check an edit
- share a video as a link with a page, an embed and an HLS stream, and export it as an MP4 or M4A
- transcribe recordings, with word timings and speaker labels

## How the plugin connects

In Claude, the plugin connects to `https://api.rendermate.com/mcp/anthropic`, where Rendermate
offers only its transcription and measurement models, each with its own tool, such as
`create_generation__elevenlabs__scribe_v2` and `create_generation__rendermate__audio_levels`. In
ChatGPT and Codex, it connects to `https://api.rendermate.com/mcp/openai`, with a tool for each
model.

The first time the model uses it, you sign in with your Rendermate account and connect it to
your workspace. The model can do only what you can do with your role in that workspace. In
Claude Code, you can also connect with an API key, as [Connect your agent](https://rendermate.com/docs/setup)
shows.

## What it sends and where

The plugin runs no code on your machine. It contains skills (instructions for the model) and the
address of Rendermate's MCP server. The model sends tool calls, with the arguments it chooses,
to `api.rendermate.com`, and Rendermate carries them out in your workspace. Files you upload go
to Rendermate's storage through upload URLs that Rendermate gives the model. Rendermate downloads
imports from the URL you give. For a transcription, Rendermate sends the recording's audio to the
transcription provider the model uses. In ChatGPT and Codex, Rendermate sends a generation's
prompt and input files to the model's provider.

Your organization pays Rendermate from its prepaid balance for rendering, playback, storage, transcription and
generation.

## Skills

| Skill | What it covers |
| --- | --- |
| `rendermate` | The workspace, which tool fits which goal, errors, long-running calls and the balance |
| `rendermate-blender` | Building, checking and rendering Blender scenes, and compositing CG into real footage |
| `rendermate-files` | Importing, uploading, listing, moving and deleting files |
| `rendermate-rmate` | Making and editing `.rmate` videos, versions, aliases and forks |
| `rendermate-sharing` | Previews, links, embeds, HLS streams and exports |
| `rendermate-transcription` | Transcripts with word timings and speakers |
| `rendermate-generation` | In ChatGPT and Codex: video, voice-overs, sound effects, music, dubbing and cutouts |

## Support

Docs: [MCP server](https://rendermate.com/docs/mcp/overview). Help:
[support@rendermate.com](mailto:support@rendermate.com).
