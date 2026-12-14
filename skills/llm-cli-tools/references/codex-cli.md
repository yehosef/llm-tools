# Codex CLI Reference

## Installation

See [README.md](../../../README.md#prerequisites) for installation instructions.

Quick: `brew install --cask codex` (installs `/opt/homebrew/bin/codex`) or `npm install -g @openai/codex`

**Audited against:** Codex CLI `0.177.4` (Homebrew cask) on December 14, 2026: live `--help`, model catalog via `codex debug models`, live calls on `gpt-6.3-astra`, `gpt-6.2-astra` and `gpt-6-luna`, the `-i` argument order, three parallel runs, and the error records of the Dec 13 runs in `~/.codex/sessions/`. Docs, prices and the detailed image tests are from the Dec 8 audit (`0.172.0`–`0.174.0`).

## Authentication

- `codex login` - ChatGPT OAuth (Plus, Pro, Business, Team, Edu, Enterprise)
- `codex login --device-auth` - Device code flow
- `codex login --with-api-key` - Read API key from stdin
- `codex login status` - Check auth status
- `codex logout` - Remove credentials
- CI: set `CODEX_API_KEY` for non-interactive runs
- Config: `credential_store` = `file` (default) | `keyring` | `auto`

## Non-Interactive Usage

```bash
# Execute prompt non-interactively
codex exec "Your prompt here"
codex e "Your prompt here"  # alias

# With specific model
codex exec -m gpt-6.2-sol "prompt"
codex exec -m gpt-6-luna "prompt"

# With stdin file content (appended as <stdin> block)
codex exec "Review this code:" < file.py

# Read-only analysis (safest)
codex exec -s read-only "Analyze the architecture of this codebase"

# Allow workspace edits explicitly
codex exec --sandbox workspace-write "prompt"

# With image input — prompt BEFORE -i (-i takes multiple values and would swallow the prompt)
codex exec "What's in this image?" -i screenshot.png
codex exec --image=screenshot.png "What's in this image?"   # = form is also safe

# Live web search: --search is a GLOBAL flag — it must come BEFORE `exec`
codex --search exec "What changed in Django 6.1?"
codex exec -c web_search='"live"' "What changed in Django 6.1?"   # equivalent

# Structured output: JSON Schema in, final message to a file
codex exec --output-schema schema.json -o result.json "Find bugs:" < code.py

# Code review of the current repo (dedicated subcommand)
codex exec review --uncommitted
codex exec review --base main

# Resume / fork a non-interactive session
codex exec resume --last "Now check the tests"
codex exec fork <session-id> "Try a different approach"

# Ignore user config or rules (useful for isolated CI runs)
codex exec --ignore-user-config --ignore-rules "prompt"
```

⚠️ **Stdin gotcha:** `codex exec` reads stdin whenever stdin is not a terminal, and waits for it to close. If the caller's stdin is a pipe that stays open, Codex sits there until it closes (verified: `sleep 20 | codex exec "…"` took 20s longer). When you are not feeding input, add `< /dev/null`. Claude `-p` behaves the same way.

⚠️ **Untrusted directories (since 0.169).** In a directory Codex has not been told to trust, a non-interactive run ignores the project's own config and MCP servers, even with `--sandbox workspace-write`. Pass `--trust` once to save trust for the project. Plain prompts, reviews of stdin and image generation work without it.

⚠️ **Run heavy jobs one at a time.** On Dec 13, 2026, nine `gpt-6.2-astra` runs started in batches of two or three in the same minute (right after a usage-limit reset) each hung about 207 seconds and then failed with `workspace routing discovery timed out` (`codex_error_info: "other"`). Three parallel short `gpt-6-luna` text runs on Dec 14 all finished in 8 seconds, so the trigger is not plain concurrency; the exact cause is unknown. Rule: run image jobs and long frontier-model jobs sequentially; parallel runs of *different* tools (Codex + Claude + agy) are fine. Give each run a timeout of at least 5 minutes, and on this error rerun the job alone.

⚠️ **Usage limit.** A run over the limit fails with `codex_error_info: "usage_limit_exceeded"` and a message like `You've hit your usage limit. … try again at 5:27 PM.` (local time, no date). Check before a batch, and after any failure:

```bash
# Codex's last message or error, from a --json log
jq -r 'select(.type=="turn.failed" or .type=="error") | (.error.message // .message)' "$LOG"
# Current limits: newest session file has a rate_limits block (not in the --json stream)
f=$(ls -t ~/.codex/sessions/*/*/*/rollout-*.jsonl | head -1)
grep -o '"rate_limits":{[^}]*}[^}]*}' "$f" | tail -1   # primary = 5-hour window, secondary = weekly
date -r <resets_at>                                     # epoch seconds → local time (macOS; GNU: date -d @<n>)
```

`used_percent` near 100 on either window means wait until its `resets_at`. The JSONL event type of a limit failure in `--json` output was not captured live; the jq line above covers both `turn.failed` and `error`.

⚠️ **`codex exec` never prompts for approval.** It runs with approval policy `never`: anything the sandbox doesn't allow fails and the failure goes back to the model. `-a/--ask-for-approval` is not accepted by `codex exec` (only by the interactive `codex`). Use `--approve-for-me` to send approval requests to an automatic reviewer model instead.

## All Options

### Flags accepted by both `codex` and `codex exec`

| Flag | Short | Description |
|------|-------|-------------|
| `--model <model>` | `-m` | Model to use |
| `--sandbox <mode>` | `-s` | `read-only`, `workspace-write`, `danger-full-access` |
| `--approve-for-me` | | Send approval requests to an automatic reviewer model (`codex-auto-review`); uses the `workspace-write` sandbox |
| `--dangerously-bypass-approvals-and-sandbox` | | Skip all confirmation prompts and sandboxing. ⚠️ Only for externally sandboxed environments. |
| `--dangerously-bypass-hook-trust` | | Run enabled hooks without persisted trust. Only for automation that already vets hook sources. |
| `--image <file>...` | `-i` | Attach image(s); takes several values (comma-separated or repeated). Put the prompt **before** `-i` or use `--image=file` |
| `--cd <dir>` | `-C` | Set working directory |
| `--add-dir <dir>` | | Additional writable directories |
| `--worktree` | | Run the session in a new managed git worktree |
| `--config <key=value>` | `-c` | Override config values (repeatable; value parsed as TOML) |
| `--profile <name>` | `-p` | Layer `$CODEX_HOME/<name>.config.toml` on top of the base config |
| `--oss` | | Use local open-source model provider |
| `--local-provider <provider>` | | `lmstudio` or `ollama` (pair with `--oss`) |
| `--enable <feature>` / `--disable <feature>` | | Force a feature flag on/off (repeatable) |
| `--strict-config` | | Error when config contains fields unknown to this CLI version |
| `--remote <addr>` | | Run against an existing app server (`ws://`, `wss://`, `unix://`); accepted by `codex exec` since 0.171 |
| `--remote-auth-token-env <var>` | | Env var holding the bearer token for `--remote` |

### Interactive-only flags (`codex`, not `codex exec`)

| Flag | Short | Description |
|------|-------|-------------|
| `--ask-for-approval <policy>` | `-a` | `on-request` (model decides when to ask) or `never`. `untrusted` and `on-failure` were removed. |
| `--search` | | Enable live web search. Also works for exec when placed before the subcommand: `codex --search exec …` |
| `--no-alt-screen` | | Inline TUI, preserves scrollback |
| `--no-daemon` | | Run without the shared background app-server |
| `--cloud` | | Open the session on Codex Cloud (0.174); `codex resume --cloud` reopens one |
| `--env <ENV_ID>` | | Saved Cloud environment for a new `--cloud` thread |

> **Removed:** `codex exec --full-auto` now errors (`unexpected argument`) — use `--sandbox workspace-write`. `--yolo` is not in this build's `--help`; use the long `--dangerously-bypass-approvals-and-sandbox` flag.

> **Approvals in `codex exec` (0.174):** a new run applies the approval policy set in config, and `resume` / `fork` inherit the session's saved policy and reviewer (release notes). Exec rejects any approval request at once, and when the thread is set to ask a human it prints `WARNING: This thread is configured to ask a human for approval` on stderr (seen live). The warning is harmless for read-only runs. To stop it, pass `-c 'approval_policy="never"'` or `-c 'approvals_reviewer="auto_review"'`. A resumed read-only session stays read-only (checked live).

### `codex exec` Additional Flags

| Flag | Short | Description |
|------|-------|-------------|
| `--json` | | JSONL event stream: `thread.started`, `turn.started`, `item.completed` (item types include `agent_message`, `command_execution`, `web_search`), `turn.completed`, `error` |
| `--output-last-message <file>` | `-o` | Write the final message to a file — simplest way to capture the answer |
| `--output-schema <file>` | | JSON Schema the final response must match (combine with `-o`) |
| `--ephemeral` | | Skip session persistence |
| `--skip-git-repo-check` | | Allow non-git directories |
| `--trust` | | Save trust for this project (enables its config and MCP servers in later runs); persists even with `--ephemeral` |
| `--thread-source <source>` | | Label the origin of a new or forked thread |
| `--cyber-access-program <program>` | | Request an experimental Cyber access program for this turn (`standard`, `daybreak_blue`, `daybreak_red`) |
| `--ignore-user-config` | | Do not load `$CODEX_HOME/config.toml` (auth still uses `CODEX_HOME`) |
| `--ignore-rules` | | Do not load user or project `.rules` files |
| `--color <mode>` | | `always`, `never`, `auto` |

```bash
# The session's thread id is the first event (needed for `resume` and for finding generated images)
codex exec --json "prompt" < /dev/null | jq -r 'select(.type=="thread.started").thread_id'

# Extract just the answer from the JSONL stream
codex exec --json "prompt" < /dev/null | jq -r 'select(.type=="item.completed" and .item.type=="agent_message") | .item.text'
```

## Commands

```bash
codex                  # Interactive TUI session
codex --cloud          # Start a chat on Codex Cloud (--env <ENV_ID> picks a saved environment)
codex exec "prompt"    # Non-interactive execution (alias: e)
codex exec resume      # Resume a non-interactive session (--last or <id>); restores its sandbox and working directory, takes no -s
codex exec fork <id>   # Fork a session into a new one
codex exec review      # Code review of the current repo (--uncommitted / --base / --commit)
codex review           # Same review, top-level form
codex login            # Authenticate
codex logout           # Remove credentials
codex resume           # Resume interactive session (picker; --last for most recent)
codex fork             # Fork interactive session (picker; --last for most recent)
codex agents           # Browse all agent sessions on the shared local app-server
codex queue --thread <id> --message "…"   # Queue a message for an existing session
codex archive | unarchive | delete        # Manage saved sessions
codex migrate-rollouts # Migrate legacy local sessions to paginated history
codex migrate-nfs-db   # Migrate SQLite databases to DELETE mode in place (experimental)
codex apply            # Apply latest diff from Codex agent (alias: a)
codex doctor           # Diagnose installation, auth, config, runtime
codex update           # Update Codex CLI
codex sandbox          # Run a command in the Codex sandbox
codex debug models     # Raw model catalog as JSON (slugs, efforts, context sizes)
codex features list    # Feature flags (enable/disable via --enable/--disable)
codex completion       # Shell completions (bash/zsh/fish/powershell/elvish)

# MCP servers Codex uses
codex mcp add <name> -- <command> [args...]   # stdio server
codex mcp add <name> --url <url>              # streamable HTTP server
codex mcp list | get | remove | login | logout

# Cloud tasks (experimental)
codex cloud exec | status | list | apply | diff

# Plugins
codex plugin add | list | remove
codex plugin marketplace add | list | upgrade | remove

# Desktop & servers
codex app              # Launch desktop app (macOS)
codex app-server       # Local app server (experimental)
codex exec-server      # Standalone exec-server (experimental)
codex remote-control start | stop | pair
```

`codex mcp-server` (running Codex itself as an MCP server) was removed in 0.154; the docs point to `codex app-server` instead.

## Sandbox Modes

- `read-only` - Can only read files (safest, **recommended** for review/analysis)
- `workspace-write` - Can write to the workspace
- `danger-full-access` - ⚠️ Full system access (avoid unless necessary)

## Available Models

**Current.** Live catalog on Dec 8, 2026 (`codex debug models`, CLI 0.174.0; re-checked on 0.177.4 on Dec 14, which adds `gpt-6.3-astra`), launch dates from OpenAI's launch posts and the Codex changelog, API list prices from OpenAI's pricing page.

| Model | Role | Reasoning efforts (default) | CLI context default | API price per 1M in/out |
|-------|------|-----------------------------|---------------------|-------------------------|
| `gpt-6.2-sol` | **Workhorse.** "Fast, go-to model for coding and everyday work" (Nov 17, 2026; account default from CLI 0.171 until `gpt-6.3-astra` took over, seen Dec 14) | low → max, **ultra** (default `low`) | 500K | $2 / $10 |
| `gpt-6.3-astra` | Newest Astra, in the catalog since CLI 0.177 (272K). **Availability on ChatGPT accounts varies:** on Dec 13, 2026 it failed with `model_not_found` ("not supported when using Codex with a ChatGPT account"); on Dec 14 the same Plus account ran it. Use it only with a fallback to `gpt-6.2-astra` | not checked | 272K | not checked |
| `gpt-6.2-astra` | Frontier tier, "most capable model for complex coding and professional work" (Nov 17, 2026) | low → max, **ultra** (default `low`) | 272K | $8 / $40 |
| `gpt-6.1-terra` | Efficient model for visual understanding and computer use (Oct 26, 2026) | low → max, **ultra** (default `low`) | 500K | $1 / $5 |
| `gpt-6-luna` | Fast and cheap: quick edits, subagents, high volume | low → max (default `medium`) | 272K | $0.10 / $0.50 |

- All take text + image input, support a `fast` speed tier ("2× speed, increased usage"), and work with ChatGPT and API-key auth.
- `ultra` = maximum reasoning **with automatic task delegation** to subagents (Sol, Terra and Astra).
- Plans: the pricing page lists the 6.2 models for Plus, Pro, Business, Enterprise and Edu (Enterprise and Edu after an admin enables them); the launch post leaves out Business. Free and Go get `gpt-6-luna` only.

**Previous generation, still listed:** `gpt-6.1-sol` ($2 / $10, 500K default), `gpt-6-astra` ($10 / $50), `gpt-6-sol`, `gpt-5.6-luna`. No retirement dates announced.
**Leaving:** `gpt-5.6-sol` and `gpt-5.6-terra` were removed from the model picker on Dec 2, 2026 and are hidden in the catalog; they still run when named in `config.toml`, and existing threads switch to `gpt-6.2-sol` / `gpt-6.1-terra` from Dec 23, 2026.
**Gone:** `gpt-5.5` (retired from Codex Oct 14, 2026), `gpt-5.4` / `gpt-5.4-mini`, `gpt-5.3-codex-spark`. A hidden `codex-auto-review` model backs `--approve-for-me` and the review subcommands.

**Without `-m`**, Codex uses the model in `~/.codex/config.toml` if one is set (on the audited machine: `gpt-5.6-terra`, which leaves on Dec 23), otherwise the account's recommended model. Pass `-m` whenever the model matters. The account default on Dec 14, 2026 (CLI 0.177.4, ChatGPT Plus, verified with `--ignore-user-config`): **`gpt-6.3-astra`**; it was `gpt-6.2-sol` on Dec 8. Astra has a 272K default window and uses plan limits faster, so name `-m gpt-6.2-sol` for large inputs and routine reviews. Set reasoning effort via `/model` (interactive), `model_reasoning_effort` in config, or `-c model_reasoning_effort='"high"'` per call.

### Context window

- **CLI default: 500K tokens** on `gpt-6.2-sol`, `gpt-6.1-terra` and `gpt-6.1-sol` (95% usable ≈ 475K); **272K** on `gpt-6.2-astra`, `gpt-6-astra`, `gpt-6-sol` and `gpt-6-luna` (≈ 258K usable).
- **Can be raised to 872K** with `-c model_context_window=872000` (the catalog's `max_context_window`; OpenAI's models page says "up to 1M"). The key is a documented config option and the CLI accepts it; that it works up to ~828K effective (higher values are clamped) comes from a user report in openai/codex#47805 (Sept 2026).
- **Cost above 272K:** on API billing, a request with more than 272K input tokens is charged 2× input and 1.5× output for the whole request. The threshold stayed at 272K when the default window grew to 500K. The pricing page says subscription usage carries no long-context surcharge.

```bash
# Large input past the default window (expect higher cost on API billing)
codex exec -c model_context_window=872000 "Review this codebase:" < all-src.txt
```

## Multimodal Capabilities

| Modality | Input | Output (generation) |
|----------|-------|---------------------|
| Image (PNG/JPEG/GIF/WebP) | ✅ `-i/--image` flag (repeatable); paste in TUI | ✅ Built-in `image_gen` tool (gpt-image-2); see `image-generation.md` |
| Audio | ❌ Not native in `exec` — catalog lists text + image only. Asked to transcribe, Codex goes looking for a local tool such as whisper and runs that. Realtime voice exists in the TUI only. | ❌ No TTS tool |
| Video | ❌ | ❌ |
| PDF | ❌ No native PDF attach (convert to images or text first) | ❌ |

⚠️ **`-i` swallows the prompt.** `-i/--image <FILE>...` accepts several values, so in `codex exec -i shot.png "prompt"` the prompt becomes a second image path, and Codex exits with "No prompt provided via stdin" (exit code 1; re-verified 0.177.4). Put the prompt before `-i`, or use `--image=shot.png`.

**Image input:** every current model accepts images. Attach explicitly — Codex won't browse for images on its own. Keep files under ~5MB.

```bash
codex exec "What's wrong in this UI?" -i screenshot.png
codex exec "What changed between these?" -i before.png,after.png
```

**Image generation:** built in as the `image_gen` tool (feature `image_generation`, on by default), backed by **gpt-image-2**. It works with a ChatGPT login and needs no `OPENAI_API_KEY`. A bundled `imagegen` skill (`~/.codex/skills/.system/imagegen/`) steers it; ask in plain language or with `$imagegen`. **The full flow for Claude as orchestrator is in `image-generation.md`.**

Verified Dec 8, 2026 (CLI 0.172.0) with five generations: 38–69 seconds for a new image, 145 seconds for an edit of a 1536×1024 file. Read-only generation and the output folder were re-checked on 0.174.0 with one generation.
- **Where the file goes:** `~/.codex/generated_images/<thread-id>/exec-<uuid>.png`, whatever the sandbox. `-s read-only` is enough to generate; the caller copies the file out. With `--sandbox workspace-write` and a path named in the prompt, Codex copies it into the project itself.
- **Thread id:** the `thread.started` event of `--json` output (also printed as `session id:` on stderr). The JSONL stream has no event for the image tool call.
- **Sizes:** the built-in tool takes no size argument. Square requests returned 1254×1254 (also when "1024x1024" was asked for), landscape 1536×1024, portrait 1024×1536. Resize locally for exact pixels.
- **Edits of a session's own image:** `codex exec resume <thread-id> "Edit the image you just generated: …"`. The edit is a new file in the same folder; a transparent-background edit came back RGBA with the geometry unchanged.
- **Edits of a file on disk:** prompt first, then `-i file.png`, with the image's role stated ("Image 1 is the edit target").
- **Several images:** one tool call per image inside one `codex exec`; all land in the same thread folder.
- **Driver model:** `-m gpt-6-luna -c model_reasoning_effort='"low"'` is enough, since gpt-image-2 does the rendering.
- **Usage:** image generation draws on the general Codex limits 3–5× faster than text turns and is unavailable on the Free plan.
- SVG/vector work and icons that must match an existing vector set are written as code; the skill itself says so.
- The skill's `scripts/image_gen.py` calls the Image API with `OPENAI_API_KEY` and exposes exact size, quality and variant count. The built-in tool is the default.

```bash
# Generate (read-only), then collect from Codex's folder
LOG=$(mktemp)
codex exec --json -s read-only --skip-git-repo-check \
  "Use the image generation tool to create one image: a wide hero illustration of a lighthouse at dawn, watercolour, no text. Do not run shell commands or edit files." \
  < /dev/null > "$LOG"
TID=$(jq -r 'select(.type=="thread.started").thread_id' "$LOG")
cp "$(ls -t ~/.codex/generated_images/$TID/*.png | head -1)" ./public/hero.png

# Iterate on it in the same session
codex exec resume "$TID" --json --skip-git-repo-check \
  "Edit the image you just generated: same scene at night with a starry sky. Keep the composition." < /dev/null > "$LOG"

# Edit / restyle a file on disk (prompt before -i)
codex exec --json -s read-only --skip-git-repo-check \
  "Image 1 is the edit target. Make the background transparent; keep the subject unchanged." -i sprites/fox.png < /dev/null > "$LOG"

# One-liner that has Codex copy the result into the project
codex exec --sandbox workspace-write \
  "Generate a wide hero image of a lighthouse at dawn, save it as ./public/hero.png" < /dev/null
```

⚠️ **`-i` flag collision:** in Codex `-i` = `--image`; in Gemini `-i` = `--prompt-interactive`. Don't copy commands between tools blindly.

## Config File (`~/.codex/config.toml`)

Key options:

| Key | Values | Description |
|-----|--------|-------------|
| `model` | string | Default model (overrides the account default) |
| `model_reasoning_effort` | `low`…`max`/`ultra` | Reasoning intensity |
| `model_reasoning_summary` | `auto`/`concise`/`detailed`/`none` | Reasoning output |
| `model_verbosity` | `low`/`medium`/`high` | Output detail |
| `model_context_window` | integer (≤ 872000) | Raise the default context (500K or 272K by model) |
| `model_auto_compact_token_limit` | integer | When to auto-compact |
| `service_tier` | e.g. `fast` | Processing tier (fast = 2× speed, more usage) |
| `approval_policy` | `on-request`/`never` | Approval rules (interactive) |
| `sandbox_mode` | read-only/workspace-write/danger-full-access | Sandbox |
| `web_search` | `disabled`/`cached` (default)/`live` | Web search mode |
| `history.persistence` | `save-all`/`none` | Session saving |
| `features.multi_agent` | boolean | Multi-agent tools (on by default) |
| `features.fast_mode` | boolean | Fast mode |
| `tools.update_plan.enabled` | boolean | Planning tool (off by default since 0.152) |

Profiles: `-p <name>` layers `$CODEX_HOME/<name>.config.toml` over the base config.

## Common Patterns

```bash
# Code review with stdin (file appended as <stdin> block)
codex exec -s read-only "Review this for bugs:" < main.py

# Review uncommitted changes in the current repo
codex exec review --uncommitted

# Default model at higher effort for hard problems
codex exec -c model_reasoning_effort='"high"' "Find the race condition:" < worker.py

# Frontier model for the hardest problems
codex exec -m gpt-6.2-astra "Optimize this algorithm:" < algo.py

# Cheap/fast model for light tasks
codex exec -m gpt-6-luna "Add type hints:" < utils.py

# Allow edits for scripting
codex exec --sandbox workspace-write "Fix the failing tests"

# Structured result for parsing
codex exec --output-schema bugs.schema.json -o bugs.json "Find bugs:" < code.py
jq '.bugs[]' bugs.json

# No input to feed? Close stdin so Codex doesn't wait on it
codex exec "Summarize the README" < /dev/null
```

## Troubleshooting

### Authentication Errors
- **"Not authenticated"**: Run `codex login`
- **"API key invalid"**: Check `CODEX_API_KEY` / `OPENAI_API_KEY`, or use `codex login --with-api-key`
- **"Rate limit exceeded"**: Wait and retry, or check usage limits

### Common Issues
- **Command not found**: `npm install -g @openai/codex` or `brew install codex`
- **`unexpected argument '--search'`**: put `--search` before `exec` (`codex --search exec …`) or use `-c web_search='"live"'`
- **`unexpected argument '-a'` / `'--full-auto'`**: neither exists on `codex exec`; pick a `--sandbox` (and `--approve-for-me` if you want automatic approvals)
- **Hangs with no output**: stdin is an open pipe — add `< /dev/null`
- **Model not available** (`model_not_found`, "not supported when using Codex with a ChatGPT account"): the catalog lists models the account may not be allowed to run; fall back to `gpt-6.2-astra` / `gpt-6.2-sol`
- **`workspace routing discovery timed out`** after ~3.5 minutes: seen with several runs started at once; rerun the job alone
- **`usage_limit_exceeded`** ("try again at <time>"): see the usage-limit note under Non-Interactive Usage
- **Sandbox permission denied**: change `-s` or add `--add-dir`

### Fallback Strategy
If Codex is unavailable, use Claude with `--model opus` (or `--model sonnet` for everyday work) for similar code-review quality. Gemini is a fallback only for supported enterprise or paid API-key accounts.
