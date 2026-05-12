# Lesson 3.3 — Model-Specific Tactics

> **Time: 20 min · Difficulty: 🟡 Intermediate**
> Previous: [← Seven Techniques](./02-techniques.md) · Next: [Common Mistakes →](./04-mistakes.md)

---

## 🎯 What you'll learn

- How Claude, GPT, and Gemini differ in what they respond best to
- Small tweaks that meaningfully improve results on each
- Why "the best model" depends on the task

---

## The honest summary

The three frontier model families — Claude, GPT, Gemini — are all excellent. For 90% of everyday tasks, any of them does the job well. The differences below are at the margins, but they're real.

```mermaid
flowchart TB
    subgraph Claude["🟣 Claude (Anthropic)"]
        C1[Loves XML tags]
        C2[Long context window]
        C3[Great at structured analysis]
        C4[Strong at writing]
    end

    subgraph GPT["🟢 GPT (OpenAI)"]
        G1[Tolerant of any format]
        G2[Strong tool use]
        G3[Concise prompts work well]
        G4[Massive ecosystem]
    end

    subgraph Gemini["🔵 Gemini (Google)"]
        Ge1[Wants few-shot examples]
        Ge2[Question at end, after context]
        Ge3[Shorter, more direct prompts]
        Ge4["Huge context window (2M)"]
    end

    style Claude fill:#ede9fe,stroke:#5b21b6
    style GPT fill:#dcfce7,stroke:#166534
    style Gemini fill:#dbeafe,stroke:#1e40af
```

---

## 🟣 Prompting Claude

### What Claude likes

**1. XML tags for structure.** Claude was specifically trained to recognize XML-like tags as semantic boundaries.

```xml
<context>
The user is a graduate student writing a literature review.
They have read 40 papers and need to synthesize them.
</context>

<task>
Group the following 40 paper titles into 4-6 thematic clusters.
</task>

<papers>
[paste paper titles]
</papers>

<output_format>
For each cluster: a name, a 2-sentence description, and the list of papers.
</output_format>
```

This is more reliable than just using headings.

**2. Contract-style instructions.** Claude responds well to "you must do X, and verify you did X before answering."

**3. Self-critique steps.** "After producing the draft, score it 0-5 on accuracy. If below 4, revise."

**4. Long inputs.** Claude's 200k context window means you can paste in books, full codebases, or many documents at once.

### Claude-specific template

```xml
<role>
You are a [specific role].
</role>

<context>
[Everything Claude needs to know about the situation]
</context>

<task>
[The specific job]
</task>

<constraints>
- [Constraint 1]
- [Constraint 2]
</constraints>

<output_format>
[Exact structure]
</output_format>

<self_check>
Before responding, verify:
- [Check 1]
- [Check 2]
</self_check>
```

---

## 🟢 Prompting GPT (ChatGPT / GPT-5 family)

### What GPT likes

**1. Direct, concise prompts.** GPT models tend to perform best with shorter, focused prompts than what works for Claude.

**2. Explicit role assignment.** "Act as a [role]" is the canonical opening.

**3. Step-by-step instructions in numbered lists.** GPT follows numbered procedural steps very reliably.

**4. Tool use.** GPT-5 family models are particularly strong at calling functions and tools.

### GPT-specific template

```
Act as a [specific role].

Task: [one-sentence task]

Steps:
1. [Step one]
2. [Step two]
3. [Step three]

Constraints:
- [Constraint]
- [Constraint]

Respond in [format].
```

### A trick that helps with GPT

If you're not getting what you want, end the prompt with:

> "Before you respond, identify what you might be missing. If you have any questions or need clarification, ask them now."

GPT will often catch ambiguities it would otherwise have plowed past.

---

## 🔵 Prompting Gemini

### What Gemini likes

Google's own prompt engineering guidance recommends some specific patterns:

**1. Always include few-shot examples.** Google explicitly notes that zero-shot is *not preferred* for Gemini. Always give at least 1-2 examples.

**2. Put your question at the END, after all the context.**

```
[Lots of background context here]
[Source material]
[Examples]
[Constraints]

Question: [Your actual question, last]
```

