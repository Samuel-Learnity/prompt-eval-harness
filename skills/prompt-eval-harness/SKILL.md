---
name: prompt-eval-harness
description: Use when building or iterating on an LLM-powered feature and you need to measure prompt quality objectively — creates a reusable evaluation harness with LLM-generated test cases, dual grading (model-as-judge + deterministic validators), aggregate scoring, and an auto-improvement loop that proposes prompt edits and re-runs until a target score is reached. Trigger on "eval my prompt", "prompt eval", "test this prompt", "how good is this prompt", "regression test prompt", "improve my prompt", "iterate on prompt".
---

# Prompt Eval Harness

## Overview

A prompt evaluation harness is the systematic way to answer *"is my prompt actually good?"* It replaces vibes with numbers by running a prompt against a fixed dataset of test cases and scoring outputs two ways:

1. **Model-as-judge** — another LLM call grades the output against task-specific criteria
2. **Deterministic validator** — code checks hard constraints (valid JSON, compiles, matches regex, passes unit tests)

The final score is the average. Iterate on the prompt → re-run the eval → compare scores.

**Core principle:** always have BOTH a subjective grader (flexibility) and an objective grader (ground truth). Model-judge alone is gameable; syntax-check alone misses quality.

## When to Use

- Building any feature where an LLM generates structured output (code, JSON, SQL, regex, extractions, classifications)
- Comparing two prompt versions or two models
- Setting up regression tests for a production prompt
- Tuning temperature / system prompt / few-shot examples with measurable feedback

**Don't use for:** one-shot exploratory prompts, free-form creative writing with no ground truth, or tasks where a single human review is cheaper than building the harness.

## The 5-Component Architecture

Every prompt eval harness has exactly these five pieces. Keep them in separate functions so you can swap any one independently.

| Component | Responsibility | Swappable? |
|---|---|---|
| `generate_dataset()` | Produce test cases (LLM-generated or hand-written) | yes — can be static JSON |
| `run_prompt(test_case)` | Run the prompt-under-test, return raw output | yes — this is what you iterate on |
| `grade_by_model(test_case, output)` | LLM judge returns structured score + reasoning | rarely |
| `grade_deterministic(output, test_case)` | Code-based validator returns 0 or 10 | domain-specific |
| `run_eval(dataset)` | Loop, aggregate, print average | never |

## Test Case Schema

A test case is a dict with at minimum:

```python
{
    "task": "Natural language description of what the prompt should do",
    "format": "json" | "python" | "sql" | ...,  # drives the deterministic validator
    "solution_criteria": "What makes a good answer — fed to the model judge"
}
```

Add fields as needed (`expected_output`, `inputs`, `difficulty`, `tags`), but keep `task` + `solution_criteria` as the required contract. The model judge reads `solution_criteria`; the deterministic validator reads `format`.

## Reference Implementation

Generic, domain-agnostic. Copy this file and adapt the three marked spots.

```python
import json, re, ast
from statistics import mean
from anthropic import Anthropic
from dotenv import load_dotenv

load_dotenv()
client = Anthropic()
MODEL = "claude-haiku-4-5"  # fast + cheap for eval loops

# ---- thin chat helper ----
def chat(messages, system=None, temperature=1.0, stop_sequences=None, max_tokens=1000):
    params = {"model": MODEL, "max_tokens": max_tokens, "messages": messages,
              "temperature": temperature, "stop_sequences": stop_sequences or []}
    if system: params["system"] = system
    return client.messages.create(**params).content[0].text

def _json_from_model(prompt):
    """Force JSON output via prefill + stop sequence."""
    messages = [{"role": "user", "content": prompt},
                {"role": "assistant", "content": "```json"}]
    return json.loads(chat(messages, stop_sequences=["```"]))

# ---- 1. DATASET GENERATION (adapt the prompt to your domain) ----
def generate_dataset(n=10):
    prompt = f"""
Generate {n} test cases for evaluating a prompt that {{YOUR TASK DESCRIPTION HERE}}.
Return a JSON array. Each item: {{"task": str, "format": str, "solution_criteria": str}}.
Vary difficulty. Focus on tasks solvable with a single short output.
"""
    return _json_from_model(prompt)

# ---- 2. THE PROMPT UNDER TEST (this is what you iterate on) ----
def run_prompt(test_case):
    prompt = f"""
Please solve the following task:
{test_case["task"]}

* Respond only with the requested format
* Do not add commentary
"""
    messages = [{"role": "user", "content": prompt},
                {"role": "assistant", "content": "```"}]
    return chat(messages, stop_sequences=["```"])

