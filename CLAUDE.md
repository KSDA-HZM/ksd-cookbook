# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose

Personal cookbook of Claude Code skills. Each subdirectory under `skills/` is a self-contained skill with a `SKILL.md` (the executable prompt), `README.md` (user-facing docs), and optional support files.

## Skills

### `kitchen-rai` — Automated Multi-Agent Critique

Spawns parallel specialist agents to critique plans/work iteratively until all pass or max cycles (default 3) is reached. Runs BEFORE `grill-me` if both are triggered.

Key files:
- `skills/kitchen-rai/SKILL.md` — main workflow (steps 0-8)
- `skills/kitchen-rai/references/field-guide.md` — task-type-to-fields mapping (security, performance, correctness, etc.)
- `skills/kitchen-rai/agents/base-critic.md` — per-agent prompt template

Output goes to `skills/kitchen-rai/.kitchen-rai-workspace/<task>/<cycle-N>/`. Folder is git-ignored via `.*-workspace/`.

### `grill-me` — Relentless User Interview

Asks one question at a time via `AskUserQuestion` until all design decisions are resolved. Human-in-the-loop. Codebase answers preferred over asking.

Key files:
- `skills/grill-me/SKILL.md` — interview rules
- `skills/grill-me/LICENSE` — MIT

## Development

No build, lint, or test commands. To add a skill: create `skills/<name>/` with `SKILL.md` + `README.md`, optionally add `agents/`, `references/`, or other support files.
