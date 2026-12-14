---
name: llm-cli-tools
description: Multi-model LLM orchestration - route tasks to the right model, run in parallel, synthesize results. Use whenever the user mentions Gemini, Codex, ChatGPT / GPT / OpenAI models, Claude CLI, or Antigravity (agy) - e.g. "review this with gemini", "check with codex", "ask ChatGPT", "what does GPT think", "ask agy", "get a second opinion from another model" - or when complex tasks benefit from multiple AI perspectives or specific models have advantages. Also use when the user asks to generate, draw, or edit a raster image (photo, illustration, logo, icon, hero image, mockup, sprite, transparent PNG) - Claude can't make bitmaps, but Codex (gpt-image-2) and agy (Nano Banana) can. Also use when the user mentions Nano Banana or GPT Image.
---

# Multi-Model LLM Orchestration

Coordinate Gemini, Codex (OpenAI / ChatGPT models), and Claude CLI tools.

## Quick Start (Simple Usage)

Most requests are simple - just run the models and show results:

```bash
# "Review this with Gemini" (stdin works as context)
gemini -p "Review this code:" < file.py

# "Check with Codex" (stdin appended as <stdin> block)
codex exec "Review this code:" < file.py

# "Review with Gemini and Claude" (parallel, all support stdin)
gemini -p "Review:" < file.py > /tmp/g.txt &
claude -p "Review:" --model sonnet < file.py > /tmp/cl.txt &
wait
cat /tmp/g.txt /tmp/cl.txt

# "Get a second opinion with Claude" (clean context: no CLAUDE.md/skills/MCP, ~2.5K-token prompt)
claude -p "Review:" --model sonnet --safe-mode --tools '' < file.py

# "Ask agy" / Gemini on an individual Google account (files via @file, not stdin)
agy -p "Review @file.py" --output-format json < /dev/null | jq -r .response
```

**All three tools support stdin with positional prompts.** `tool "prompt" < file` works for Gemini, Codex, and Claude. **Antigravity (`agy`) does not** — it silently ignores stdin; use `@file` references instead (see `references/antigravity-cli.md`).

**Gemini `-p` is required for headless mode.** Without `-p`, `gemini "prompt"` starts *interactive* mode when stdin is a TTY. When stdin is redirected (e.g., `< file.py` or a pipe), Gemini auto-detects non-interactive and works either way — but `-p` is the documented, reliable form. Scripts should always use `gemini -p "prompt"`.

**Three gotchas that fail silently or late:**
- **agy:** never pass `--mode accept-edits` in print mode. Shell commands are then auto-denied, the run stops, and agy still exits 0 with `"status":"SUCCESS"`. Use the default mode, keep files inside the working directory (or `--add-dir`), and check `denied_actions` in `--output-format json`. Details: `references/antigravity-cli.md`.
- **Codex `-i`:** the prompt goes **before** `-i img.png`; after it, `-i` swallows the prompt as a second image ("No prompt provided via stdin").
- **Codex: one job at a time** for image runs and long frontier-model runs; batches started together hung ~3.5 minutes and failed with `workspace routing discovery timed out`. A run over the plan limit fails with `You've hit your usage limit … try again at <time>`; see "Usage limit" in `references/codex-cli.md` for checking limits before a batch.

**Not feeding stdin? Close it.** `codex exec` and `claude -p` both wait for stdin to close when it isn't a terminal. If the caller's stdin is an open pipe they hang, so add `< /dev/null` when there's no input file.

### "Make me an image" → Codex

Claude can't generate raster images. Codex can, with no extra setup or API key (built-in `image_gen` tool, gpt-image-2). Claude writes the brief and handles the file; Codex only renders.

