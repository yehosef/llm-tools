# Antigravity CLI Reference (`agy`)

Google's terminal coding agent. It replaced Gemini CLI for **individual accounts** (free, Google AI Pro, Google AI Ultra), which lost Gemini CLI access on June 18, 2026. On an individual account it offers one model family, Gemini 4 Hydrogen, plus a built-in image generator.

**Audited against:** Antigravity CLI `1.5.30` (`agy --version`), signed in with an individual Google account, on Dec 14, 2026. Flags come from the local `--help`. Live checks: sign-in status, `agy models`, `agy usage`, print mode with JSON output, one image generation, two image edits, and the headless permission cases in [Headless permissions](#headless-permissions-read-this-before-any-run-that-edits-or-runs-commands). The `agy changelog` output shown by 1.5.30 stops at 1.5.25.

## Quick reference for Claude as orchestrator

```bash
cd <folder that holds the input and will hold the output>    # becomes agy's workspace
OUT=$(mktemp)
agy -p "Edit the image @in.jpg: <change>. Save the result as ./out.png. Reply with the saved path only." \
  --output-format json --print-timeout 5m < /dev/null > "$OUT"
jq -c '{status, response, denied_actions, error}' "$OUT"
test -s out.png || echo "no image: check denied_actions and stderr"
```

- Leave `--mode` unset (the default is Auto). **Do not pass `--mode accept-edits`**: every shell command is then refused and the run ends with no output (see below).
- Input files go in with `@file`. agy ignores stdin.
- **`status: "SUCCESS"` and exit code 0 do not mean the task ran.** Check that `denied_actions` is null and that the output file exists.

## Installation

```bash
# Official installer (macOS/Linux); installs to ~/.local/bin/agy
curl -fsSL https://antigravity.google/cli/install.sh | bash

# Homebrew cask (installs binary as `agy`)
brew install --cask antigravity-cli

# Self-update (brew builds can lag; this updates in place)
agy update
```

Windows: `irm https://antigravity.google/cli/install.ps1 | iex`. Installer flags: `--skip-aliases`, `--skip-path`.

## Sign-in

```bash
agy login               # opens a browser for Google sign-in
agy login --no-browser  # prints a URL; paste the authorization code back (SSH, headless boxes)
agy login --status      # "Signed in as <email> (Google OAuth)"; exit 0 if signed in, 1 if not
agy logout              # sign out and clear saved credentials
```

- Sign in once; the credentials persist across sessions and reboots. They are stored in the OS keyring (macOS Keychain), with a fallback token file when the keyring is locked (changelog 1.5.25).
- Running `agy` with no arguments also starts sign-in when needed.
- No API-key mode for individual accounts. A `GEMINI_API_KEY` or Application Default Credentials sign-in exists for paid Google Cloud use and unlocks more models (see [Available models](#available-models)).
- Scripts should check `agy login --status` before calling `agy -p`; signed out, `agy models` prints "Please sign in to view available models".

## Print mode (headless)

```bash
agy -p "Your prompt" < /dev/null                         # text answer on stdout
agy -p "prompt" --output-format json < /dev/null          # one JSON object (fields below)
agy -p "prompt" --output-format stream-json < /dev/null   # NDJSON events: init / step_update / result
agy -p "List 3 bugs in @app.py" --json-schema schema.json # structured output (string or file path)

agy -p "prompt" --model gemini-4-hydrogen-medium          # model slug from `agy models`
agy -p "prompt" --effort high                             # none|low|medium|high|xhigh|max; conflicts with a slug that already ends in an effort
agy -p "prompt" --mode plan                               # read-only planning; also accept-edits, auto
agy -p "prompt" --print-timeout 5m                        # give up after 5 minutes (exit code 3); default 0s = wait for the turn
agy -p "prompt" --settings '{"permissions":{"allow":["write_file(/abs/out)"]}}'   # session-only settings, inline or a file path; never saved
agy -p "prompt" --sandbox                                 # terminal sandbox restrictions on
agy -p "prompt" --add-dir /abs/other/folder               # extra workspace folder (repeatable)

agy -c "Follow-up"                                        # continue the most recent conversation
agy -r <conversation_id> -p "Follow-up"                   # resume by ID (-r = --resume = --conversation)
```

`--output-format json` returns one object:

```json
{"conversation_id":"…","status":"SUCCESS","response":"…","duration_seconds":35.4,"num_turns":1,
 "usage":{"input_tokens":…,"output_tokens":…,"thinking_tokens":…,"cache_read_tokens":…,"total_tokens":…},
 "denied_actions":null}
```

- `conversation_id` feeds `-r` and names the folder holding generated images (see [Image generation and editing](#image-generation-and-editing)).
- A rejected `--model`/`--effort` combination returns `status` `ERROR` with the message in `error`. An unknown `-r` ID exits non-zero with `conversation "<id>" not found`.
- `--print-timeout` cutting a turn short exits with code `3`.
- `< /dev/null` is harmless and keeps the call uniform with Codex and Claude, which do wait on an open stdin.

### No stdin (re-verified Dec 8, 2026)

**`agy -p "prompt" < file` does NOT work.** Piped or redirected stdin is ignored. Feed files with `@file` instead:

```bash
agy -p "Review this code:" < file.py   # ✗ agy never sees file.py
agy -p "Review @file.py"               # ✓
```

`--input-format stream-json` is the one exception: it reads NDJSON prompts from stdin, one turn per line, and requires `--output-format stream-json`.

## Headless permissions (read this before any run that edits or runs commands)

In print mode agy cannot ask for approval. **Anything that would need approval is denied, the run stops, and agy still exits 0 with `status: "SUCCESS"` and an empty `response`.** The only signs are the `denied_actions` field and one line on stderr:

```json
"denied_actions":[{"action":"command","display_name":"Bash"}]
```
```
jetski: no output produced — a tool required the "command" permission that headless mode cannot prompt for, so it was auto-denied. …
```

The conversation transcript states the denied command: `~/.gemini/antigravity-cli/brain/<conversation_id>/.system_generated/logs/transcript.jsonl`, entries with `"status":"ERROR"`.

### What is allowed in each mode (tested Dec 14, 2026, agy 1.5.30)

| Mode | Shell commands | Writes inside the workspace | Writes outside the workspace | Image edit with output in the workspace |
|------|----------------|-----------------------------|------------------------------|------------------------------------------|
| **Auto** (default; `--mode auto`) | ✅ run in the terminal sandbox | ✅ | ❌ overwriting a file outside is denied (creating a new file or writing inside a git repo is allowed, per changelog) | ✅ generation 35 s, edits 41–62 s |
| Auto + `--sandbox` | ✅ | ✅ | not tested | ✅ edit in 41 s |
| `--mode accept-edits` | ❌ **every command denied** | ✅ | not tested | ❌ no output; the agent's first `ls`, `file` or `python3 -c` is denied and the run stops |
| `accept-edits` + `--sandbox` | ❌ still denied | — | — | — |
| `accept-edits` + allow rule `command(file)` | ✅ for `file …` only | — | — | ❌ the agent ran an unlisted `python3 -c` instead |
| `--dangerously-skip-permissions` | ✅ all except the system denylist | ✅ | ✅ | not tested (owner's call to run) |

The workspace is the working directory plus any `--add-dir` folders. The image-editing runs that failed on Dec 13, 2026 (a promo-site redesign) were started with `--mode accept-edits`; their transcripts show `permission check failed for unsandboxed "ls -la && file in-altar.jpg": user denied permission`.

### The safe ways to allow what a run needs, in order

1. **Use the default Auto mode and keep input and output inside the workspace.** `cd` into the output folder, or add it with `--add-dir /abs/folder`. This is what works for image output: the agent's checks (`ls`, `file`, `sips`, small Python scripts) run in the terminal sandbox without approval. Verified with one generation and two edits.
2. **A folder-scoped write rule** when the output must go to a folder outside the workspace, passed per run so nothing is saved:
   ```bash
   agy -p "…save it as /abs/out/hero.png…" --settings '{"permissions":{"allow":["write_file(/abs/out)"]}}' < /dev/null
   ```
   Verified: without the rule an overwrite in that folder was denied; with it, it went through. `--settings` also takes a file path. Rule kinds seen in agy: `read_file(<path>)`, `write_file(<path>)`, `command(<command prefix>)` such as `command(gh pr list)`, `mcp(<server>/<tool>)`, `unsandboxed(<command>)`. Permanent rules go under `permissions.allow` in `~/.gemini/antigravity-cli/settings.json`; prefer the per-run `--settings` form.
3. **`command(...)` allow rules** make a specific command work in `accept-edits` mode (verified for `command(file)`), but the agent picks its own commands, so a short list breaks on the next unlisted one. Use them for a fixed, known command; for image work use option 1.
4. **`--sandbox`** turns on terminal sandbox restrictions. It is compatible with image output in Auto mode. It does not rescue `accept-edits`.
5. **Last resort: `--dangerously-skip-permissions`**, run by the user themself in a throwaway folder with no secrets. It approves every tool call except commands on the system denylist. Claude should not add it on its own.

## All Options

| Flag | Description |
|------|-------------|
| `-p, --print, --prompt` | Run one prompt non-interactively and print the response |
| `-i, --prompt-interactive` | Run an initial prompt, then stay interactive (same meaning as Gemini's `-i`; **not** an image flag) |
| `--model <slug>` | Model for the session (list via `agy models`) |
| `--effort <level>` | `none`, `low`, `medium`, `high`, `xhigh`, `max` (conflicts with a slug that already carries an effort suffix) |
| `--agent <agent>` | Agent for the session (`agy agents`; prints nothing on the audited account) |
| `--output-format <fmt>` | Print-mode output: `text` (default), `json`, `stream-json` |
| `--input-format <fmt>` | `text` or `stream-json` (NDJSON prompts on stdin; requires `--output-format stream-json`) |
| `--json-schema <str\|file>` | Enforce structured output (for stream-json, the final result only) |
| `-c, --continue` | Continue the most recent conversation |
| `-r, --resume, --conversation <id>` | Resume a conversation by ID |
| `--print-timeout <dur>` | Time limit in print mode; `0s` (default) waits for the turn; timeout exits with code 3 |
| `--mode <mode>` | `auto` (default), `accept-edits`, `plan` |
| `--sandbox` | Terminal sandbox restrictions on |
| `--dangerously-skip-permissions` | ⚠️ Approve every tool call except denylisted commands |
| `--add-dir <dir>` | Add a folder to the workspace (repeatable) |
| `--settings <json\|file>` | Session-only settings.json keys; never saved |
| `--log-file <path>` | Override the CLI log path (default `~/.gemini/antigravity-cli/log/`) |
| `--disable-slash-commands` | No slash command or skill expansion in print mode |
| `--project <id\|name>` / `--new-project` | Pick or create a project for the session |
| `--remote-agent` / `--remote-control` | Run on remote agents / open a Remote Control connection at startup |

## Subcommands

```bash
agy login | logout   # sign in (--no-browser, --status) / sign out
agy models           # models available to this account
agy usage            # quota left, e.g. "Gemini Models  Weekly Limit Remaining  75%  2026-12-14T23:38:15Z" (also --output-format json)
agy conversations    # list | clean | compact saved conversations
agy agents           # available agents (alias: agent)
agy plugin           # list / import / install / uninstall / enable / disable / validate / link
agy mcp              # add / remove / list / enable / disable
agy acp              # Agent Client Protocol stdio server (for editors)
agy remote-control   # start / status / stop
agy mic-serve        # serve this machine's microphone to a CLI on another host
agy update           # update in place
agy changelog        # release notes
agy install          # PATH and shell setup
```

## Available models

`agy models` on the audited individual account (Dec 14, 2026) lists only:

```
gemini-4-hydrogen-high     (default)
gemini-4-hydrogen-xhigh
gemini-4-hydrogen-medium
gemini-4-hydrogen-low
```

The Antigravity docs (antigravity.google/docs/models) also name Gemini 4 Neon, Carbon and Argon, Gemini 3.8 / 3.7 / 3.6 Flash, Gemini 3.1 Pro, and Claude Sonnet 5.5 / Opus 5.5. Per the changelog these appear only with a `GEMINI_API_KEY` or Application Default Credentials sign-in, the Claude models only when the Google Cloud project can use them. Older slugs (`gemini-3.6-flash-high`, `claude-*`, `gpt-oss-*`) are rejected with `invalid model selection`. Gemini 4 Hydrogen: 1,048,576-token window, 65,536 default output tokens.

## Quotas

- Individual accounts get a weekly allowance, shown by `agy usage` as a percentage left and a reset time (UTC). `agy usage --output-format json` gives `remaining_fraction` and `reset_time` per bucket. There is also a rolling 5-hour limit (`5-hour usage limit reached`, changelog 1.5.25).
- When the quota is gone, `agy -p` returns `status: "ERROR"` with `error: "Individual quota reached. Please upgrade your subscription…"` (seen Dec 14, 2026).
- **The allowance is small, and images use it fast.** During the Dec 14 audit the weekly allowance fell from 75% to 0% over about 15 short runs, including one generation, two edits and one failed edit (other sessions may also have used agy in that window). Check `agy usage` before a batch and keep agy for single images or Gemini opinions.
- `/usage` (alias `/quota`) in an interactive session shows the same.

## Image generation and editing

agy hands image requests to a built-in **`image-generator` subagent**, which calls a `generate_image` tool (arguments seen in a transcript: `Prompt`, `AspectRatio` such as `"1:1"`, `ImageName`, and for edits `ImagePaths`, at most 3 images). The subagent checks each result and retries up to three times.

**Which model:** the Antigravity docs say the generative image tool runs on **Nano Banana 2**, Google's name for the Gemini 3.1 Flash Image model (the binary contains `gemini-3.1-flash-image-preview`), and that this model is **not customizable**. The server sends the image model ID to the client (`image_generation_model_ids`); no flag, setting or `agy models` entry exposes or changes it. Nano Banana Pro (Gemini 3 Pro Image) cannot be selected in agy. For Nano Banana Pro, use the Gemini API directly, outside this CLI. The exact model ID agy used on Dec 14 was not visible in the logs or transcripts.

**Where the file goes:** the raw result is a JPEG, 1024×1024 for a 1:1 request, saved in `~/.gemini/antigravity-cli/brain/<conversation_id>/<name>_<timestamp>.jpg`. When the prompt names an output path inside the workspace, the agent converts and copies it there itself (with `sips` on macOS), which needs shell commands, which needs Auto mode.

```bash
# Generate (verified: 35 s, 1024×1024 JPEG converted to the requested PNG)
cd ./assets
agy -p "Generate a wide landscape hero image: <brief>. Save it as ./hero.png. Reply with the saved path only." \
  --output-format json --print-timeout 5m < /dev/null > /tmp/agy.json

# Edit an existing file (verified: 41–62 s, same size as the source)
agy -p "Edit the image @src.png: make the background pale yellow, keep the circle unchanged. Save the result as ./src-yellow.png, same size. Reply with the saved path only." \
  --output-format json --print-timeout 5m < /dev/null > /tmp/agy.json

# Check, then fall back to the raw file if the copy step failed
jq -c '{status, response, denied_actions}' /tmp/agy.json
C=$(jq -r .conversation_id /tmp/agy.json)
ls -t ~/.gemini/antigravity-cli/brain/$C/*.jpg 2>/dev/null | head -1
```

- Read the result yourself before reporting it, as with Codex output.
- The brief rules in `image-generation.md` apply unchanged: put project facts, hex colours and exact text in the prompt.
- Seen on Dec 10, 2026: `image failed to generate: transport error (Unavailable, HTTP 503): No capacity available`. Retry later or use Codex.
- No audio or video generation.

## Other multimodal input

`@file` attaches images and PDFs; changelog 1.5.25 adds video, audio, spreadsheet and Office documents for consumer accounts. Verified: text and images.

## MCP & plugins

- MCP servers are supported, including OAuth ones; `agy mcp add …`.
- `agy plugin install …` manages plugins.

## Interactive extras

- Slash commands: `/help`, `/model`, `/effort`, `/config` (`/settings`), `/permissions`, `/usage` (`/quota`), `/artifact`, `/theme`, `/quit`.
- `!` in the message box toggles shell mode.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Exit 0, `status: SUCCESS`, empty `response`, no output file | A tool call needed approval and was auto-denied (`denied_actions` set; "no output produced" on stderr) | Drop `--mode accept-edits`; keep files in the workspace or `--add-dir`; for outside folders pass a `write_file(<folder>)` rule via `--settings` |
| "Please sign in to view available models" | Signed out | `agy login` (or `--no-browser` over SSH) |
| `invalid model selection … not recognized` | Slug not offered to this account | Pick one from `agy models` |
| `Individual quota reached` / `5-hour usage limit reached` | Quota | `agy usage` shows what is left and when it resets; use Codex meanwhile |
| `HTTP 503 No capacity available` on an image | Image backend busy | Retry later or use Codex |
| Gemini CLI `IneligibleTierError` | Expected for individual accounts since June 18, 2026 | Use agy |
| Old binary | The brew cask can trail releases | `agy update` |

## Role in multi-model orchestration

Use `agy` as the **Gemini lane for individual accounts**. Map `gemini -p` patterns to `agy -p` with: `@file` instead of stdin, `--output-format json` instead of `-o json`, `--mode`/`--sandbox` instead of `--approval-mode`.

- Several `agy -p` runs can go at once (each is its own conversation); the weekly quota is the limit, not concurrency. Not stress-tested.
- Weekly and 5-hour quotas make it a poor choice for high-volume loops.
- Route Claude and GPT work to `claude` and `codex` directly; the individual catalog has neither.
