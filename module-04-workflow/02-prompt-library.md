# Lesson 4.2 — Building Your Prompt Library

> **Time: 20 min · Difficulty: 🟢 Beginner**
> Previous: [← The Daily Workflow](./01-daily-workflow.md) · Next: [Verification & Safety →](./03-verification.md)

---

## 🎯 What you'll learn

- Why a personal prompt library is the single biggest productivity unlock after daily use
- How to organize one (with three working options)
- 12 starter prompts to seed yours today

---

## The compound effect

Every great prompt you write is reusable. Most people don't realize this and rewrite the same prompts from scratch every time.

```mermaid
flowchart LR
    subgraph Without["❌ Without a library"]
        W1[Need to write something] --> W2[Write prompt from scratch]
        W2 --> W3[Get OK output]
        W3 --> W4[Forget the prompt]
        W4 --> W1
    end

    subgraph With["✅ With a library"]
        L1[Need to write something] --> L2[Open library<br/>Find template]
        L2 --> L3[Adapt 10%]
        L3 --> L4[Get great output<br/>fast]
        L4 --> L5[Save any improvements<br/>back to library]
        L5 --> L1
    end

    style Without fill:#fee2e2,stroke:#991b1b
    style With fill:#dcfce7,stroke:#166534
```

A prompt library is the single highest-ROI investment you can make in your AI workflow after daily use itself. Within 2-3 months, most of your AI work starts from a template you already have.

---

## How to organize one

Three options, simplest to most powerful:

### Option A — A single text file

The minimum viable system. One file called `prompts.md`. Use headings. That's it.

```markdown
# My Prompt Library

## Writing
### Quick email draft
[paste prompt]

### Blog post outline
[paste prompt]

## Code
### Refactor helper
[paste prompt]

## Thinking
### Decision stress-test
[paste prompt]
```

Open it, search with Ctrl-F, copy what you need. Honestly fine for most people.

### Option B — A notes app

Use Notion, Obsidian, Apple Notes, or whatever you already have. One note per prompt. Tag them. Search them.

Pros: searchable, syncs to phone, easier to read.

### Option C — A dedicated prompt manager

Tools like:
- **Anthropic Projects** / **OpenAI custom GPTs** — store prompts as reusable contexts
- **PromptBase / PromptLayer** — versioning and sharing
- **Cursor / Claude Code** — for code prompts

Pros: built-in versioning, sharing with teammates.
Cons: lock-in, complexity. Don't reach for these until you've outgrown Option A.

> **Recommendation:** Start with Option A. Move to B after 30+ prompts. Move to C only if your team also uses prompts.

---

## Anatomy of a good library entry

Don't just save the prompt. Save the *context*. Each entry should have:

```markdown
## [Descriptive name]

**Use when:** [when this prompt is useful]
**Best model:** [Claude / GPT / Gemini, or any]
**Last updated:** 2026-05-10

### The prompt
[The actual prompt text]

### Example input
[A real example you used it with]

### Example output (best version)
[What it produced when it worked well]

### Notes
[Anything to remember — gotchas, variations, etc.]
```

Yes, this is more work than just saving the prompt. The notes are what makes it usable 3 months from now when you've forgotten the context.

---

## Categories to seed your library

Don't try to fill all of these on day one. But these are the categories that pay off most:

```mermaid
mindmap
  root((Prompt Library))
    Writing
      First drafts
      Tone adjustment
      Headlines
      Summaries
    Analysis
      Compare two things
      Find patterns
      Extract action items
      Synthesize sources
    Coding
      Refactor
      Debug
      Explain
      Test generation
    Thinking
      Stress-test ideas
      Decision frameworks
      Steelman opposing view
      Find blind spots
    Learning
      Explain concept
      Generate quiz
      Build study plan
      Test understanding
    Communication
      Difficult emails
      Negotiation drafts
      Feedback delivery
      Status updates
```

---

## 12 starter prompts

Copy these into your library now. They're battle-tested across thousands of users. Adapt the bracketed parts.

### Writing

#### 1. The Email Drafter
```
Draft a reply to this email:

[paste email]

Context: [my relationship to sender, what I want to accomplish]
Tone: [warm / professional / firm / friendly]
Length: under 100 words.
Lead with the answer, not preamble.
```

#### 2. The Tone Shifter
```
Rewrite this in the style of [target style].
Keep every fact, change only the voice.

Original:
[paste text]
```

#### 3. The Tightener
```
Cut this by 40% without losing any factual content.
Preserve every claim, every name, every number.
Cut adjectives, hedging, transitions.

Text:
[paste]
```

### Analysis

