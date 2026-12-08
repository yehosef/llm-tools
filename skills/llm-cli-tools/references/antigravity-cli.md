# Antigravity CLI Reference (`agy`)

Google's terminal coding agent — the successor to Gemini CLI for **individual accounts** (free, Google AI Pro, Google AI Ultra), which lost Gemini CLI access on June 18, 2026. Its model catalog depends on the account and sign-in method (see Available Models); the individual account tested on Dec 8, 2026 lists only Gemini 4 Hydrogen.

**Audited against:** Antigravity CLI `1.5.10` (`agy --version`) with a signed-in individual account on Dec 8, 2026 — flags from local `--help`; headless invocation, JSON output, stdin behavior, `@file` handling, model list and image generation verified live. The CLI updated itself to `1.5.25` later the same day; on `1.5.25` the model list, a basic headless prompt and the stdin check gave the same results, and the rest was not re-run.

## Installation

```bash
# Official installer (macOS/Linux)
curl -fsSL https://antigravity.google/cli/install.sh | bash

# Homebrew (installs binary as `agy`)
brew install --cask antigravity-cli

# Self-update (brew-installed builds can lag; update in place)
agy update
```

Windows: `irm https://antigravity.google/cli/install.ps1 | iex`. Installer flags: `--skip-aliases`, `--skip-path`.

## Authentication

- Run `agy` with no arguments — it tries silent auth via the OS keyring (macOS Keychain etc.), else opens a browser for Google sign-in.
- Over SSH: prints an authorization URL; paste the code back into the terminal.
- No API-key mode — auth is tied to your Google account and its Antigravity quota.

## Non-Interactive Usage

```bash
# Print mode - execute and exit
agy -p "Your prompt here"

# Model + effort selection (a slug that already ends in -high/-low conflicts with --effort)
agy -p "prompt" --model gemini-4-hydrogen-medium
agy -p "prompt" --effort high   # bare --effort applies to the selected model

# JSON output (single object: conversation_id, status, response, duration_seconds, num_turns, usage, ...)
agy -p "prompt" --output-format json

# Structured output with schema (string or file path)
agy -p "List 3 bugs" --json-schema schema.json

# Streaming events for CI (init / step_update / result, one JSON per line)
agy -p "prompt" --output-format stream-json

# Continue most recent conversation / resume by ID
agy -c "Follow-up question"
agy --conversation <id> "Follow-up"

# Plan mode (read-only), auto-accept edits, or Auto mode
agy -p "prompt" --mode plan
agy -p "prompt" --mode accept-edits
agy -p "prompt" --mode auto

# Driver mode: NDJSON prompts on stdin, one turn each (requires --output-format stream-json)
agy -p --input-format stream-json --output-format stream-json

# Per-session settings override, never saved
agy -p "prompt" --settings '{"key":"value"}'
```

Headless runs are stateless by default; the JSON output's `conversation_id` feeds `--conversation` for resumption. Non-zero exit on failure; a rejected `--model`/`--effort` combination returns `status` `ERROR` with the message in `error`. `--print-timeout` cutting a turn short exits with code `3` (changelog). An unknown `--conversation` ID exits non-zero (changelog).

### ⚠️ No stdin support (re-verified Dec 8, 2026)

**`agy -p "prompt" < file` does NOT work** — piped/redirected stdin is silently ignored (a test asking what stdin contained answered `NOSTDIN`; the 1.1.1 changelog says the CLI no longer reads stdin when a prompt flag is given), unlike Gemini, Codex, and Claude. The generic `tool "prompt" < file` pattern from the other references does not apply. Feed files via `@file` references instead:

```bash
# ✗ WRONG — agy never sees file.py
agy -p "Review this code:" < file.py

# ✓ RIGHT — @file reference
agy -p "Review @file.py"
```

### Headless permissions (Dec 8, 2026)

Since 1.5.7 the default `Agent Mode` is Auto, including `-p` runs: file reads and edits and safe commands are approved without prompting. A plain `agy -p "What is the secret word in @f.txt ?"` read the file with no extra flags on 1.5.10. The Aug 2026 finding that `@file` reads were auto-denied applied to 1.1.9 and no longer reproduces. Where Auto mode is unavailable (for example no terminal sandbox), tools fall back to Default and are soft-denied in headless mode (Aug 2026 behavior, not re-tested). For those cases, either:

- Add allow-rules under `permissions.allow` in `~/.gemini/antigravity-cli/settings.json` (e.g. `read_file(<target>)`), or
- Pass `--dangerously-skip-permissions` (pair with `--sandbox` to keep terminal restrictions on).

## All Options

