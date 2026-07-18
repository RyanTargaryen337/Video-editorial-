# DaVinci Resolve MCP — Setup Guide

Connects Claude (Claude Desktop) to DaVinci Resolve Studio using
[barckley75/resolve-claude-mcp](https://github.com/barckley75/resolve-claude-mcp).

Status of this setup (verified 2026-07-18 in a clean environment):

- `git clone` + `uv sync` installs cleanly (37 packages, Python 3.10+ works; tested on 3.11)
- The server starts and registers **53 tools** (project navigation, media pool, timeline,
  color grading, Fusion, AI/Neural Engine features, rendering, transcription, screenshots,
  and arbitrary Resolve Python code execution)
- The only remaining steps are local ones — they must be done **on the computer where
  DaVinci Resolve Studio and Claude Desktop run** (an AI cloud session cannot reach
  Resolve on your machine)

## Prerequisites

- **DaVinci Resolve Studio** 18.0+ (the free version has limited scripting support)
- **Claude Desktop**
- **uv** package manager:
  - macOS: `brew install uv`
  - Windows (PowerShell): `powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"`

## Step 1 — Clone and install (on your machine)

```bash
git clone https://github.com/barckley75/resolve-claude-mcp.git
cd resolve-claude-mcp
uv sync
```

Note the absolute path of the cloned folder — you need it in Step 2.
On macOS/Apple Silicon you can add local Whisper transcription with `uv sync --all-extras`.

## Step 2 — Register the server with Claude Desktop

Edit the Claude Desktop config file:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Windows: `%APPDATA%\Claude\claude_desktop_config.json`

Use `claude_desktop_config.example.json` in this folder as a template. Replace
`/ABSOLUTE/PATH/TO/resolve-claude-mcp` with your clone path. If the file already
contains an `mcpServers` object, add the `"resolve"` entry inside it rather than
creating a second one.

Tip: if Claude Desktop can't find `uv`, use its full path (`which uv` on macOS —
typically `/opt/homebrew/bin/uv` with Homebrew; `where.exe uv` on Windows).

## Step 3 — Enable scripting in Resolve

DaVinci Resolve → **Preferences → General → External scripting using → Local**

## Step 4 — Restart Claude Desktop

Fully quit (⌘Q on macOS) and reopen. The Resolve tools appear under the tools
(hammer) icon as server **"resolve"**.

## Step 5 — Verify

With Resolve Studio running and a project open, ask Claude:

> "What project do I have open in Resolve?"

If it fails, check the MCP log:

- macOS: `tail -f ~/Library/Logs/Claude/mcp-server-resolve.log`

## Troubleshooting quick reference

| Symptom | Fix |
|---|---|
| "Could not connect to DaVinci Resolve" | Resolve Studio must be running; scripting enabled (Step 3); check `RESOLVE_SCRIPT_LIB` path |
| "Failed to import DaVinciResolveScript" | `PYTHONPATH` must point at the Blackmagic `Scripting/Modules/` folder |
| Tools missing in Claude Desktop | Restart Claude Desktop after config edits; verify `uv --version` works |
| `screenshot` tool fails (macOS) | System Settings → Privacy & Security → Screen Recording → allow Claude Desktop |

## Safety notes

- This is a third-party, experimental integration — **work on project backups**, not
  production projects.
- `execute_resolve_code` runs arbitrary Python with filesystem access — review tool
  calls before approving them.
- The `screenshot` tool sends captured images to the AI provider — mind NDAs and
  anything else visible on screen.