# ---- 3. MODEL JUDGE (usually reusable as-is) ----
def grade_by_model(test_case, output):
    eval_prompt = f"""
You are an expert reviewer. Evaluate this AI-generated solution.

Task: <task>{test_case["task"]}</task>
Solution: <solution>{output}</solution>
Criteria: <criteria>{test_case["solution_criteria"]}</criteria>

Return JSON with fields in this order:
- "strengths": string[] (1-3 items)
- "weaknesses": string[] (1-3 items)
- "reasoning": string
- "score": number (1-10)
"""
    return _json_from_model(eval_prompt)

# ---- 4. DETERMINISTIC VALIDATORS (add one per format you support) ----
def validate_json(text):
    try: json.loads(text.strip()); return 10
    except json.JSONDecodeError: return 0

def validate_python(text):
    try: ast.parse(text.strip()); return 10
    except SyntaxError: return 0

def validate_regex(text):
    try: re.compile(text.strip()); return 10
    except re.error: return 0

VALIDATORS = {"json": validate_json, "python": validate_python, "regex": validate_regex}

def grade_deterministic(output, test_case):
    validator = VALIDATORS.get(test_case["format"])
    return validator(output) if validator else 10  # skip if no validator

# ---- 5. RUNNER ----
def run_test_case(tc):
    output = run_prompt(tc)
    judge = grade_by_model(tc, output)
    syntax = grade_deterministic(output, tc)
    return {"output": output, "test_case": tc,
            "score": (judge["score"] + syntax) / 2,
            "reasoning": judge["reasoning"]}

def run_eval(dataset):
    results = [run_test_case(tc) for tc in dataset]
    avg = mean(r["score"] for r in results)
    print(f"Average score: {avg:.2f}")
    return results
```

## Typical Workflow

1. **Bootstrap the dataset once.** Call `generate_dataset()`, review it by hand, save to `dataset.json`. Fix obvious bad cases. The dataset is now *frozen* — never regenerate mid-iteration, or scores become incomparable.
2. **Run baseline eval.** Record the average score.
3. **Change one thing** in `run_prompt()` (system prompt, example, instruction wording).
4. **Re-run eval** on the same frozen dataset. Compare average.
5. **Keep the change if score went up**, revert otherwise. Inspect individual `reasoning` fields for cases that regressed.
6. **Parallelize** when the dataset grows: wrap `run_test_case` in `concurrent.futures.ThreadPoolExecutor` — each test case is independent.

## Adapting to Other Domains

Three spots to change:

1. **`generate_dataset()` prompt** — describe your task and output format.
2. **`run_prompt()`** — this IS the prompt you're evaluating. Start simple, iterate.
3. **`VALIDATORS` dict** — add deterministic checks for your format:
   - SQL: try `sqlparse.parse()` or run against a test DB
   - Extraction JSON: validate against a `pydantic` schema
   - Classification: exact-match against `test_case["expected_label"]`
   - Code: `exec` in sandbox against unit tests from `test_case["tests"]`
   - Natural language: skip the deterministic grader, lean on the model judge
4. **Model judge criteria** — if you have domain-specific rubrics (security, performance, etc.), extend `grade_by_model()` to return additional scored dimensions.

## Quick Reference

| Symptom | Fix |
|---|---|
| Model judge is too lenient | Add explicit "be strict" + concrete failure examples in `eval_prompt` |
| Scores jump between runs | Set `temperature=0` on the judge call; keep prompt-under-test temperature as-is |
| Can't JSON-parse the judge | Prefill with `"```json"` + `stop_sequences=["```"]` (already done above) |
| Dataset feels unrepresentative | Hand-author 20% of cases covering known failure modes |
| Eval is slow | ThreadPoolExecutor over test cases (they're independent) |
| Score went up but outputs look worse | The judge criteria are miscalibrated — tighten `solution_criteria` |

## Common Mistakes

- **Regenerating the dataset between iterations.** Scores are now incomparable. Freeze it.
- **Using only the model judge.** The judge will happily give 8/10 to syntactically broken output. Deterministic check catches this.
- **Using only the deterministic check.** Valid JSON ≠ correct JSON. You need both.
- **Averaging away signal.** Always also print the worst 3 cases — that's where iteration pays off.
- **Evaluating with the same model used in `run_prompt`.** OK for quick loops, but for final numbers use a stronger model as judge to avoid self-preference bias.
- **No baseline.** Without a "dumb prompt" baseline score, you don't know if your changes are doing anything.

## Iterative Improvement Loop

After a baseline eval, the harness can self-improve: analyze the worst cases, propose targeted prompt edits, re-run the eval on the frozen dataset, and keep iterating until a target score is hit or no more gains appear.

**How it works:**

1. **`analyze_failures(results, k=3)`** — surfaces the `k` lowest-scoring cases with their outputs and judge reasoning. This becomes the signal for improvement.
2. **`propose_improvement(current_prompt_template, failures)`** — LLM call that proposes ONE concrete edit to the prompt (new instruction, reordering, added constraint, few-shot example). Returns a diff rationale + the new prompt template.
3. **`iterate(prompt_template, dataset, target=9.0, max_iters=5)`** — orchestrates the loop: eval → analyze → propose → apply → re-eval. Stops early if `target` is reached, if the score plateaus, or after `max_iters`.

**Key invariant:** the dataset is frozen across iterations. Only the prompt template changes. That's the only way deltas are meaningful.

```python
# ---- 6. IMPROVEMENT LOOP ----
def analyze_failures(results, k=3):
    worst = sorted(results, key=lambda r: r["score"])[:k]
    return [{"task": r["test_case"]["task"],
             "output": r["output"],
             "score": r["score"],
             "reasoning": r["reasoning"]} for r in worst]