| Flag | Description |
|------|-------------|
| `-p, --print, --prompt` | Run a single prompt non-interactively and print the response |
| `-i, --prompt-interactive` | Run an initial prompt, then stay interactive (same meaning as Gemini's `-i` — **not** an image flag) |
| `--model <slug>` | Model for the session (stable slugs since 1.1.5; list via `agy models`) |
| `--effort <level>` | Reasoning effort: `low`, `medium`, `high`, `xhigh`, `max` (conflicts with a model slug that already carries an effort suffix) |
| `--agent <agent>` | Agent for the session (list via `agy agents`) |
| `--output-format <fmt>` | Print-mode output: `text` (default), `json`, `stream-json` |
| `--input-format <fmt>` | Print-mode input: `text`, `stream-json` (NDJSON on stdin, one turn per line; requires `--output-format stream-json`) |
| `--json-schema <str\|file>` | Enforce structured output (for stream-json, applies to final result) |
| `-c, --continue` | Continue the most recent conversation |
| `--conversation <id>` | Resume a conversation by ID |
| `--print-timeout <dur>` | Max wait in print mode (default `0s`: wait until the turn completes) |
| `--mode <mode>` | Agent execution mode: `accept-edits`, `auto`, `plan` |
| `--sandbox` | Run with terminal sandbox restrictions |
| `--dangerously-skip-permissions` | ⚠️ Auto-approve all tool permission requests |
| `--add-dir <dir>` | Add a directory to the workspace (repeatable) |
| `--log-file <path>` | Override CLI log file path |
| `--settings <json\|file>` | Session-only settings.json keys, inline or as a file path; never saved |
| `--disable-slash-commands` | Disable slash command and skill expansion in print mode |
| `--project <id\|name>` / `--new-project` | Select or create a project for the session |
| `--remote-agent` / `--remote-control` | Run on remote agents / create a remote connection on startup |

## Subcommands

```bash
agy models       # List available models (requires sign-in)
agy agents       # List available agents (alias: agent)
agy plugin       # list / import / install / uninstall / enable / disable / validate / link (alias: plugins)
agy mcp          # add / remove / list / enable / disable
agy acp          # Agent Client Protocol stdio server
agy remote-control  # start / status / stop daemon
agy mic-serve    # serve this machine's microphone to a CLI on another host
agy update       # Update CLI in place
agy changelog    # Release notes
agy install      # Configure PATH/shell settings
```

## Available Models

The catalog depends on the account. Live `agy models` output on this machine (individual account, `1.5.10`, Dec 8, 2026) lists only Gemini 4 Hydrogen:

```
gemini-4-hydrogen-high / -xhigh / -medium / -low
```

`agy -p "/model"` prints the default: `gemini-4-hydrogen-high`. The old slugs (`gemini-3.6-flash-high`, `gemini-3.5-flash-*`, `gemini-3.1-pro-*`, `claude-*`, `gpt-oss-*`) are now rejected with `invalid model selection ... not recognized`, followed by the available list. Per the changelog, Gemini 4 Carbon, Neon and Argon and Gemini 3.8 Flash appear with a `GEMINI_API_KEY` or Application Default Credentials sign-in, and Claude Opus 5.5 / Sonnet 5.5 appear only for ADC sign-in when the Google Cloud project can use them. Gemini 4 Hydrogen has a 1,048,576-token window and 65,536 default output tokens (Gemini API model page).

## Quotas

- Individual tiers get a **weekly compute allowance** (replacing Gemini CLI's old 1,000 req/day), split into per-model quotas.
- `/usage` (alias `/quota`) in an interactive session opens a TUI showing remaining requests/tokens per model.

## Permission Modes

Set via `/config` interactively:

- `request-review` - Prompt for approval (default, **recommended**)
- `proceed-in-sandbox` - Auto-execute in an isolated container
- `always-proceed` - ⚠️ Fully autonomous
- `strict` - Read-only

Settings persist in `~/.gemini/antigravity-cli/settings.json`. Since 1.5.7 the default mode is Auto, which approves edits and safe commands and prompts before irreversible actions. The `/config` mode names above date from the Aug 2026 audit and are unverified.

## Multimodal

- `@file` references in prompts attach files, including images (e.g. extract data from `.png` invoices) — same pattern as Gemini CLI. Exact modality limits (audio/video) are not formally documented for `agy`; verified support is text and images.
- Image generation works headlessly. Since 1.2.16 the agent hands image requests to a built-in `image-generator` subagent. Test on 1.5.10: `agy -p "Generate a small PNG image of a red circle ... save it as circle.png"` ran about 43 s and wrote a valid PNG (the agent resized it to 128x128 with `sips`). The image model ID is not exposed in the output. No audio/video generation is documented.

## MCP & Plugins

- MCP servers supported, including OAuth-authenticated ones (Salesforce, Atlassian, ...); servers initialize in parallel.
- `agy plugin install ...` manages plugins.

## Interactive Extras

- Slash commands: `/help`, `/model`, `/effort`, `/config` (`/settings`), `/usage` (`/quota`), `/artifact`, `/quit`
- `!` in the message box toggles shell mode.

## Troubleshooting

- **"Please sign in to view available models"**: run `agy` with no args to trigger the sign-in flow.
- **Gemini CLI `IneligibleTierError`**: expected for individual accounts since June 18, 2026 — Antigravity CLI is the replacement path.
- **Stale binary from brew**: the cask can trail releases; `agy update` self-updates.

## Role in Multi-Model Orchestration

Use `agy` as the **Gemini-family lane for individual (non-enterprise) accounts** — the other references' `gemini -p` patterns map to `agy -p` with flag changes (`-o json` → `--output-format json`; no `--approval-mode`, use `--mode`/`--sandbox`). Caveats:

- **No stdin** — replace `< file` patterns with `@file` references (see headless permissions above). This breaks drop-in reuse of the parallel/consensus snippets in SKILL.md; adapt them per tool.
- Weekly quota makes it a poor choice for high-volume automated loops.
- Claude and GPT-OSS models are absent from the individual-account catalog (Dec 8, 2026); route Claude and GPT work to `claude`/`codex` directly.
