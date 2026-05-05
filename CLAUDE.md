# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is **`claude-code-workflows`**, a Claude Code plugin marketplace published from `wshobson/agents`. It is **not** a traditional code project — there is no build, no test suite, no CI runtime. The "source" is markdown (agents, skills, commands) plus a marketplace catalog. The only executable code is a standalone Python utility under `tools/` that is unrelated to the plugins themselves.

When asked to add or modify functionality, you are almost always editing markdown content inside `plugins/` and updating the marketplace catalog — not writing application code.

## Repository layout

```
.claude-plugin/marketplace.json   # Top-level catalog: lists all 72 plugins, versions, categories
plugins/<plugin-name>/            # 72 isolated, single-purpose plugins
  .claude-plugin/plugin.json      # Per-plugin manifest (name, version, description, author)
  agents/<agent>.md               # Specialized agents (optional)
  commands/<command>.md           # Slash commands / tools (optional)
  skills/<skill>/SKILL.md         # Agent skills with progressive disclosure (optional)
  README.md                       # Some plugins have their own README
docs/                             # Reference docs: plugins.md, agents.md, agent-skills.md, usage.md, architecture.md
tools/yt-design-extractor.py      # Standalone Python tool (NOT part of the plugin system)
tools/requirements.txt            # Deps for the YT extractor only
Makefile                          # Targets ONLY for the YT extractor tool
```

The `agents/`, `commands/`, `skills/` directory names at the **repo root** in `.gitignore` are conventional Claude install locations — they are intentionally ignored so a developer can `cd` into the repo and have a local Claude install without polluting git.

## How plugins are structured

Every plugin lives in its own directory under `plugins/` with a single, focused purpose (Unix philosophy — describable in 5–10 words). The conventions:

