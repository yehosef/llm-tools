# LLM CLI Tools

A Claude Code skill/plugin for **multi-model LLM orchestration** - route tasks to the right model, run in parallel, synthesize results.

## What This Does

This skill teaches Claude Code how to coordinate multiple LLM CLI tools (Gemini, Codex for OpenAI/ChatGPT models, Claude) for complex tasks:

- **Task Routing**: Send tasks to the model best suited for them
- **Parallel Execution**: Run multiple models simultaneously for consensus
- **Result Synthesis**: Compare, merge, and build consensus from multiple responses
- **Error Recovery**: Fallback chains when tools fail

When you say things like:

- "Review this code with multiple models"
- "Get consensus on this approach"
- "Use Gemini for the large file, then analyze with Claude"
- "Validate this with Codex" / "Ask ChatGPT what it thinks"

Claude will orchestrate the appropriate tools and synthesize the results.

## Task Routing

| Task Type | Primary Model | Why |
|-----------|---------------|-----|
| Large context (>450k) | Claude opus/sonnet or supported Gemini accounts | 1M context on every Claude plan (Codex CLI defaults to 500K on `gpt-6.2-sol`, raisable to 872K) |
| Code review | Codex `-m gpt-6.2-sol` (or `codex exec review`) | Current Codex workhorse plus a dedicated review subcommand |
| Security audit | Claude opus (Opus 5.5, `--effort xhigh`) | Thorough analysis |
| Quick validation | Codex `gpt-6-luna` or Claude haiku (Haiku 5.5) | Fast, lowest-cost options |
| Reasoning/logic | Claude opus or Codex `gpt-6.2-astra` | Frontier reasoning tiers |
| Long autonomous work | Claude fable (Fable 5.2) | Built for long-horizon agentic runs |
| Image generation / editing | Codex (built-in `image_gen`, one job at a time); Antigravity (Nano Banana 2, default mode only) as fallback | Claude has no native image generation, so it writes the brief, has Codex render, then collects and checks the file |
| Gemini opinion on an individual Google account | Antigravity (`agy -p "… @file"`) | Gemini CLI no longer serves individual accounts |
| Audio/video input | Gemini (`@file.mp3`, `@file.mp4`) | Only tool with native audio/video input |

## Supported Tools

| Tool | Provider | Best For |
|------|----------|----------|
| `gemini` | Google | 1M context, video/audio/PDF input, research — for enterprise/paid API-key users (Gemini 4 Hydrogen / 3.1 Pro / 3.6 Flash) |
| `codex` | OpenAI | ChatGPT/OpenAI models from the terminal: code review and agentic coding with the GPT-6.2 family (6.2 Sol, 6.2 Astra, 6.1 Terra, Luna; 6.3 Astra where the account allows it); built-in image generation and live web search |
| `claude` | Anthropic | Security analysis, long-running work with Fable 5.2, Opus 5.5 reasoning, Sonnet 5.5 daily coding, Haiku 5.5 cheap checks; 1M context |
| `agy` (Antigravity) | Google | Gemini access for individual Google accounts (free/Pro/Ultra): Gemini 4 Hydrogen on a weekly quota, with headless image generation and editing (Nano Banana 2) |

> **Gemini consumer transition:** Gemini CLI stopped serving free, Google AI Pro, and Google AI Ultra accounts on June 18, 2026. Google directs those users to Antigravity CLI. Gemini CLI remains supported for Gemini Code Assist Standard/Enterprise and paid Gemini or Enterprise Agent Platform API keys.

## Installation

### Option 1: Plugin Marketplace (Recommended)

```bash
# In Claude Code, run:
/plugin marketplace add yehosef/llm-tools
/plugin install llm-tools
```

### Option 2: Direct Symlink

```bash
# Clone the repo
git clone https://github.com/yehosef/llm-tools.git

# Symlink the skill
ln -s /path/to/llm-tools/skills/llm-cli-tools ~/.claude/skills/llm-cli-tools
```

## Prerequisites

Install the CLI tools you want to use:

```bash
# Gemini
npm install -g @google/gemini-cli

# Codex
npm install -g @openai/codex

# Claude (usually already installed)
npm install -g @anthropic-ai/claude-code

# Antigravity (for individual Google accounts; installs binary `agy`)
curl -fsSL https://antigravity.google/cli/install.sh | bash   # or: brew install --cask antigravity-cli
```

Then authenticate each tool:
- **Gemini**: Run `gemini` and login with Google
- **Codex**: Run `codex` and login with OpenAI/ChatGPT
- **Claude**: Run `claude` and use `/login`

## Usage Examples

Once installed, ask Claude to orchestrate multiple models:

```
"Review this code with all three models and summarize findings"

"Get consensus from Gemini and Codex on this approach"

"Use Gemini for the large log file, then have Claude analyze the summary"

"Run a security audit with Claude opus"

"Make a hero image for the landing page in our brand colours"
```

Claude will automatically:
1. Route to the appropriate model(s)
2. Run in parallel when beneficial
3. Synthesize and compare results
4. Handle errors with fallbacks

## How It Works

This is a **skill** (not a command wrapper). It provides Claude with knowledge about:

- How to call each CLI tool non-interactively
- When to use each tool (task routing table)
- How to run parallel execution
- How to synthesize results from multiple models
- Error recovery and fallback chains

Claude then uses this knowledge + Bash to orchestrate the tools as needed.

## File Structure

```
llm-tools/
├── .claude-plugin/
│   ├── marketplace.json         # Marketplace manifest
│   └── plugin.json              # Plugin manifest
├── skills/
│   └── llm-cli-tools/
│       ├── SKILL.md             # Main skill knowledge
│       ├── test/
│       │   └── validate.sh      # Smoke tests for documented patterns
│       └── references/
│           ├── claude-cli.md    # Claude CLI details
│           ├── gemini-cli.md    # Gemini CLI details
│           ├── codex-cli.md     # Codex CLI details
│           ├── antigravity-cli.md  # Antigravity (agy) details
│           ├── image-generation.md  # Image flow: Claude briefs, Codex renders
│           └── orchestration-patterns.md  # Advanced patterns
├── CLAUDE.md                    # Project instructions for Claude Code
├── CONTRIBUTING.md              # Contribution guidelines
└── README.md
```

## License

BSD