def propose_improvement(current_prompt_template, failures):
    meta_prompt = f"""
You are a prompt engineering expert. Improve the following prompt template based on concrete failures.

CURRENT PROMPT TEMPLATE (Python f-string, variables in {{braces}} must be preserved verbatim):
<prompt>
{current_prompt_template}
</prompt>

WORST-SCORING CASES FROM THE LAST EVALUATION:
<failures>
{json.dumps(failures, indent=2)}
</failures>

Your job:
1. Identify the single most impactful weakness shared across these failures.
2. Propose ONE targeted edit to the prompt that would address it (new instruction, reordering, explicit constraint, or a short few-shot example).
3. Preserve all existing {{variable}} placeholders exactly.
4. Do not rewrite the whole prompt unless absolutely necessary.

Return JSON:
- "diagnosis": string (what pattern of failure you spotted)
- "change_summary": string (one sentence describing the edit)
- "new_prompt_template": string (the full updated prompt, ready to use)
"""
    return _json_from_model(meta_prompt)

def iterate(prompt_template, dataset, target=9.0, max_iters=5, plateau_epsilon=0.1):
    """
    prompt_template: a Python f-string with a {task} placeholder (and any others
    your run_prompt needs). We rebuild run_prompt on each iteration so the eval
    re-runs against the new template.
    """
    history = []
    current = prompt_template

    def make_run_prompt(template):
        def _rp(test_case):
            prompt = template.format(task=test_case["task"])
            messages = [{"role": "user", "content": prompt},
                        {"role": "assistant", "content": "```"}]
            return chat(messages, stop_sequences=["```"])
        return _rp

    global run_prompt  # swap the module-level run_prompt used by run_test_case

    for i in range(max_iters):
        run_prompt = make_run_prompt(current)
        print(f"\n=== Iteration {i} ===")
        results = run_eval(dataset)
        avg = mean(r["score"] for r in results)
        history.append({"iter": i, "score": avg, "prompt": current})

        if avg >= target:
            print(f"✅ Target {target} reached at iteration {i}.")
            break

        if i > 0 and abs(avg - history[-2]["score"]) < plateau_epsilon:
            print(f"⏹  Plateau detected (Δ<{plateau_epsilon}). Stopping.")
            break

        failures = analyze_failures(results, k=3)
        proposal = propose_improvement(current, failures)
        print(f"Diagnosis: {proposal['diagnosis']}")
        print(f"Change:    {proposal['change_summary']}")
        current = proposal["new_prompt_template"]

    return history
```

**Usage:**

```python
TEMPLATE = """
Please solve the following task:
{task}

* Respond only with the requested format
* Do not add commentary
"""

history = iterate(TEMPLATE, dataset, target=9.0, max_iters=5)
# history[-1]["prompt"] is your best prompt
# history[-1]["score"] is your best average
```

**Guardrails (read before enabling the loop):**

- **Overfitting risk.** If you iterate too many times on the same dataset, the proposer starts "patching" specific cases. Keep a holdout set (20% of the dataset) that `iterate()` never sees — validate the final prompt on it before shipping.
- **Cost.** Each iteration = `len(dataset) × 2` LLM calls (prompt + judge) plus one proposer call. With 10 cases and 5 iterations that's ~110 calls. Use `claude-haiku-4-5` for the inner loop, switch to a stronger model only for the final validation.
- **Lock the judge.** Use `temperature=0` for `grade_by_model` during iteration, otherwise score jitter will masquerade as improvement.
- **Accept only monotonic gains.** Optionally, reject a proposal if the new score is lower than the previous iteration — rollback to the previous template and ask for a different proposal. Simple guard: `if new_avg < history[-2]["score"] - 0.2: rollback`.
- **Log every iteration** to `results/iter-{i}.json` with prompt + results. You'll want to diff them later.
- **Always print the diff** between old and new template, not just the proposal's summary — the LLM sometimes "improves" by silently weakening constraints.

## File Layout

```
your-project/
  eval/
    harness.py       # the 5 functions above
    dataset.json     # frozen test cases
    run.py           # `from harness import run_eval; run_eval(json.load(open("dataset.json")))`
    results/         # timestamped JSON dumps per iteration
```

Commit `dataset.json` to git. Commit `results/` to track prompt improvements over time.