- **Naming**: hyphen-case, lowercase (`python-development`, not `PythonDev`).
- **Minimum content**: at least one agent or one command. Skills are optional.
- **Average size**: ~3.4 components per plugin (Anthropic's 2–8 pattern). Don't bloat plugins.
- **Composability**: cross-plugin coordination happens via orchestrator commands (e.g., `full-stack-orchestration`), not by bundling features into a single plugin.

### Agent files (`plugins/*/agents/*.md`)

Frontmatter is required:

```yaml
---
name: agent-name           # hyphen-case, must match filename
description: One-line capability summary. Use PROACTIVELY for ...
model: opus | sonnet | haiku | inherit
---
```

The `model` field maps to the **three-tier strategy** documented in the README and `docs/agents.md`. Don't pick a tier arbitrarily — match it to the agent's role:

- **opus** — critical architecture, security, ALL code review, language/framework "pro" agents
- **sonnet** — docs, testing, debugging, networking, payments, DX
- **haiku** — fast operational tasks (SEO, deployment, simple docs, content)
- **inherit** — let the user's session default decide (used for cost-sensitive tiers like frontend/mobile)

After the frontmatter, write a comprehensive system prompt: Purpose → Capabilities → (often) Approach/Examples.

### Skill files (`plugins/*/skills/<skill-name>/SKILL.md`)

Skills follow the [Anthropic Agent Skills spec](https://github.com/anthropics/skills/blob/main/agent_skills_spec.md) and use **progressive disclosure**:

```yaml
---
name: skill-name           # hyphen-case, < 1024 chars in description
description: What it does. Use when <explicit trigger>.
---
```

The `Use when ...` clause in the description is the activation trigger and must be explicit — vague triggers cause unwanted activation. Structure the body with progressive disclosure in mind:

1. Frontmatter (always loaded) — name + activation criteria
2. Body instructions (loaded on activation) — core guidance
3. Linked resources/templates (loaded on demand) — examples, large reference data

Skills live in their own directory (`skills/<skill-name>/`), not as flat files, so resources can sit alongside `SKILL.md`.

### Command files (`plugins/*/commands/*.md`)

Commands are slash-invokable as `/<plugin-name>:<command-name>`. The body is a prompt that Claude executes; user arguments are interpolated via the literal token `$ARGUMENTS`. There is no separate command frontmatter schema beyond what individual commands choose to include — follow patterns from neighboring commands in the same plugin.

### Per-plugin manifest (`plugins/*/.claude-plugin/plugin.json`)

Minimal JSON: `name`, `version`, `description`, `author`, `license`. The `name` must match the directory name.

## Adding or changing plugins

When you add a new agent, skill, or command:

1. Place the file in the correct `plugins/<plugin-name>/{agents,commands,skills}/` subdirectory. If no plugin fits, create a new one with a `.claude-plugin/plugin.json`.
2. Match existing frontmatter conventions exactly — the marketplace and Claude Code parse these.
3. **Bump the plugin's `version`** in `plugins/<plugin-name>/.claude-plugin/plugin.json` and the matching entry in the top-level `.claude-plugin/marketplace.json`. The marketplace also has its own `metadata.version` that tracks aggregate changes.
4. New plugins must be registered in `.claude-plugin/marketplace.json` (`plugins[]` array) with category, source path (`./plugins/<name>`), description, version, and author.
5. Don't introduce a plugin that overlaps an existing one's responsibility — extend the existing plugin instead.

## Notable plugins worth understanding before editing

- **`conductor/`** — Implements a Context-Driven Development workflow (Context → Spec & Plan → Implement). Generates an artifact tree under `conductor/` in the user's project (`product.md`, `tracks/`, etc.) and uses templates in `plugins/conductor/templates/`. The commands maintain state across sessions via `setup_state.json`. If editing conductor commands, preserve the artifact paths and template references.
- **`agent-teams/`** — Wraps Claude Code's experimental Agent Teams feature (`CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`). Provides preset team compositions (review, debug, feature, fullstack, research, security, migration). Agent files (`team-lead`, `team-reviewer`, `team-debugger`, `team-implementer`) define team roles; commands spawn/coordinate them.
- **Orchestrator plugins** (e.g., `full-stack-orchestration`, `security-scanning`, `incident-response`) — Their commands compose multiple agents from *other* plugins. When you change an agent's name or model, search orchestrator commands for references.

## The `tools/` directory and Makefile

`tools/yt-design-extractor.py` is a self-contained Python CLI for extracting transcripts/keyframes/OCR/colors from YouTube videos to feed to design agents. It has nothing to do with the plugin marketplace and is the **only** thing the Makefile targets cover.

Common Makefile targets (all operate on the YT extractor only):

```bash
make install-ocr        # apt/brew install tesseract-ocr + ffmpeg
make install            # pip install -r tools/requirements.txt
make install-easyocr    # optional: torch + easyocr (~2GB)
make deps               # show what's installed
make check              # verify the script is callable
make run URL=<youtube-url>            # basic extraction
make run-full URL=<youtube-url>       # OCR + colors + scene detect
make run-ocr URL=<youtube-url>        # OCR only
make run-transcript URL=<youtube-url> # transcript + metadata only
make clean              # rm -rf yt-extract-*
```

Variables: `INTERVAL` (frame interval in seconds, default 30), `OUTPUT` (output dir), `ENGINE` (`tesseract` default, or `easyocr`).

There is **no project-wide build, lint, or test command**. Don't invent one.

## Working on the marketplace catalog

`.claude-plugin/marketplace.json` is the source of truth that Claude Code reads when a user runs `/plugin marketplace add wshobson/agents`. Keep entries consistent:

- Each plugin entry needs: `name`, `source` (`./plugins/<name>`), `description`, `version`, `author`, `homepage`, `license`, `category`.
- The `version` in this file should match the plugin's own `plugin.json` version.
- Categories are reused across plugins (`development`, `workflows`, `security`, `documentation`, etc.) — pick from existing ones rather than inventing new ones.

## Conventions to follow

- **Hyphen-case** everywhere — filenames, plugin names, agent names, skill names.
- **Frontmatter is non-optional** for agents and skills; the marketplace and Claude Code parse it.
- **Don't edit `docs/*.md`** to add new plugin features — those are reference summaries. Add the feature in `plugins/`, then sync the relevant doc page (`plugins.md`, `agents.md`, `agent-skills.md`) so counts and tables match.
- **Don't add a CI/test framework** to validate markdown — none exists, and the current contributor flow doesn't expect one.
