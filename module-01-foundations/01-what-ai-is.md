# Lesson 1.1 — What AI Actually Is

> **Time: 15 min · Difficulty: 🟢 Beginner**
> Previous: [← Back to README](../README.md) · Next: [How LLMs Work →](./02-how-llms-work.md)

---

## 🎯 What you'll learn

- A clear, jargon-free definition of AI
- The three "layers" of AI you'll hear about (AI / ML / Generative AI)
- Why this distinction actually matters

---

## The simplest possible definition

> **AI is software that learns patterns from data, instead of being given explicit rules.**

That's it. That's the whole core idea.

Traditional software does what a programmer wrote: "If user clicks button, show menu." AI software does something fuzzier: "I've seen 10 million examples of X. Here's what I think Y looks like."

---

## The three layers

There are three terms that get used interchangeably (and incorrectly) all the time. Here's how they actually nest:

```mermaid
flowchart TB
    AI[🌐 Artificial Intelligence<br/><i>Any system that mimics intelligent behavior</i>]
    AI --> ML[🧠 Machine Learning<br/><i>AI that learns from data</i>]
    ML --> DL[🔬 Deep Learning<br/><i>ML using neural networks</i>]
    DL --> GenAI[✨ Generative AI<br/><i>Deep learning that creates new content</i>]
    GenAI --> LLM[💬 Large Language Models<br/><i>ChatGPT, Claude, Gemini</i>]

    style AI fill:#dbeafe,stroke:#1e40af,stroke-width:2px
    style ML fill:#bfdbfe,stroke:#1e40af,stroke-width:2px
    style DL fill:#93c5fd,stroke:#1e3a8a,stroke-width:2px
    style GenAI fill:#60a5fa,stroke:#1e3a8a,stroke-width:2px,color:#fff
    style LLM fill:#2563eb,stroke:#1e3a8a,stroke-width:2px,color:#fff
```

| Term | What it means | Everyday example |
|------|---------------|------------------|
| **AI** | The broadest term — any "smart" software | A chess-playing program |
| **ML** | AI that learns from data instead of rules | Netflix recommending what to watch next |
| **Deep Learning** | ML using neural networks (many layers) | Your phone recognizing faces in photos |
| **Generative AI** | Deep learning that creates new content | Midjourney generating an image from text |
| **LLM** | Generative AI specifically for language | ChatGPT, Claude, Gemini |

When this course says "AI," we almost always mean the bottom of that pyramid — LLMs and generative AI. That's the layer that just changed everything.

---

## Why this distinction matters

If someone says "we're adding AI to our product," ask them which layer:

- **Just ML?** Probably analytics, recommendations, or fraud detection — useful but not new.
- **Generative AI?** That's the recent revolution. Text, images, code, voice.
- **LLM-powered?** They're building on top of ChatGPT/Claude/Gemini.

Knowing which layer is in play tells you what's actually possible and what's marketing fluff.

---

## A useful mental model

Think of an LLM as a **very well-read assistant with no memory and no internet access** (unless you give it those things).

It has read most of the public internet. It can write, summarize, translate, reason, and code at a remarkably high level. But:

- It doesn't *know* anything — it has *learned patterns*.
- It can be confidently wrong.
- It forgets everything between conversations (unless given tools to remember).
- It has no access to current information unless connected to the web.

```mermaid
flowchart LR
    subgraph LLM["🤖 What an LLM Has"]
        A[Massive training data<br/>up to a cutoff date]
        B[Pattern recognition<br/>across language]
        C[Ability to generate<br/>plausible text]
    end

    subgraph NotLLM["❌ What an LLM Doesn't Have"]
        D[Real-time information]
        E[Persistent memory]
        F[True understanding]
        G[Ability to verify facts]
    end

    style LLM fill:#dcfce7,stroke:#166534
    style NotLLM fill:#fee2e2,stroke:#991b1b
```

Holding both sides in your head is the most important mental shift in this whole course. We'll come back to it constantly.

---

## ⚡ Quick check

Match each example to the correct layer:

1. A spam filter that learned from a million emails what spam looks like
2. ChatGPT writing you a haiku
3. A chess engine that uses fixed rules
4. Stable Diffusion creating an image from "a cat in space"

<details>
<summary>👉 Click for answers</summary>

1. **Machine Learning** — learned patterns from labeled data
2. **LLM / Generative AI** — creating new text
3. **AI (rule-based, "good old-fashioned AI")** — not ML at all
4. **Generative AI** — creating new images, not text

</details>

---

## 🏋️ Try it yourself

Open ChatGPT, Claude, or Gemini. Ask it:

> "In one paragraph, what's the difference between AI, ML, and generative AI?"

Compare its answer to what you just read. Did it match? Did it add useful nuance? Did it get anything wrong? This habit — checking AI against what you actually understand — is the foundation of working with AI well.

---

## 📚 Going Deeper

- **Book:** *Artificial Intelligence: A Modern Approach* (Russell & Norvig) — the classic textbook
- **Free course:** [Elements of AI](https://www.elementsofai.com/) — University of Helsinki, no-code intro
- **Video:** *3Blue1Brown's "Neural Networks"* series — beautiful visual explanations

---

<table>
<tr>
<td align="left"><a href="../README.md">← Back to README</a></td>
<td align="right"><a href="./02-how-llms-work.md">Next: How LLMs Work →</a></td>
</tr>
</table>
