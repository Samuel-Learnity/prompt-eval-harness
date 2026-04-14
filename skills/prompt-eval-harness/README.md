# prompt-eval-harness

A Claude Code skill that sets up a reusable prompt evaluation harness: LLM-generated test cases, dual grading (model-as-judge + deterministic validators), aggregate scoring, and an auto-improvement loop (`iterate()`) that analyzes failures, proposes targeted prompt edits, and re-runs the eval until a target score is reached.

## Installation

### Claude Code (personal skill)

```bash
unzip prompt-eval-harness.zip -d ~/.claude/skills/
```

That's it. Claude Code auto-discovers skills in `~/.claude/skills/` at session start. Open a new conversation and the skill will be available.

To verify:

```bash
ls ~/.claude/skills/prompt-eval-harness/SKILL.md
```

### Project-scoped install

If you want the skill available only inside one project, drop it in the project's `.claude/skills/` directory instead:

```bash
unzip prompt-eval-harness.zip -d /path/to/project/.claude/skills/
```

### Other agent environments

- **Codex:** `unzip prompt-eval-harness.zip -d ~/.agents/skills/`
- **Copilot CLI / Gemini CLI:** see your platform's skill-loading docs

## Usage

Once installed, trigger the skill with any of:

- "eval my prompt"
- "test this prompt"
- "how good is this prompt"
- "build a prompt eval for X"
- "regression test prompt"

Claude will load `SKILL.md`, then scaffold a harness adapted to your task (dataset generator, `run_prompt`, model judge, deterministic validator, runner).

## Requirements

The generated harness code uses:

- Python 3.9+
- `anthropic` SDK (`pip install anthropic`)
- `python-dotenv` (`pip install python-dotenv`)
- `ANTHROPIC_API_KEY` set in your environment or `.env`

These are only needed when you *run* the harness the skill produces — not for installing the skill itself.

## Uninstall

```bash
rm -rf ~/.claude/skills/prompt-eval-harness
```

## What's in the skill

- `SKILL.md` — the full reference (architecture, reference implementation, adaptation guide, common mistakes)
- `README.md` — this file