```bash
# 1. Generate. Takes 1–2.5 minutes: use a 5-minute timeout. Read-only is enough,
#    because the image tool writes into Codex's own folder.
LOG=$(mktemp)
codex exec --json -s read-only --skip-git-repo-check \
  "Use the image generation tool to create one image.
Asset: app icon. Subject: a lighthouse. Style: flat minimalist.
Palette: navy #0B2A5B and amber #FDB515 on white. Format: square.
Constraints: no text. Do not run shell commands or edit files." \
  < /dev/null > "$LOG"

# 2. Collect it from ~/.codex/generated_images/<thread-id>/ and copy it into the project
TID=$(jq -r 'select(.type=="thread.started").thread_id' "$LOG")
cp "$(ls -t ~/.codex/generated_images/$TID/*.png | head -1)" ./assets/lighthouse.png

# 3. Read the PNG to check it. Iterate in the same session, one change per round
#    (the edit lands as a new file in the same folder).
codex exec resume "$TID" --json --skip-git-repo-check \
  "Edit the image you just generated: transparent background. Keep everything else identical." \
  < /dev/null > "$LOG"

# Edit an existing file instead: attach it with -i AFTER the prompt, then collect as in step 2
codex exec --json -s read-only --skip-git-repo-check \
  "Image 1 is the edit target. Make the door green; keep everything else unchanged." \
  -i assets/lighthouse.png < /dev/null > "$LOG"
```

