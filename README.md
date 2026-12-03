# hermes-pi

Delegate coding, refactoring, and read-only code review tasks from [Hermes Agent](https://github.com/NousResearch/hermes-agent) to [Pi](https://pi.dev) (`@earendil-works/pi-coding-agent`, the `pi` command).

Zero Python code, zero background processes, and zero extra MCP servers — packaged as a **Portable Agent Plugins v1** skill bundle (`plugin.json` + `skills/pi/SKILL.md`) that runs cross-platform across Linux, macOS, and Windows through Hermes's native `terminal` and `process` tools.

## What It Covers

- **Headless one-shot tasks (`pi -p`):** bounded implementation, tests, `@file` / `@image` attachments, `--no-session`, and `--` prompt terminator
- **Structured JSONL output (`--mode json`):** machine-readable event streams for automation
- **Read-only & untrusted checkout scoping:** `--tools read,grep,find,ls --no-approve --no-extensions --no-mcp` (since Pi has no interactive permission prompts when `bash`/`edit`/`write` are enabled)
- **Non-interactive auth checks:** `pi auth check --provider <p> --json` (explicitly avoids `--credentials` so secrets stay out of transcripts)
- **Interactive background sessions:** `pty=true` multi-turn sessions via Hermes `process` (`submit`, `poll`, `log`, `kill`)
- **Session continuation & forking:** `--continue`, `--session`, `--fork`

## Install

### Option 1 — Portable Agent Plugin (Recommended)

```sh
hermes plugins install shroomgaze/hermes-pi --enable
```

`--enable` installs and turns the plugin on in one step; without it, install prompts `Enable now? [y/N]` and a non-interactive run leaves the plugin disabled.

Once enabled, the skill is available as `hermes-pi:pi` via `skills_list` / `skill_view`.

### Option 2 — Skills Hub / Custom Tap

```sh
hermes skills tap add shroomgaze/hermes-pi
hermes skills install shroomgaze/hermes-pi/pi
```

Or install the single skill directly:

```sh
hermes skills install shroomgaze/hermes-pi/skills/pi
```

## Prerequisites

1. Install Pi (`@earendil-works/pi-coding-agent`, Node.js `>= 22.19.0`):
   ```sh
   npm install -g --ignore-scripts @earendil-works/pi-coding-agent@1.7.0
   ```
   (Or use the OS installers at [pi.dev](https://pi.dev).)
2. Configure at least one model provider (`pi auth login <provider>` or set `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, `OPENROUTER_API_KEY`, etc.).

## License

MIT
