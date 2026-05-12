# Project 3 — Code Review Helper

> **Difficulty: ⭐⭐⭐ Advanced · Time: 6–12 hours · Code required: Yes**
> Previous: [← Document Q&A](./02-document-qa.md)

---

## 🎯 What you'll build

An AI code reviewer that checks pull requests against *your team's* style guide and conventions — not generic advice. It runs locally (or in CI), reads diffs, and posts structured feedback.

This is where you graduate from "user of AI" to "builder of AI tools." Real value, real complexity.

```mermaid
flowchart LR
    PR[📝 PR / diff] --> Parse[Parse changed files]
    Parse --> Filter[Filter to relevant<br/>file types]
    Filter --> Context[Load relevant style<br/>guide sections]
    Context --> Prompt[Build review prompt]
    Prompt --> LLM[LLM reviews]
    LLM --> Output[Structured findings<br/>severity, file, line, fix]
    Output --> Post[Post as comment<br/>or print to console]

    style PR fill:#dbeafe
    style Output fill:#dcfce7
    style LLM fill:#ede9fe
```

---

## What makes this hard (in a good way)

The naive version — "give the AI the diff, ask for comments" — produces vague, generic feedback. The whole game is in:

1. **Loading the right context** so the AI knows your conventions
2. **Constraining output** so feedback is specific and actionable
3. **Filtering signal from noise** so it doesn't nitpick everything
4. **Integrating into a workflow** so it actually gets used

If you can solve all four, you've built something genuinely useful.

---

## Prerequisites

- Comfortable Python or TypeScript (this project uses Python — adapt as you like)
- `git` installed
- API access (Anthropic, OpenAI, or your provider of choice)
- A project with **at least a few hundred lines of code** to test against

---

## Step 1 — Define your style guide

The single most important step. Without this, your reviewer is a generic linter.

Create `style_guide.md` in your project. Format it as numbered rules with examples. Real example:

```markdown
# Our Python Style Guide

## R1. Function docstrings
Every public function must have a docstring with:
- Brief one-line summary
- Args (with types)
- Returns (with type)
- Raises (if applicable)

❌ Bad:
def calculate_total(items):
    return sum(i.price for i in items)

✅ Good:
def calculate_total(items: list[Item]) -> float:
    """Sum the prices of all items.

    Args:
        items: List of Item objects with a .price attribute.

    Returns:
        Total price as a float.
    """
    return sum(i.price for i in items)

## R2. Error messages must be actionable
Error messages must tell the user what to do about the problem.

❌ Bad: raise ValueError("Invalid input")
✅ Good: raise ValueError(f"Expected int, got {type(x).__name__}. Pass an integer count.")

## R3. No bare except
Never catch `Exception` or use a bare `except`. Catch specific exceptions.

## R4. Avoid mutating function arguments
Don't modify input lists, dicts, or objects. Return new ones instead.
```

Real style guides have 20–50 rules. The fewer, sharper rules you start with, the better the reviewer.

---

## Step 2 — Build the reviewer script

Create `review.py`:

```python
import subprocess
import sys
from pathlib import Path
from anthropic import Anthropic

anth = Anthropic()

# Load style guide
STYLE_GUIDE = Path("style_guide.md").read_text()

# File extensions to review
REVIEWABLE = {".py", ".pyi"}

def get_diff(base_ref: str = "main") -> str:
    """Get the diff of the current branch against base_ref."""
    return subprocess.check_output(
        ["git", "diff", f"{base_ref}...HEAD", "--unified=10"],
        text=True
    )

def get_changed_files(base_ref: str = "main") -> list[str]:
    """List of files changed in this branch."""
    out = subprocess.check_output(
        ["git", "diff", f"{base_ref}...HEAD", "--name-only"],
        text=True
    )
    return [f for f in out.strip().split("\n")
            if Path(f).suffix in REVIEWABLE]

def review_diff(diff: str) -> str:
    """Send diff + style guide to Claude, get structured review."""
    prompt = f"""You are a senior code reviewer at our team. Review the following
diff against our style guide. Be specific. Be brief. Don't nitpick.

<style_guide>
{STYLE_GUIDE}
</style_guide>

<diff>
{diff}
</diff>

<instructions>
For each genuine issue, output a finding in this exact format:

[SEVERITY] file_path:line_number — rule_id
  Issue: One sentence describing the problem.
  Fix: One sentence describing the fix.

SEVERITY is one of:
- BLOCKER — must fix before merging
- WARNING — should fix
- NIT — minor; reviewer discretion

If no issues found, say exactly: "No findings — looks good."

Do not comment on style preferences not in the style guide.
Do not repeat findings.
Group findings by file.
</instructions>"""

    response = anth.messages.create(
        model="claude-opus-4-7",
        max_tokens=2000,
        messages=[{"role": "user", "content": prompt}]
    )
    return response.content[0].text

def main():
    base = sys.argv[1] if len(sys.argv) > 1 else "main"
    files = get_changed_files(base)
    if not files:
        print("No reviewable files changed.")
        return

    print(f"Reviewing {len(files)} file(s) against {base}...\n")
    diff = get_diff(base)
    if not diff:
        print("Empty diff.")
        return

    review = review_diff(diff)
    print(review)

if __name__ == "__main__":
    main()
```

