# Rendermate plugins

Rendermate is a video rendering API with AI video generation, audio, storage and playback behind
one API key. This repository holds Rendermate's plugin for Claude Code, which connects Claude to
Rendermate's MCP server and adds skills that teach it to upload, edit, share, export and
transcribe video in your Rendermate workspace. [The plugin's README](rendermate/README.md) says
what it can do and what it sends where.

## How do I install the Rendermate plugin in Claude Code?

Add this repository as a plugin marketplace, then install the plugin from it:

```
/plugin marketplace add tellahq/rendermate-plugins
/plugin install rendermate@rendermate
```

The first time Claude uses a Rendermate tool, you sign in with your Rendermate account in the
browser and pick the workspace it works in. To connect with an API key instead, see
[Connect Claude Code](https://rendermate.com/docs/mcp/claude-code).

## What's in this repository?

| Folder | What it is |
| --- | --- |
| `rendermate/` | The plugin: the MCP server's address and the skills for assets, documents, sharing and exports, and transcription |
| `rendermate-generation/` | A skill for AI video, voice-overs, sound effects, music and dubbing, which the plugin for ChatGPT and Codex carries |
| `.claude-plugin/marketplace.json` | The Claude Code marketplace that lists the plugin |
| `build` | Builds the plugin's ZIP packages |

The skills and manifests are MIT-licensed (`LICENSE`).

## Where do I get help?

Docs: [rendermate.com/docs](https://rendermate.com/docs/mcp/overview). Help:
[support@rendermate.com](mailto:support@rendermate.com).