- **Brief:** Codex knows nothing about the conversation. Put the project's facts in the prompt: where the image is used, brand colours as hex, exact text in quotes, what to avoid.
- **Size:** ask for a shape (square, wide landscape, tall portrait). Output comes at 1254×1254, 1536×1024 or 1024×1536; resize or convert locally (`sips`, ImageMagick, `cwebp`).
- **Check before reporting:** Read the PNG yourself, then show the user the image and the saved path. Save beside an existing asset as `name-v2.png` unless asked to replace it.
- **Nothing generated:** no folder exists for the thread id. Codex's last message in `$LOG` says why (usage limit, refused request, image tool timeout). After a timeout, run the same command once more.
- **Cost:** image generation uses Codex plan limits 3–5× faster than text. Make one draft, then targeted edits; several variants only when the user wants options.
- **Vector work:** icons or diagrams that should be SVG, or that must match an existing vector set in the repo, are written as SVG directly.
- **Codex unavailable or out of quota:** agy (Antigravity, Google's Nano Banana 2) generates and edits images headlessly. Run it from the output folder in the default mode: `agy -p "Edit the image @in.jpg: … Save the result as ./out.png." --output-format json --print-timeout 5m < /dev/null`, then check `denied_actions` and that `out.png` exists.

Full flow with brief template, variants, post-processing and failure table: `references/image-generation.md`.

**That's it for simple requests.** Advanced patterns (routing, escalation, consensus) are below for complex tasks.

---

## ⚠️ Security Notes

**Cross-provider data**: Multi-model orchestration sends code to multiple vendors (Google, OpenAI, Anthropic). Before using parallel patterns:
- Check your org's data policies
- Don't send secrets, credentials, or PII
- Consider if code is proprietary/sensitive

**Auto-approval modes**: Avoid `--yolo`, `--dangerously-bypass-approvals-and-sandbox`, `bypassPermissions`, and Antigravity's `--dangerously-skip-permissions` / `always-proceed` unless in a trusted, isolated environment with no secrets. Codex `--full-auto` has been removed; use an explicit `--sandbox` (and `--approve-for-me` for reviewer-model approvals).

---

## When to Use Advanced Patterns

- Complex tasks benefiting from multiple perspectives
- Specific models have clear advantages (see routing table)
- User asks for "consensus", "parallel review", or "multiple opinions"
- Large context that exceeds single-model limits
- Need validation or cross-checking

## Task Routing

| Task Type | Primary | Why | Backup |
|-----------|---------|-----|--------|
| Large context (>450k) | Claude opus/sonnet | 1M context on every plan (Anthropic API); Codex's default model stops at 500K | Codex with `-c model_context_window=872000` (higher cost); Gemini 4 Hydrogen / 3.1 Pro (1M) for enterprise/API users |
| Code review | Codex `-m gpt-6.2-sol` (or `codex exec review --uncommitted`) | Current Codex workhorse; dedicated review subcommand | Claude opus or sonnet |
| Security audit | Claude opus `--effort xhigh` | Thorough analysis (Opus 5.5) | Codex `gpt-6.2-astra` or `gpt-6.2-sol` at high/xhigh |
| Quick validation | Codex `gpt-6-luna` or Claude haiku (Haiku 5.5) | Fast, lowest-cost options ($0.10/$0.50 per 1M) | Gemini `gemini-3.5-flash-lite` where available |
| Reasoning/logic | Claude opus or Codex `gpt-6.2-astra` | Frontier reasoning tiers | Codex `gpt-6.2-sol` at high effort; Gemini `gemini-3.1-pro-preview` |
| Long autonomous work | Claude fable (Fable 5.2) | Built for long-horizon agentic runs | Codex `gpt-6.2-sol` or `gpt-6.2-astra` with `ultra` effort (auto task delegation) |
| Research | Codex `codex --search exec` (flag goes before `exec`) | Native live web search | Gemini (Google Search grounding) for enterprise/API users |
| Full-repo review | Claude opus (1M) or Codex (≤500K default on `gpt-6.2-sol`, ≤872K raised) | Context size vs coding specialization tradeoff | Gemini 3.1 Pro (1M) |
| Image input | Codex (`"prompt" -i screenshot.png`; `-m gpt-6.1-terra` is its visual-understanding tier) | Native flag, fastest path | Claude/Gemini (path or `@file` in prompt) |
| Image generation / editing | Codex (built-in `image_gen`, gpt-image-2), with Claude writing the brief and collecting the file | Works out of the box, no API key or extension | agy (`agy -p`, Nano Banana 2, default mode only); Gemini `nanobanana` extension (needs its own API key) |
| Gemini opinion, individual Google account | agy (`agy -p "… @file"`, Gemini 4 Hydrogen) | Gemini CLI refuses individual accounts since June 2026 | Gemini CLI for enterprise/API accounts |
| Audio input | Gemini (`@meeting.mp3`) | Full audio understanding | None native — Codex/Claude can't hear audio (Codex may shell out to a local whisper if installed) |
| Video / PDF input | Gemini (`@demo.mp4`, `@doc.pdf`) | Only tool with video input; strong multimodal | Claude (PDF/images via Read) — video: none |

## Parallel Execution

Run multiple models simultaneously for consensus or speed. **Parallelise across tools, not within Codex:** one Codex job at a time for image and long frontier-model runs (see the gotchas under Quick Start); Claude, Codex and agy can run side by side. agy runs can overlap each other; their weekly quota is the limit.

```bash
# Parallel review - all three support stdin
gemini -p "Review this code:" < code.py > /tmp/gemini.txt &
codex exec "Review this code:" < code.py > /tmp/codex.txt &
claude -p "Review this code:" --model sonnet < code.py > /tmp/claude.txt &
wait
# Synthesize results from all three files
```

For structured output, use JSON mode:

```bash
# bugs.schema.json: {"type":"object","properties":{"bugs":{"type":"array","items":{"type":"string"}}},"required":["bugs"],"additionalProperties":false}
gemini -p -o json "Find bugs:" < code.py > /tmp/gemini.json &
codex exec --output-schema bugs.schema.json -o /tmp/codex.json "Find bugs:" < code.py > /dev/null &
claude -p "Find bugs:" --output-format json --json-schema "$(cat bugs.schema.json)" < code.py \
  | jq '.structured_output' > /tmp/claude.json &
wait
# Codex --json is a JSONL event stream, not one document — use --output-schema + -o for a parseable answer
# Claude --output-format json without a schema puts the answer text in .result
```

## Result Synthesis

| Agreement | Confidence | Action |
|-----------|------------|--------|
| 3/3 agree | HIGH | Accept result |
| 2/3 agree | MEDIUM | Note dissent, likely accept |
| All differ | LOW | Use a frontier reasoning model (Claude opus, or Codex `gpt-6.2-astra` / `gpt-6.2-sol` at high effort) as tiebreaker |

When synthesizing:
1. Identify common findings across models
2. Flag unique insights from individual models
3. Note disagreements and which model dissents
4. Use reasoning model to resolve conflicts if needed

```bash
# Tie-breaker: feed conflicting outputs to reasoning model
codex exec -c model_reasoning_effort='"high"' "Gemini found X, Codex found Y. Which is correct and why?" < /dev/null
```

## Error Recovery

```
Primary fails → Try backup from routing table
Rate limited → Codex: read the "try again at <time>" message, or rate_limits in the newest ~/.codex/sessions rollout; agy: `agy usage`
Codex "workspace routing discovery timed out" → rerun that job alone
Auth missing → Skip tool, note in output
All fail → Return partial results with caveats
```

Check tool availability:

```bash
# Verify tool is available before use
command -v gemini >/dev/null && gemini -p "prompt" || echo "Gemini not available"
```

## Context Window Sizes

| Tool | Model | Input | Output |
|------|-------|-------|--------|
| Gemini | `gemini-4-hydrogen` / `gemini-3.1-pro-preview` / `gemini-3.6-flash` | 1M tokens | 64K tokens |
| Codex | `gpt-6.2-sol` / `gpt-6.1-terra` / `gpt-6.1-sol` | 500K tokens by default in the CLI; up to 872K with `-c model_context_window=872000` | 128K tokens |
| Codex | `gpt-6.2-astra` / `gpt-6-astra` / `gpt-6-sol` / `gpt-6-luna` | 272K tokens by default in the CLI; up to 872K with the same override | 128K tokens |
| Claude | `fable` (Fable 5.2) | 1M tokens* | 128K tokens |
| Claude | `opus` (Opus 5.5) | 1M tokens* | 128K tokens |
| Claude | `sonnet` (Sonnet 5.5) | 1M tokens* | 128K tokens |
| Claude | `haiku` (Haiku 5.5) | 1M tokens* | 128K tokens |

*On the Anthropic API, the Fable models, Sonnet 5+, Haiku 5.5 and Opus 4.7+ get 1M context with no `[1m]` suffix (1M input / 128K output confirmed live for all four aliases on Dec 8, 2026). On Bedrock/Vertex/Foundry, check the resolved model.

**Claude and Gemini reach 1M context; Codex CLI defaults to 500K on `gpt-6.2-sol` and 272K on Astra and Luna.** Raising Codex to 872K via `model_context_window` reportedly works (openai/codex#47805, ~828K usable). On API billing any request over 272K input tokens is charged 2× input / 1.5× output, including on the 500K-default models. Gemini CLI stopped serving consumer/free, Google AI Pro, and Google AI Ultra accounts on June 18, 2026; enterprise licenses and paid API-key access remain supported. Individual accounts get Gemini models through **Antigravity CLI** (`agy`) instead — see `references/antigravity-cli.md`.

**For large context tasks (code review, log analysis, full-repo review):**
```bash
# 1M context with the current Opus alias
claude -p "Review:" --model opus < all-source.txt
```

**Auto-routing by size:** If input fits in ~250K, any model works. 250K–450K: any Claude alias, Codex `-m gpt-6.2-sol` (~475K usable), or Gemini on a plan with 1M context. Above ~450K, use Claude (1M) or Gemini; Codex only with a raised `model_context_window`. Claude haiku's price rises 5× for prompts over 100K tokens, so send large inputs to sonnet or opus.

## Feeding Files to Models

### Multimodal: What Each Tool Can Do

**Input:**

| Modality | Gemini | Codex | Claude |
|----------|--------|-------|--------|
| Image | ✅ `@file.png` or path in prompt | ✅ `-i / --image` flag | ✅ path in prompt (Read tool; keep `Read` if you restrict `--tools`) |
| PDF | ✅ `@file.pdf` | ❌ | ✅ path in prompt (Read tool) |
| Audio | ✅ `@file.mp3` (mp3/wav) | ❌ not native (realtime voice in TUI only) | ❌ |
| Video | ✅ `@file.mp4` (mp4/mov) | ❌ | ❌ |

**Generation (output):**

| Modality | Gemini | Codex | Claude |
|----------|--------|-------|--------|
| Image | ⚠️ `nanobanana` extension (`/generate`, `/edit`, …; needs `NANOBANANA_API_KEY`) | ✅ built-in `image_gen` tool (gpt-image-2, no setup) | ❌ (SVG authoring or image-gen MCP server only) |
| Audio (TTS) | ⚠️ API-only, no official extension | ❌ | ❌ |
| Video | ⚠️ Veo is API-only | ❌ | ❌ |

Antigravity (`agy -p`) also generates and edits images headlessly through a built-in `image-generator` subagent on Nano Banana 2 (Gemini 3.1 Flash Image; the model can't be changed). Default mode only; see `references/antigravity-cli.md`.

```bash
# Image input
codex exec "What's wrong in this UI?" -i shot.png   # prompt BEFORE -i (see warning below)
gemini -p "Describe @shot.png"
claude -p "Describe what's in ./shot.png"

# Audio / video / PDF input → Gemini
gemini -p "Transcribe and summarize @meeting.mp3"
gemini -p "List UI issues you see in @demo.mp4"

# Image generation → Codex renders, Claude collects the file (flow under Quick Start)
codex exec --json -s read-only --skip-git-repo-check "Use the image generation tool to create one image. …" < /dev/null > "$LOG"
# Fallback: cd out-dir && agy -p "Generate … and save it as ./out.png" --output-format json < /dev/null  # check denied_actions
```

⚠️ **Codex `-i` eats the prompt:** `-i/--image` takes multiple values, so `codex exec -i shot.png "prompt"` reads the prompt as a second image path and fails with "No prompt provided via stdin". Put the prompt first (`codex exec "prompt" -i shot.png`) or use `--image=shot.png` (comma-separate several).

⚠️ **`-i` flag collision:** In **Codex**, `-i` means `--image`. In **Gemini**, `-i` means `--prompt-interactive` (run prompt then stay interactive). Don't confuse them — copying a Codex command to Gemini won't attach an image.

For Gemini and Claude, the file must live inside the workspace (or, for Gemini, an `--include-directories` path). Codex generated images land in `~/.codex/generated_images/<thread-id>/`. See the per-tool references for details.

### Stdin Support

All three tools support stdin with positional prompts:

| Tool | `"prompt" < file.py` | How it works |
|------|---------------------|-------------|
| Gemini | ✅ | Stdin appended as context |
| Claude | ✅ | Stdin appended as context |
| Codex | ✅ | Stdin appended as `<stdin>` block |
| Antigravity | ❌ | Stdin silently ignored — use `@file` references |

Codex and Claude read stdin until it closes whenever it isn't a terminal — with no input file, pass `< /dev/null` so an inherited open pipe can't stall them.

### Single File

```bash
# All three tools work the same way
gemini -p "Review:" < file.py
codex exec "Review:" < file.py
claude -p "Review:" --model opus < file.py
```

### Multiple Files

```bash
# Multiple files with headers (works for all tools)
find src -name "*.py" -exec sh -c 'echo "=== {} ==="; cat {}' \; | gemini -p "Review this codebase:"
find src -name "*.py" -exec sh -c 'echo "=== {} ==="; cat {}' \; | codex exec "Review this codebase:"
find src -name "*.py" -exec sh -c 'echo "=== {} ==="; cat {}' \; | claude -p "Review:" --model opus

# With size check (estimate tokens before sending)
CHARS=$(find src -name "*.py" -exec cat {} + | wc -c)
echo "~$((CHARS / 4)) tokens"  # If >900K, too large even for 1M models
```

## Session Reuse (Keep Context)

All tools support session persistence - build context once, ask follow-ups without re-sending files:

| Tool | Resume | Fork | List Sessions |
|------|--------|------|---------------|
| Gemini | `gemini -r latest` | N/A | `gemini --list-sessions` |
| Codex | `codex resume --last` / `codex exec resume --last "prompt"` | `codex fork` / `codex exec fork <id>` | `codex resume` (picker), `codex agents` |
| Claude | `claude -c` / `claude -r <id>` | `claude -c --fork-session` | `claude -r` (picker) |

**For large codebase review:** Use `gemini -i "prompt"` to load context and stay interactive, or resume later with `gemini -r latest`. Gemini retains sessions for 30 days. Claude supports `--from-pr` to resume sessions linked to PRs.

## Quick Reference

| Tool | Command | Best For |
|------|---------|----------|
| Gemini | `gemini -p "prompt" < file` | 1M context, video/audio/PDF input, research — for supported enterprise/API accounts |
| Codex | `codex exec "prompt" < file` | ChatGPT/OpenAI models: code review and agentic coding (GPT-6.2 family), image gen (built-in), live web search |
| Claude | `claude -p "prompt" < file` | Fresh context, security analysis, 1M-context review, long autonomous work |
| Antigravity | `agy -p "prompt"` | Gemini lane for individual Google accounts (post-June 2026): Gemini 4 Hydrogen, headless image generation, weekly quota |

## Model Selection

| Tool | Quality | Fast | Reasoning |
|------|---------|------|-----------|
| Gemini | `-m gemini-3.1-pro-preview` (Gemini 4: `-m gemini-4-hydrogen`; may need a newer CLI than 0.45) | `-m gemini-3.6-flash` or `-m gemini-3.5-flash-lite` | `gemini-3.1-pro-preview` |
| Codex | `-m gpt-6.2-sol` or `-m gpt-6.2-astra` | `-m gpt-6-luna` | `-c model_reasoning_effort='"xhigh"'` (also `max`, `ultra`) |
| Claude | `--model opus` (or `fable` for long autonomous runs) | `--model sonnet` or `--model haiku` | `--model opus --effort xhigh` |
| Antigravity | `--model gemini-4-hydrogen-high` (default) | `--model gemini-4-hydrogen-low` | `--model gemini-4-hydrogen-xhigh` |

**Current model snapshot:**
- **Codex (verified Dec 8, 2026, CLI 0.174.0; catalog and Astra calls re-checked Dec 14 on 0.177.4):** `gpt-6.2-sol` (workhorse, Nov 17; the account default until Dec 2026), `gpt-6.2-astra` (frontier, Nov 17; the routing default for frontier work), `gpt-6.3-astra` (new; **the account default with no `model` in config on Dec 14, 2026**, yet refused on the same Plus account on Dec 13 with `model_not_found`, so always pass `-m` and keep a fallback), `gpt-6.1-terra` (efficient; visual understanding and computer use, Oct 26), `gpt-6-luna` (fast/cheap). `gpt-6.1-sol`, `gpt-6-astra` and `gpt-6-sol` remain as previous-generation options. `gpt-5.6-sol` and `gpt-5.6-terra` left the model picker on Dec 2, 2026, and threads on them switch to `gpt-6.2-sol` / `gpt-6.1-terra` from Dec 23; `gpt-5.5` retired Oct 14. A `model` in `~/.codex/config.toml` overrides the default.
- **Claude (verified Dec 8, 2026, Claude Code 2.1.339):** `fable` → Fable 5.2, `opus` → Opus 5.5, `sonnet` → Sonnet 5.5, `haiku` → Haiku 5.5. The docs give Opus 5.5 as `default`; on the audited account `default` resolved to Fable 5.2, so name the alias. Prefer aliases unless reproducibility requires pinning a full ID.
- **Gemini (model pages checked Dec 8, 2026):** current IDs are `gemini-4-hydrogen`, `gemini-3.8-flash`, `gemini-3.6-flash`, `gemini-3.5-flash-lite`, `gemini-3.1-pro-preview` (access is account-dependent). The installed Gemini CLI 0.45.2 predates Gemini 4 and refuses individual logins; upstream is 0.72.1.
- **Antigravity (verified Dec 14, 2026, agy 1.5.30):** an individual account lists only `gemini-4-hydrogen-{low,medium,high,xhigh}` (default `-high`). The Claude and GPT-OSS slugs it used to offer are rejected. Image generation uses Nano Banana 2 and can't be switched (Nano Banana Pro is not offered).

**Effort levels:** Claude `low`→`max` on all four aliases; Codex `low`→`max`, plus `ultra` (auto task delegation) on Sol, Terra and Astra. Defaults differ by model and the docs disagree on some, so pass effort explicitly when it matters.

## Common Patterns

### Pattern 1: Consensus Review
Ask all 3 models the same question, compare answers, flag disagreements.

```bash
# All three support stdin
gemini -p "Review this code for bugs:" < code.py > /tmp/g.txt &
codex exec "Review this code for bugs:" < code.py > /tmp/c.txt &
claude -p "Review this code for bugs:" < code.py > /tmp/cl.txt &
wait
```

### Pattern 2: Specialist Dispatch
Route to best model for task type (see routing table above).

```bash
# Security audit → current Claude opus
claude -p "Security audit:" --model opus --effort xhigh < api.py

# Large file analysis → Gemini
gemini -p "Analyze this log:" < large-log.txt

# Code optimization → Codex gpt-6.2-sol
codex exec -m gpt-6.2-sol "Optimize this code:" < perf.py
```

### Pattern 3: Fallback Chain
Try primary → if fails → try backup → if fails → report.

```bash
gemini -p "prompt" 2>/dev/null || \
  codex exec "prompt" 2>/dev/null || \
  echo "All tools failed"
```

**Note:** Exit code alone doesn't catch all failures—some models return 0 with error text. For critical tasks, validate output content.

### Pattern 4: Large Context Handling
All three tool families have models with large context windows, but model and account access differ. Verify availability before routing near-limit inputs.

```bash
# Gemini handles large context for supported enterprise/API accounts
gemini -p "Review this large codebase:" < all-source.txt

# Codex: 500K on the default model; raise the window for bigger inputs (API billing costs more above 272K)
codex exec -c model_context_window=872000 "Review this large codebase:" < all-source.txt

# Claude opus (1M context where available)
claude -p "Review:" --model opus < all-source.txt

# Cascade: fast summary → deep analysis
SUMMARY=$(gemini -p "Summarize key points:" < huge-file.txt)
claude -p "Analyze this summary:" --model opus <<< "$SUMMARY"
```

## Budget Awareness

| Tool | Access | Cost Notes |
|------|-----------|------------|
| Gemini | Consumer access ended June 18, 2026 | Enterprise licenses and paid API-key access remain; `gemini-3.5-flash-lite` is the cheapest current-gen tier |
| Codex | Subscription/API dependent | API per 1M in/out: `gpt-6-luna` $0.10/$0.50, `gpt-6.1-terra` $1/$5, `gpt-6.2-sol` $2/$10, `gpt-6.2-astra` $8/$40. Over 272K input: 2×/1.5×. Image generation uses plan limits 3–5× faster than text |
| Claude | Subscription/API dependent | API per 1M in/out: haiku $0.10/$0.50 (5× that for prompts over 100K tokens), sonnet $2/$10, opus $4/$20, fable $8/$40. Each `claude -p` call also carries ~25–30K tokens of harness prompt unless you use `--safe-mode --tools ''` |
| Antigravity | Individual Google accounts | Weekly quota plus a rolling 5-hour limit (`agy usage` shows what's left and the reset time); one model family (Gemini 4 Hydrogen); images draw on the same quota |

Strategy: Choose based on account access, data policy, and task complexity. Do not assume Gemini CLI is free or available to consumer accounts.

## Detailed References

- `references/gemini-cli.md` - Gemini CLI details
- `references/codex-cli.md` - Codex CLI details
- `references/claude-cli.md` - Claude CLI details
- `references/antigravity-cli.md` - Antigravity CLI (`agy`) — Gemini-family access for individual Google accounts
- `references/image-generation.md` - Image generation flow: Claude briefs, Codex renders
- `references/orchestration-patterns.md` - Advanced patterns
