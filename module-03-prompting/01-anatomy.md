# Lesson 3.1 — Anatomy of a Great Prompt

> **Time: 30 min · Difficulty: 🟢 Beginner**
> Previous: [← Module 2 Done](../module-02-languages/03-picking-stack.md) · Next: [Seven Techniques →](./02-techniques.md)

---

## 🎯 What you'll learn

- The 6 elements every great prompt contains
- A reusable template you can copy-paste forever
- Why structure beats length

---

## The single most important idea

> **Most "bad AI output" is actually bad input.** You weren't specific enough about what you wanted, and the model guessed wrong.

Once you internalize this, your AI use will improve overnight. The model is not the problem. The ambiguity is.

---

## The 6 elements of a great prompt

```mermaid
flowchart TB
    subgraph Prompt["🎯 A Great Prompt"]
        R[1. ROLE<br/>Who should the AI act as?]
        T[2. TASK<br/>What exactly do you want done?]
        C[3. CONTEXT<br/>Background, data, source material]
        Co[4. CONSTRAINTS<br/>Tone, length, what to avoid]
        F[5. FORMAT<br/>Exact shape of the response]
        E[6. EXAMPLES<br/>What does 'good' look like?]
    end

    R --> T --> C --> Co --> F --> E

    style R fill:#dbeafe,stroke:#1e40af
    style T fill:#dcfce7,stroke:#166534
    style C fill:#fef3c7,stroke:#92400e
    style Co fill:#fce7f3,stroke:#9d174d
    style F fill:#ede9fe,stroke:#5b21b6
    style E fill:#fed7aa,stroke:#9a3412
```

Not every prompt needs all six. But every great prompt has most of them. Let's walk through each.

---

## 1. Role — Who should the AI act as?

A role primes the model's vocabulary, tone, and depth.

❌ **Bad:** "Help me with my essay."

✅ **Good:** "You are a writing coach who specializes in college admissions essays. You're known for blunt, kind feedback."

**Rule of thumb:** keep the role specific and realistic. Avoid "you are a genius" or "you are the best in the world." That's noise.

---

## 2. Task — What exactly do you want done?

The actual job, in one or two sentences.

❌ **Bad:** "Make this better."

✅ **Good:** "Rewrite the second paragraph so it's 40% shorter while keeping every factual claim."

**Test:** can the AI know when it's *done*? If not, your task isn't specific enough.

---

## 3. Context — What does the AI need to know?

The model knows nothing about your project, your audience, your team, or your prior decisions. You have to tell it.

❌ **Bad:** "Write a blog post about our launch."

✅ **Good:**
> "Write a blog post about our launch. Context: we're a 4-person startup launching an AI tool for accountants. Our audience is solo accountants and small firms (1–10 people). They're skeptical of AI but feeling pressure to adopt it. Our tone: warm, plain-English, no hype. Past blog posts: [URLs]."

**The single most common prompting mistake** is starving the model of context. The model can't read your mind.

---

## 4. Constraints — The guardrails

What to do, what not to do, what to do when uncertain.

Examples:
- "Keep response under 200 words."
- "Don't use the word 'leverage' or 'synergy'."
- "If you don't know something, say so — don't guess."
- "Cite at least one source for every claim."
- "Use only information I gave you. Don't add outside facts."

The last two are especially important. Without them, the model will helpfully invent things.

---

## 5. Format — The shape of the response

Specify the exact output structure.

❌ **Bad:** "Make it nice and organized."

✅ **Good:**
> "Response format:
> - **TL;DR** (one sentence)
> - **Key points** (3-5 bullets, each under 15 words)
> - **Recommendation** (one paragraph)
> - **Open questions** (bulleted)"

You can specify Markdown, JSON, a table, headings — whatever fits the use case. The clearer the spec, the more reliable the output.

---

## 6. Examples — Show, don't just tell

If you can give the model 1-3 examples of what good output looks like, do it. This is called **few-shot prompting** and it's one of the most powerful techniques.

**Example:**

> "Here are three examples of the tone I want, from past posts:
>
> Example 1: '[paste a paragraph]'
> Example 2: '[paste a paragraph]'
> Example 3: '[paste a paragraph]'
>
> Write a new paragraph about [topic] in the same voice."

The model will match what it sees in examples more reliably than what it sees in instructions.

---

## Putting it all together — the template

Here's a copy-pasteable template. Adapt the sections to your task:

```
ROLE:
You are a [specific role], known for [specific quality].

TASK:
[One sentence: what exactly you want done.]

CONTEXT:
- [Background fact 1]
- [Background fact 2]
- [Audience / situation]
- [Anything else the AI couldn't know]

CONSTRAINTS:
- [Length / tone / what to avoid]
- If uncertain, say so — don't guess.
- Use only the information I've provided.

OUTPUT FORMAT:
[Exact structure of the response]

EXAMPLES OF GOOD OUTPUT:
[1-3 examples, if you have them]
```

> **Want this as an interactive widget?** Open [`interactive/prompt-builder.html`](../interactive/prompt-builder.html) and fill in each section step-by-step.

---

## Before-and-after — see the difference

### ❌ The "lazy" prompt

> "Write me an email to a client about a delayed project."

What you'll get: a generic, formal, vaguely apologetic email that probably doesn't fit your situation.

### ✅ The "structured" prompt

> **ROLE:** You are an experienced project manager known for honest, low-drama client communication.
>
> **TASK:** Write a short email to a client letting them know our project will be 2 weeks late.
>
> **CONTEXT:**
> - Client: a mid-sized retail business; we're building their internal inventory tool.
> - Cause: a third-party API we depend on changed its auth model with no notice.
> - We're not asking for money or scope changes — just informing.
> - Relationship is strong; we've delivered well before.
>
> **CONSTRAINTS:**
> - Under 150 words.
> - No corporate jargon, no excessive apologies.
> - Lead with the news, not with apologies.
> - Be specific about the new date and what changed.
>
> **OUTPUT FORMAT:**
> - Subject line
> - Email body
> - One-sentence rationale at the end explaining your choice of tone

What you'll get: an email you can almost send as-is.

The first prompt took 10 seconds. The second took 90 seconds. The second is also probably 10x as useful.

---

## ⚡ Quick check

Rank these prompts from worst to best:

A. "Summarize the article."

B. "Summarize this article for a Twitter post. 280 character max. Punchy. Lead with the most surprising fact. Keep your opinion out of it."

C. "Make a good summary."

D. "Summarize the following article in 3 bullets for a busy executive. Each bullet: max 15 words. Lead with the implication, not the fact. If anything is uncertain, mark it [TBD]."

<details>
<summary>👉 Click for answers</summary>

**Worst to best:** C → A → B → D

- **C** is the worst: no specifics at all.
- **A** is slightly better: at least specifies the task.
- **B** is good: clear role, format, constraints.
- **D** is best: clear task, audience, format, structural guidance, and an uncertainty rule.

</details>

---

## 🏋️ Try it yourself

Take any prompt you'd normally type as a one-liner. Rewrite it using the 6-element template. Run both versions. Compare.

If the structured one isn't dramatically better, you probably need to add more specifics. The model rewards precision.

---

## 📚 Going Deeper

- **Anthropic's free prompt engineering tutorial:** [docs.anthropic.com](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)
- **OpenAI's prompting guide:** the official cookbook
- **Lakera's prompt engineering guide:** more advanced techniques

---

<table>
<tr>
<td align="left"><a href="../module-02-languages/03-picking-stack.md">← Module 2: Picking Your Stack</a></td>
<td align="right"><a href="./02-techniques.md">Next: Seven Techniques →</a></td>
</tr>
</table>
