# Image Generation: Claude Briefs, Codex Renders

Claude Code has no raster image tool. Codex has one built in: `image_gen`, backed by gpt-image-2, working with a ChatGPT login and no API key. This page is the flow for Claude as orchestrator: Claude writes the brief, Codex renders, Claude collects the file, checks it, post-processes it and delivers it.

**Verified:** Dec 8, 2026, Codex CLI `0.172.0`, five live generations (square icon, wide hero, transparent edit by resuming the session, two images in one call, edit of an existing file). Read-only generation and the output folder were re-checked on `0.174.0` with one generation.

## The flow

1. **Raster or vector?** Photo, illustration, hero image, texture, sprite, poster, mockup → Codex. A simple icon, diagram or chart, or anything that must match an existing SVG set → write SVG/HTML yourself.
2. **Write the brief** from what you know about the project (see [The brief](#the-brief)).
3. **Run Codex** read-only, with `--json`, stdin closed, and a long timeout.
4. **Collect the PNG** from Codex's own output folder, keyed by the session's thread id.
5. **Look at it.** Read the PNG and compare it with the brief.
6. **Iterate** by resuming the same Codex session with one targeted change.
7. **Post-process and deliver.** Resize or convert locally, copy into the project, show the user the image and state the path.

Who does what:

| Claude | Codex |
|--------|-------|
| Project context: brand colours, target slot and aspect ratio, output path | Rendering |
| The brief, the QA, the decision to iterate | Applying an edit to an image already in its session |
| All file handling: naming, copying, resizing, format conversion | Nothing on disk outside its own folder |

## Generate

```bash
LOG=$(mktemp)
codex exec --json -s read-only --skip-git-repo-check \
  "Use the image generation tool to create one image.
Asset: app icon for a tide-times app, shown at 64-512px.
Subject: a lighthouse, front view, centred.
Style: flat minimalist, two colours, no gradients.
Palette: navy #0B2A5B and amber #FDB515 on a plain white background.
Format: square.
Constraints: no text, no watermark, generous margin around the subject.
Do not run shell commands or edit files. Reply with the saved file path only." \
  < /dev/null > "$LOG"
```

- **Timing:** 38–69 seconds per new image in the Dec 8 tests; editing an existing 1536×1024 file took 145 seconds. Run it with a Bash timeout of 5 minutes, or in the background.
- **`-s read-only` is enough.** The image tool writes into Codex's own folder whatever the sandbox is, so Codex needs no write access to the project.
- **`< /dev/null`** stops Codex waiting on an inherited stdin pipe. **`--skip-git-repo-check`** lets it run outside a git repository.
- **`--json`** gives the thread id used in the next step. The event stream has no event for the image tool call itself.

## Collect

```bash
TID=$(jq -r 'select(.type=="thread.started").thread_id' "$LOG")
ls -t "${CODEX_HOME:-$HOME/.codex}/generated_images/$TID"/*.png   # newest first
cp "<the file>" ./assets/lighthouse.png
```

Every image of a session lands in `~/.codex/generated_images/<thread-id>/exec-<uuid>.png`. Keep `$TID`: resuming the session for an edit needs it, and the folder keeps the full-resolution originals.

If the folder does not exist, no image was made. Codex's last message says why (usage limit, refused request, tool unavailable):

```bash
jq -r 'select(.type=="item.completed" and .item.type=="agent_message").item.text' "$LOG" | tail -1
```

Then copy the file into the project under the name you want. Save next to an existing asset as `name-v2.png` unless the user asked to replace it.

## Check

Read the PNG. Check subject, style, composition, palette, background, and any text letter by letter. Look for stray text and watermarks. A draft that misses the brief goes back to Codex before the user sees it.

## Iterate

Resume the session that made the image. The image is already in Codex's context, so the edit applies to the full-resolution original.

```bash
codex exec resume "$TID" --json --skip-git-repo-check \
  "Edit the image you just generated: make the background fully transparent and change the amber to teal. Keep the shape identical. Reply with the saved file path only." \
  < /dev/null > "$LOG"
ls -t "${CODEX_HOME:-$HOME/.codex}/generated_images/$TID"/*.png | head -1   # the edit
```

- The edit is a new file in the same thread folder. Verified: 63 seconds, same geometry, RGBA with a real alpha channel.
- `codex exec resume` takes no `-s`; it restores the session's sandbox.
- One change per round, and restate what must stay the same. Edits drift otherwise.

## Edit an existing file

Attach the file with `-i` **after** the prompt (`-i` takes several values and swallows a prompt that follows it), and give each image a role.

```bash
codex exec --json -s read-only --skip-git-repo-check \
  "Image 1 is the edit target. Change the scene to night with a starry sky; keep the lighthouse, the cliff and the composition unchanged. Reply with the saved file path only." \
  -i ./public/hero.png < /dev/null > "$LOG"
```

Collect the result the same way. Verified on a 1536×1024 hero image: the composition was kept, the output kept the source's size, and the call took 145 seconds. For a style reference use the same flag with a different role: `"Image 1 is a style reference only. Create a new image of … in that style."` Several files: `-i a.png,b.png`, referred to as Image 1 and Image 2.

## Sizes

The built-in tool takes no size argument. Observed output:

| Asked for | Got |
|-----------|-----|
| "square" or "1024x1024" | 1254×1254 |
| wide landscape, "1536x1024" | 1536×1024 |
| "tall portrait" | 1024×1536 |

Ask for a shape (square, wide landscape, tall portrait) and resize or crop to exact pixels yourself. Files are PNG, 0.4–2.5 MB.

## Several images

- **One call, several images:** say how many, describe each, and ask for one tool call each. All files land in the same thread folder in the order requested, and Codex lists the paths in order. Verified: two images in 69 seconds.
- **Independent assets: one at a time.** Run one `codex exec` per asset sequentially, each with its own `$LOG`. Batches of parallel `gpt-6.2-astra` runs on Dec 13, 2026 each hung ~3.5 minutes and failed with `workspace routing discovery timed out`. To produce assets in parallel, send one to Codex and another to agy (see Fallbacks).
- **A cheap driver model is enough.** The Codex model only writes the tool call; gpt-image-2 renders. `-m gpt-6-luna -c model_reasoning_effort='"low"'` produced correct images, including exact poster text. Each call still sends about 65K input tokens of Codex harness, mostly cached.

## Cost

Image generation draws on the general Codex plan limits 3–5× faster than text turns, and it is unavailable on the Free plan (learn.chatgpt.com/docs/pricing). With API-key auth, API prices apply. Generate one draft, look at it, then make targeted edits; produce a set of variants only when the user asked for options.

## Post-process

Claude does this locally after collecting the file.

```bash
sips -z 512 512 icon.png --out icon-512.png                        # exact resize: height, then width (macOS)
sips -Z 1600 hero.png --out hero-1600.png                          # fit the longest edge
sips -s format jpeg -s formatOptions 85 hero.png --out hero.jpg    # convert
cwebp -q 82 hero.png -o hero.webp                                  # WebP for web projects
magick icon.png -resize 256x256 icon-256.png                       # ImageMagick, any platform
```

Convert large PNGs to WebP or JPEG before they go into a web project.

## The brief

Codex starts with no knowledge of the conversation. Put everything in the prompt, as labelled lines; use only the lines that help.

```text
Asset: <what it is and where it will be used>
Subject: <main subject>
Style/medium: <photo, flat illustration, watercolour, 3D render…>
Composition: <framing, placement, empty space for copy>
Palette: <hex values from the project>
Format: <square | wide landscape | tall portrait>; <transparent background>
Text (verbatim): "<exact text>", <typeface style, colour, placement>
Constraints: <must keep, must avoid>
```

- **Take facts from the project.** Brand colours from the CSS or theme config, the aspect ratio from the layout the image goes into, the art style from an existing asset attached with `-i` as a style reference.
- **Text:** quote it exactly and say where it goes. When none is wanted, write "no text, no watermark".
- **Specific request:** structure it and add nothing. **Vague request:** add composition and polish, and no new objects, brands or slogans.
- **Edits:** "change only X; keep Y unchanged", repeated on every round.
- **Ask the user first** only when a wrong guess wastes the generation: the exact wording of in-image text, a logo or brand asset that must appear, a real person's likeness. Otherwise make one draft and iterate; a draft takes about a minute.

## Deliver

Show the user the image where the client can display files, and state the saved path, the dimensions, and what was changed after generation (resize, conversion). Mention the session's thread id only when the user will continue the edits themselves.

## When it goes wrong

| Symptom | Cause | Fix |
|---------|-------|-----|
| Hangs with no output | Stdin is an open pipe | Add `< /dev/null` |
| "No prompt provided via stdin" | `-i` came before the prompt | Put the prompt first, or use `--image=file.png` |
| Git repository error | Running outside a repo | `--skip-git-repo-check` |
| No thread folder under `generated_images` | Nothing was generated: usage limit, refused request, or the feature is off | Read Codex's last message; `codex features list \| grep image_generation` |
| Codex's last message says the image generation tool timed out | The image backend timed out; Codex had already retried once inside the call (seen once on Dec 8, 2026) | Run the same command again; the next attempt returned in 57 seconds |
| `WARNING: This thread is configured to ask a human for approval` on stderr (Codex 0.174+) | `codex exec` rejects approval requests, and a read-only image run makes none | Ignore it |
| Wrong pixel size | The tool picks from its own sizes | Resize or crop locally |
| Misspelled text in the image | Hard words | Resume and spell the word letter by letter |
| `You've hit your usage limit … try again at <time>` (`usage_limit_exceeded`) | Plan limit; images use it 3–5× faster | Wait until that time, or use agy. Check the limits before a batch: see "Usage limit" in `codex-cli.md` |
| `workspace routing discovery timed out` after ~3.5 minutes | Several Codex runs started at once | Rerun the job alone |
| Codex unavailable or out of quota | — | Use a fallback below |

## Fallbacks

1. **Antigravity CLI (`agy`)**, Google's Nano Banana 2 image model, not selectable. Generation and editing both work headlessly (verified Dec 14, 2026: generation 35 s, edits 41–62 s). Run it from the output folder, input as `@file`, **default mode only**:
   ```bash
   cd ./public && agy -p "Edit the image @hero.jpg: <change>; keep everything else. Save the result as ./hero-v2.png. Reply with the saved path only." \
     --output-format json --print-timeout 5m < /dev/null > /tmp/agy.json
   jq -c '{status, denied_actions}' /tmp/agy.json; test -s hero-v2.png
   ```
   Never add `--mode accept-edits`: shell commands are then denied, and the run exits 0 with `SUCCESS` and no image. Check `denied_actions` and the file every time. Details and the permission table: `antigravity-cli.md`.
2. **SVG written by Claude** for simple marks, diagrams and icons.
3. **Gemini CLI `nanobanana` extension:** needs its own `NANOBANANA_API_KEY` and runs as slash commands inside a session; untested headless. See `gemini-cli.md`.
4. **Codex's API path:** the bundled `imagegen` skill has a `scripts/image_gen.py` CLI that calls the Image API with `OPENAI_API_KEY`. It exposes exact size (any width×height with edges in multiples of 16, longest edge ≤ 3840, ratio ≤ 3:1), quality and variant count. Use it only when the user asks for API-level control.

## Notes

- The prompt and every attached image are sent to OpenAI. Apply the same data rules as for code.
- **One-liner for a human at a terminal:** `codex exec --sandbox workspace-write "Generate …, save it as ./assets/x.png" < /dev/null` has Codex copy the file into the project itself (verified, 64 seconds). The collect step above replaces that copy when Claude orchestrates.
- Animated GIF generation sits behind the `image_generation_animation` feature flag, off by default and marked under development in 0.174.0. Untested.