Run it on a branch:

```bash
python review.py main
```

---

## Step 3 — Make it useful

The script works, but real teams need more. Add these in order:

### 3a. Skip generated files and fixtures

Add a config:

```python
SKIP_PATTERNS = [
    "**/migrations/**",
    "**/*_pb2.py",
    "**/test_fixtures/**",
    "**/__init__.py",
]
```

Filter `files` against these before reviewing.

### 3b. Include nearby context

A diff alone is missing context. Load the surrounding function for each change:

```python
def get_function_context(file_path: str, line: int) -> str:
    """Return the full function/class containing this line."""
    # Use ast module to find enclosing def/class
    # Return its source
    ...
```

This single change dramatically improves review quality, because the AI can see what variables and helpers are in scope.

### 3c. Add a "what changed and why" summary

Before the line-by-line review, ask the AI for a one-paragraph summary of the change. Useful for the PR description, and primes the model for better detail review.

### 3d. Run as a Git pre-push hook (or CI)

For local use, save as `.git/hooks/pre-push`:

```bash
#!/bin/bash
python review.py origin/main
```

For CI, add a GitHub Action that runs `review.py` and posts the output as a PR comment.

---

## Architecture decisions worth thinking about

### Diff-only vs. whole-file review

| Approach | Pros | Cons |
|----------|------|------|
| **Diff only** | Cheap, fast, focused | Misses issues outside the changed lines |
| **Whole file** | Catches drift in untouched code | Slower, expensive, more noise |
| **Diff + surrounding function** | Best balance for most teams | More complex implementation |

Start with diff-only. Upgrade if you find quality issues.

### One LLM call vs. many

| Approach | Pros | Cons |
|----------|------|------|
| **One big prompt** | Simple. Model sees full context. | Hits context limits on large PRs |
| **Per-file prompts** | Scales to large PRs | Loses cross-file context |
| **Per-rule prompts** | Each rule gets full attention | Many calls = slow & expensive |

For files under ~2000 lines of changes, one big prompt works. Above that, split per-file.

---

## ✅ Success criteria

- [ ] Runs on real diffs from a real project
- [ ] Findings reference specific files and line numbers
- [ ] Severity levels are meaningful (not everything is BLOCKER)
- [ ] At least 70% of findings are *actually useful* (you'd fix them)
- [ ] False positive rate is low enough that the team would actually use it

The last bullet is the real test. If teammates ignore the bot, the project failed regardless of how clever the code is.

---

## 🚀 Stretch goals

### 1. Track false positives and false negatives
After each review, mark findings as "useful" / "noise" / "missed-issue". Use this data to refine your prompt.

### 2. Add a "fix suggestion" mode
For each finding, have the model produce a code suggestion in unified diff format. Show it inline.

### 3. Auto-tagging by reviewer type
Different rules need different lenses: security, performance, readability, testing. Run separate reviewer prompts per category, then merge.

### 4. Learn from past PR comments
Train your prompt against the actual feedback your team has given historically. Have the model emulate that voice.

### 5. Compare two models
Run review with Claude *and* GPT, show both. Surprisingly often, they catch different things.

---

## Common pitfalls

❌ **The reviewer comments on everything.** → Tighten your prompt: "Only flag issues that clearly violate a rule in the style guide. If in doubt, skip it."

❌ **Generic "code could be more readable" feedback.** → Your style guide isn't specific enough. Add concrete rules with examples.

❌ **Doesn't catch obvious bugs.** → Add a "Look for: bugs, race conditions, off-by-ones, error handling gaps" section to the prompt.

❌ **Too slow for CI.** → Cache the style guide. Use a smaller, faster model for the first pass and only escalate to a bigger model on PRs flagged risky.

---

## What you'll have learned

By the end of this project you understand:
- How to design a prompt that produces actionable, structured output
- How to integrate AI into a developer workflow (not just chat)
- The gap between "AI can review code" demos and AI code review that teams actually want
- How to debug AI quality issues — by changing the prompt, the context, or the format

This is the pattern for nearly every AI-powered developer tool that's currently being built into a real business. You now know how it works.

---

## ✅ Course complete!

If you've finished all three projects, you've gone from zero to genuine working knowledge of AI:

- 🟦 You understand how it works
- 🟨 You can pick the right tools
- 🟩 You can write prompts that produce real value
- 🟪 You have a workflow that compounds
- 🛠️ You've built three real things

**That's the whole course.** From here, the path is build, ship, repeat.

If something in this course helped, consider:
- ⭐ Starring this repo so others find it
- 🐛 [Opening an issue](https://github.com/YOUR-USERNAME/ai-mastery/issues) for bugs or improvements
- 🤝 [Submitting a PR](../CONTRIBUTING.md) for content additions

Good luck out there.

---

<table>
<tr>
<td align="left"><a href="./02-document-qa.md">← Project 2: Document Q&A</a></td>
<td align="right"><a href="../README.md">Back to course home →</a></td>
</tr>
</table>
