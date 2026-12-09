# Plugins

Rendermate's agent plugins package skills that teach a model to use the MCP server
(`crates/api/src/mcp.rs`) with the server's address, for Claude and for OpenAI's plugin directory
(ChatGPT and Codex).

| Folder | What it is |
| --- | --- |
| `rendermate/` | The main plugin, with the MCP server and the skills for assets, documents, sharing and exports, and transcription |
| `rendermate-generation/` | The generation skill, which only the OpenAI package carries |
| `.claude-plugin/marketplace.json` | A Claude Code marketplace listing `rendermate` |
| `LICENSE` | MIT, for the skills and manifests |
| `build` | Builds the ZIPs into `target/plugins/` |

`rendermate/` holds two manifests side by side, read by different hosts:

- `.claude-plugin/plugin.json` and `.mcp.json`: Claude (Claude Code, claude.ai and Cowork, and
  Anthropic's directory, which reads the folder from GitHub).
- `plugin.json` and `mcp.json`: the portable Agent Plugins format, with OpenAI's listing, review
  test cases and release notes under `extensions.com.openai`. OpenAI's directory takes it as a
  ZIP: `plugins/build` makes `target/plugins/rendermate-chatgpt.zip`, which also carries
  `rendermate-generation`'s skill. To verify the MCP server's domain, OpenAI reads
  `https://api.rendermate.com/.well-known/openai-apps-challenge`. `icons()` in
  `crates/api/src/mcp.rs` serves the token from OpenAI's dashboard there.

Claude connects to `https://api.rendermate.com/mcp/anthropic`, where the only model tool is
`transcribe_recording`, because Anthropic's directory doesn't accept AI video or audio generation. OpenAI's package
connects to `https://api.rendermate.com/mcp/openai`, with a tool per kind of model, because
OpenAI's reviewers want each operation as its own tool (`Models` in `crates/api/src/mcp.rs`).

Each skill is `skills/<name>/SKILL.md`, with `name` and `description` front matter. A
model reads the description to decide when to load the skill, so the description says what the skill covers, names every tool
its body uses and lists the user goals it covers.

The manifests (`marketplace.json`, both `plugin.json` files) and the Slack app's manifest open
with Rendermate's product sentence, word for word as `PRODUCT_LONG` in `web/src/lib/site.ts`.

## Keeping skills in step with the tools

The skills name tools, arguments, result fields and error codes. When a tool's name, arguments,
results or errors change in `mcp.rs` (or the operation behind it), update the skills that mention
it in the same commit: `rg -l '<tool name>' plugins/`. Raise `version` in both manifests for
a release.

## How to check the plugins

```bash
claude plugin validate --strict plugins/rendermate
claude plugin validate plugins          # the marketplace
plugins/build                           # the ZIPs
```

To try the Claude plugin: `claude --plugin-dir plugins/rendermate`, or upload
`target/plugins/rendermate-claude.zip` in claude.ai under Customize → Plugins. To try the OpenAI
package in Codex, list the unzipped package in a local marketplace (`.agents/plugins/marketplace.json`)
and run `codex plugin marketplace add <folder>` and `codex plugin add rendermate@<marketplace>`.
