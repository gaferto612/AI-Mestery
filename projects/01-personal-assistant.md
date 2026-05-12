# Project 1 — Personal AI Assistant

> **Difficulty: ⭐ Beginner · Time: 2–4 hours · Code required: No**
> Previous: [← Verification & Safety](../module-04-workflow/03-verification.md) · Next: [Document Q&A Bot →](./02-document-qa.md)

---

## 🎯 What you'll build

A personal **prompt template library** tailored to *your* work — not a generic one. By the end you'll have 10–15 prompts you actually use every week, organized for instant access.

This is the lowest-tech, highest-leverage project in the course. No code. Just thinking, writing, and refining.

```mermaid
flowchart LR
    Audit[1. Audit your week] --> Map[2. Map repeating tasks]
    Map --> Draft[3. Draft prompts<br/>using the 6-element template]
    Draft --> Test[4. Test on real tasks]
    Test --> Refine[5. Refine based on results]
    Refine --> Library[📚 Your library]

    style Library fill:#dcfce7,stroke:#166534
```

---

## Why this project first

You can spend months tweaking AI tools and never see real value. But spend one focused afternoon building a personal library, and your AI productivity changes permanently. Within a week, most of your AI work starts from a saved template.

---

## Step 1 — Audit your week (20 min)

Open a doc. List every recurring task you do where AI *might* help. Be generous — include even small things.

Use these prompts to dig:

- **Writing:** What kinds of emails do I send weekly? What documents do I draft?
- **Reading:** What do I have to summarize or skim?
- **Thinking:** What decisions do I make repeatedly?
- **Coding (if applicable):** What boilerplate do I write? What do I debug often?
- **Learning:** What am I trying to learn?
- **Communication:** Who do I write to often, and in what tone?

Aim for 15–25 candidate tasks. Don't filter yet.

---

## Step 2 — Pick your top 10 (10 min)

Score each task on two axes:

```mermaid
flowchart LR
    subgraph Top["✅ Top priority: build a prompt"]
        TR[High frequency<br/>+ Clear AI fit]
    end
    subgraph Maybe["🟡 Maybe: prompt if easy"]
        TM[High frequency<br/>+ Less obvious AI fit]
    end
    subgraph Skip["❌ Skip"]
        TS[Low frequency<br/>OR Poor AI fit]
    end
```

Pick your top 10 from the "clear AI fit" group.

---

## Step 3 — Draft your prompts (90 min)

For each task, use the 6-element template from [Lesson 3.1](../module-03-prompting/01-anatomy.md):

```
ROLE: You are a [specific role].
TASK: [The exact job in one or two sentences.]
CONTEXT:
- [Background fact 1]
- [Background fact 2]
- [Audience / situation]
CONSTRAINTS:
- [Length / tone / what to avoid]
- If uncertain, say so.
OUTPUT FORMAT:
[Exact structure]
EXAMPLES OF GOOD OUTPUT:
[1-3 examples, if you have them]
```

Use the [Prompt Builder widget](../interactive/prompt-builder.html) to help structure each one.

### Concrete examples to give you the shape

If you're a **marketer**, your library might include:
1. "Draft a launch email" (with your brand voice + product context)
2. "Compress a long Slack message into a Linkedin post"
3. "Critique my landing page copy as a skeptical customer"
4. "Generate 10 headline variations for an A/B test"
5. "Summarize this user research call into action items"

If you're a **developer**, more like:
1. "Code review this PR as a senior engineer"
2. "Explain this error message and likely cause"
3. "Generate unit tests for this function"
4. "Refactor this code for readability"
5. "Document this module for new contributors"

If you're a **student or researcher**:
1. "Summarize this paper in 3 bullets for my literature review"
2. "Compare these two papers' methods"
3. "Quiz me on this material"
4. "Explain this concept three ways: simple, intermediate, expert"
5. "Generate counter-arguments to this thesis"

---

## Step 4 — Test each one (60 min)

For every prompt, run it on a **real task you actually have** right now. Not a fake test. A real one.

Note what happens:
- Did the output need significant editing?
- Did you add specific instructions you should bake into the prompt?
- Was the format reliable, or did it drift?

---

## Step 5 — Refine and save (30 min)

For each prompt, write a final v2 that incorporates what you learned. Save them with these fields:

```markdown
## [Prompt name]

**Use when:** [trigger situation]
**Best model:** [Claude / GPT / Gemini]
**Last updated:** [date]

### The prompt
[final version]

### Example real output
[paste the best one you got]

### Notes
[gotchas, variations, things to remember]
```

Save them in one of:
- A single `prompts.md` file (simplest)
- Notion / Obsidian / Apple Notes
- A shared team doc if your team would use them

---

## ✅ Success criteria

You've completed this project when you can answer **yes** to all four:

- [ ] I have 10+ prompts saved in one place
- [ ] At least 5 are tailored to my actual work (not generic templates)
- [ ] I've used at least 3 of them on real tasks this week
- [ ] I can find any prompt in under 30 seconds

---

## 🚀 Stretch goals

- **Share with a teammate.** Have them critique your library. Adopt their improvements.
- **Tag prompts by stakes.** Mark which ones produce output you can publish as-is vs. ones that always need review.
- **Build a "starter pack" for someone else.** A colleague, partner, or friend.
- **Convert your best prompts into a Custom GPT or Claude Project.** Same library, faster access.

---

## What you'll learn from doing this

The real value isn't the prompts themselves. It's discovering:

- Which tasks AI actually helps with for *your* work (it's never quite what you'd guess)
- Which of your tasks are uniquely human and shouldn't be delegated
- How much context you have to supply to get great output
- Your personal style for working with AI

Most people skip this project and try to use AI "in general." The ones who do it report it changes everything in a week.

---

<table>
<tr>
<td align="left"><a href="../module-04-workflow/03-verification.md">← Module 4: Verification</a></td>
<td align="right"><a href="./02-document-qa.md">Next Project: Document Q&A Bot →</a></td>
</tr>
</table>
