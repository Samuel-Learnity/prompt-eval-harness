# prompt-eval-harness

A reusable **prompt evaluation harness** packaged as a Claude Code skill, extracted from Anthropic's official prompt engineering course.

Turn prompt iteration from a gut-feel exercise into a measured workflow: LLM-generated test cases, dual grading (model-as-judge + deterministic validator), aggregate scoring, and an auto-improvement loop that proposes targeted prompt edits and re-runs the eval until a target score is reached.

![Workflow](docs/workflow.svg)

## Why

Most teams still evaluate their LLM prompts by eye, on a handful of cases they already know. That makes regressions invisible, model comparisons unreliable, and every iteration a bet informed by intuition. A prompt running in production is a software artifact like any other and deserves the same treatment: a frozen test dataset, a reference score, a regression signal, and a history of versions.

Anthropic's official prompt engineering course dedicates a full section to this exact problem. This repository packages that workflow as a Claude Code skill so you can drop it into any project in seconds.

## What's in the box

```
prompt-eval-harness/
├── README.md                  # this file
├── skills/
│   └── prompt-eval-harness/
│       ├── SKILL.md           # full reference (architecture, reference impl, iterate loop)
│       └── README.md          # install & usage
├── docs/
│   └── workflow.svg           # visual diagram of the evaluation loop
└── examples/
    └── anthropic-course-reference.ipynb   # the original notebook from the course
```

## The workflow in three pieces

1. **A frozen dataset of test cases.** Generated once (by a model or by hand), then never regenerated between iterations. The gel is the critical invariant: without it, two versions of a prompt are scored on different samples, and you end up measuring noise instead of progress.

2. **A dual grading grid.** A model judge evaluates perceived quality against per-case criteria, while a deterministic validator checks hard constraints (JSON parses, code compiles, regex compiles). Scores are averaged — the judge alone is gameable, the validator alone is semantically blind.

3. **An explicit improvement loop.** `iterate()` isolates the lowest-scoring cases, asks a model to diagnose the shared failure pattern and propose a targeted edit to the prompt, then re-runs the eval on the frozen dataset. It stops when a target score is reached or a plateau is detected.

See [`skills/prompt-eval-harness/SKILL.md`](skills/prompt-eval-harness/SKILL.md) for the full reference, including the generic Python implementation and anti-overfitting guardrails.

## Installation

### As a Claude Code skill (recommended)

```bash
git clone https://github.com/<you>/prompt-eval-harness.git
cp -r prompt-eval-harness/skills/prompt-eval-harness ~/.claude/skills/
```

Open a new Claude Code conversation and trigger the skill with any of:

- "eval my prompt"
- "test this prompt"
- "how good is this prompt"
- "improve my prompt"
- "iterate on prompt"

Claude will load `SKILL.md` and scaffold a harness tailored to your task.

### Project-scoped install

Drop the skill directory inside your project's `.claude/skills/` instead:

```bash
cp -r prompt-eval-harness/skills/prompt-eval-harness /path/to/project/.claude/skills/
```

### Requirements at runtime

The generated harness code uses:

- Python 3.9+
- `anthropic` (`pip install anthropic`)
- `python-dotenv` (`pip install python-dotenv`)
- `ANTHROPIC_API_KEY` available in the environment

These are only needed when running a generated harness — not to install the skill itself.

## Reference notebook

[`examples/anthropic-course-reference.ipynb`](examples/anthropic-course-reference.ipynb) contains the original implementation from Anthropic's prompt engineering course, instantiated on an AWS-focused task (Python / JSON / Regex generation). It is kept verbatim as a reference for the domain-specific shape of a complete harness.

## Credit

The methodology belongs to Anthropic's prompt engineering course. This repository only packages it for reuse.

## License

MIT — see [`LICENSE`](LICENSE).