#### 4. The Synthesizer
```
You are a research analyst.

I'm pasting [N] sources on [topic].
For each: identify the 2-3 core claims.
Then: cluster the claims into themes.
Output: a 1-page synthesis with themes as headers.

Sources:
[paste all]
```

#### 5. The Action Item Extractor
```
From this meeting transcript, extract:
1. Decisions made
2. Action items (with owner if mentioned)
3. Open questions
4. Topics deferred to next time

Format as bulleted lists under each heading.

Transcript:
[paste]
```

#### 6. The Document Comparator
```
Compare these two documents.

For each: what does it say about [specific topic]?
Where do they agree? Where do they disagree?
Any contradictions worth flagging?

Document A:
[paste]

Document B:
[paste]
```

### Coding

#### 7. The Code Reviewer
```
Review this code as a senior engineer would.

Focus on:
- Bugs or edge cases I might have missed
- Readability issues
- Performance concerns
- Suggestions for tests

Don't restyle. Don't bikeshed. Be specific.

Code:
[paste]
```

#### 8. The Bug Hunter
```
This code is misbehaving. Symptoms: [describe what's happening].
Expected: [what should happen].

Walk through the code step by step. At each step, state what you'd
expect to be in each variable. Find where reality diverges from expectation.

Code:
[paste]
```

#### 9. The Test Generator
```
Generate unit tests for this function.

Include:
- Happy path
- Edge cases (empty input, large input, boundaries)
- Error cases
- Any tricky inputs specific to this function

Use [pytest / Jest / etc.] style.

Function:
[paste]
```

### Thinking

#### 10. The Stress-Tester
```
I'm considering [decision / plan / idea]. Here's my reasoning:

[paste your reasoning]

Now:
1. Steelman the opposite view.
2. What assumptions am I making that might be wrong?
3. What would have to be true for me to be making a mistake?
4. What questions should I be asking that I'm not?
```

#### 11. The Pre-Mortem
```
Imagine it's 6 months from now and [my plan/project] failed badly.
Write the story of how it failed.

What were the warning signs?
What did I ignore?
What should I have done differently?

Be specific and concrete, not generic.
```

### Learning

#### 12. The Tutor
```
Teach me [specific concept].

I currently know: [your starting point].

Use this structure:
1. The simplest possible explanation (5 sentences).
2. One concrete example I'd recognize from daily life.
3. The most common misconception people have about this.
4. A check question — don't tell me the answer; let me try.

Stop after the check question and wait for my answer.
```

---

## How prompts evolve

Your first version of a prompt is rarely the final one. Good library entries get updated as you learn what works.

```mermaid
flowchart LR
    V1[v1: Basic prompt] --> Use1[Use it]
    Use1 --> N1[Notice what's missing]
    N1 --> V2[v2: Add constraints]
    V2 --> Use2[Use it]
    Use2 --> N2[Output drifts on long inputs]
    N2 --> V3[v3: Add output contract]
    V3 --> Use3[Use it]
    Use3 --> Done[v3 is your keeper]

    style Done fill:#dcfce7,stroke:#166534
```

Don't try to write the perfect prompt the first time. Iterate. Save versions. Notice the patterns of what makes prompts better.

---

## Sharing & team libraries

If you work on a team, share prompts. Genuinely.

This is one of those situations where individual hoarding feels valuable but team sharing is 10x better. Every teammate who finds a better version of a prompt should improve the shared one. Over a year, you compound into something nobody could have built alone.

Practical setups:
- A shared Google Doc or Notion page
- A `prompts/` folder in your team's repo
- A pinned Slack channel
- Anthropic Projects or OpenAI custom GPTs shared with the team

---

## ⚡ Quick check

True or false?

1. A prompt library is only worth building if you have 100+ prompts.
2. You should save the prompt and the output, not just the prompt.
3. If a prompt works, you should never change it.
4. Sharing prompts with teammates dilutes their value.

<details>
<summary>👉 Click for answers</summary>

1. **False.** Even 10 saved prompts that you use weekly is enough to compound. Start small.
2. **True.** The output (and your notes about it) is what makes the entry usable months later.
3. **False.** Prompts evolve as you learn. Versioning is good.
4. **False.** Sharing makes them better — your teammates improve them too.

</details>

---

## 🏋️ Try it yourself

Right now, in the next 5 minutes:

1. Open a new file called `prompts.md` (or a new note).
2. Add 3 prompts from the starter list above that fit work you actually do.
3. Use one of them today.
4. After using it, add one line of notes about what worked.

That's your library. It just needs to exist.

---

<table>
<tr>
<td align="left"><a href="./01-daily-workflow.md">← Previous: The Daily Workflow</a></td>
<td align="right"><a href="./03-verification.md">Next: Verification & Safety →</a></td>
</tr>
</table>