This is the opposite of Claude's preference for the task near the start.

**3. Shorter, more direct prompts.** Gemini doesn't reward elaborate setups as much as the other two.

**4. Multimodal strength.** Gemini handles images, video, and audio inputs unusually well — lean into this when relevant.

### Gemini-specific template

```
Background:
[Concise context]

Examples:
[1-2 examples of input/output]

Constraints:
[List]

[Source material if any]

Question: [Specific question, last]
```

---

## Side-by-side: same task, three prompts

Let's say you want a summary of a long article. Here's how you'd phrase it for each:

### For Claude

```xml
<role>Senior editor at a business publication.</role>

<article>
[paste full article]
</article>

<task>
Write a 100-word summary for a busy executive audience.
Lead with the implication, not the topic.
</task>

<self_check>
Before responding, verify the summary is under 100 words and leads with implication.
</self_check>
```

### For GPT

```
Act as a senior editor at a business publication.

Article:
[paste article]

Task: Write a 100-word summary for a busy executive audience. Lead with the
implication, not the topic.

Steps:
1. Identify the single most important implication.
2. Open with it.
3. Add 2-3 supporting points.
4. Keep total under 100 words.
```

### For Gemini

```
Examples of executive summary style:
Example 1: "Inflation will likely peak in Q3..."
Example 2: "Apple's services revenue now exceeds..."

[paste article]

Task: Write a 100-word summary in the same style as the examples.
Lead with the implication, not the topic.
```

All three will produce excellent summaries. The differences are small but consistent.

---

## When to use which model

| Task | Best fit | Why |
|------|----------|-----|
| Long-document analysis | **Claude** | Large context + structured analysis strength |
| Coding (in chat) | **Claude / GPT** (tie) | Both excellent |
| Coding (in IDE) | **Claude Code / GitHub Copilot** | Tight integration |
| Multimodal (image + text) | **GPT / Gemini** | Strong vision |
| Multimodal (video) | **Gemini** | Native video support |
| Creative writing | **Claude** | Best at voice and nuance |
| Research with citations | **Perplexity / Claude with search** | Search + synthesis |
| Quick factual Q&A | **GPT** | Fast, broad |
| Tool use / function calling | **GPT** | Most mature ecosystem |
| Local/private use | **Open models** (Llama, Mistral, Qwen) | No data leaves |

> **Don't overthink this.** Pick one. Get good at it. The skill of clear thinking transfers between models — the small tactical differences don't.

---

## ⚡ Quick check

For each scenario, which model is the best fit?

1. You want to analyze a 500-page contract and pull out every clause that mentions liability.
2. You want a quick chatbot for your website that answers FAQ questions.
3. You need to caption 1000 product images.
4. You're a doctor reviewing patient records and can't send them to the cloud.

<details>
<summary>👉 Click for answers</summary>

1. **Claude** — long context (200k tokens) handles a long contract in one pass.
2. **GPT** — fast, mature tool-use ecosystem, easy to deploy.
3. **GPT or Gemini** — both have strong vision. Gemini is often cheaper for bulk.
4. **A local open model (Llama / Mistral / Qwen)** — privacy first; data stays on your machine.

</details>

---

## 🏋️ Try it yourself

Pick one task you do regularly with AI. Try it on two different models with the *same* prompt. Then try it on each model with that model's preferred prompt style. Note which version you actually prefer.

This is how you build genuine intuition rather than relying on benchmarks.

---

## 📚 Going Deeper

- **Anthropic's Claude documentation:** [docs.anthropic.com](https://docs.anthropic.com)
- **OpenAI's prompting guide:** [platform.openai.com/docs/guides/prompt-engineering](https://platform.openai.com/docs/guides/prompt-engineering)
- **Google's Gemini prompt guide:** [ai.google.dev/gemini-api/docs/prompting-strategies](https://ai.google.dev/gemini-api/docs/prompting-strategies)

---

<table>
<tr>
<td align="left"><a href="./02-techniques.md">← Previous: Seven Techniques</a></td>
<td align="right"><a href="./04-mistakes.md">Next: Common Mistakes →</a></td>
</tr>
</table>
