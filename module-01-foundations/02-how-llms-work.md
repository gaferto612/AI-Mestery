# Lesson 1.2 — How LLMs Work

> **Time: 20 min · Difficulty: 🟢 Beginner**
> Previous: [← What AI Is](./01-what-ai-is.md) · Next: [Tool Landscape →](./03-tool-landscape.md)

---

## 🎯 What you'll learn

- What "tokens" are and why they matter for cost and quality
- How an LLM is trained (the simple version)
- Why LLMs are "next-word predictors" — and why that's more powerful than it sounds
- The concept of a **context window** and why it's the single biggest constraint

---

## The whole thing in one sentence

> **An LLM is a giant pattern-matcher that, given a chunk of text, predicts what comes next — one piece at a time.**

That's literally it. Everything else — the chatting, the reasoning, the coding help — emerges from that one capability scaled up enormously.

---

## The lifecycle of an LLM

```mermaid
flowchart LR
    subgraph Train["🎓 Training (months, $millions)"]
        Data[📚 Trillions of words<br/>from books, web, code]
        Model[🧠 Neural network<br/>billions of parameters]
        Data --> Model
    end

    subgraph Tune["🎯 Fine-tuning"]
        RLHF[Human feedback<br/>teaches it to be helpful]
        Model --> RLHF
    end

    subgraph Use["💬 Using It"]
        Prompt[📝 Your prompt]
        Predict[Predicts next token...<br/>...over and over]
        Output[📜 Final response]
        Prompt --> Predict --> Output
        RLHF -.serves.-> Predict
    end

    style Train fill:#fef3c7,stroke:#92400e
    style Tune fill:#dcfce7,stroke:#166534
    style Use fill:#dbeafe,stroke:#1e40af
```

### 1. Training (the expensive part)
The model is shown trillions of words and learns to predict the next word. After enough data, it has internalized grammar, facts, reasoning patterns, code syntax, jokes — basically anything humans wrote down.

### 2. Fine-tuning (the helpful part)
Humans rate the model's answers. The model learns to prefer responses humans like. This is what turns a raw "next-word predictor" into something that actually answers your questions.

### 3. Inference (when you use it)
You type a prompt. The model predicts the most likely next token, then the next, then the next — until it's done. Every response is generated one token at a time.

---

## What's a token?

A **token** is the unit of text an LLM works with. Roughly:

- 1 token ≈ ¾ of a word in English
- "Hello, world!" ≈ 4 tokens
- This sentence (~50 words) ≈ 65 tokens
- A 300-page novel ≈ 100,000 tokens

```mermaid
flowchart LR
    Text["The cat sat on the mat."] --> T1[The]
    Text --> T2[ cat]
    Text --> T3[ sat]
    Text --> T4[ on]
    Text --> T5[ the]
    Text --> T6[ mat]
    Text --> T7[.]

    style Text fill:#dbeafe,stroke:#1e40af
    style T1 fill:#fef3c7
    style T2 fill:#fef3c7
    style T3 fill:#fef3c7
    style T4 fill:#fef3c7
    style T5 fill:#fef3c7
    style T6 fill:#fef3c7
    style T7 fill:#fef3c7
```

**Why you should care:**
- API pricing is per token. Long prompts = more money.
- Models have **token limits** (the context window) — you can't paste in infinite text.
- Asking for "a 500-word response" works better than "a long response" because the model thinks in tokens.

---

## The context window — the biggest constraint

The **context window** is the total amount of text (in tokens) the model can "see" at once. It includes:

- Your current prompt
- All previous turns in the conversation
- Any system instructions
- The response being generated

```mermaid
flowchart TB
    subgraph Window["🪟 Context Window (e.g., 200,000 tokens)"]
        Sys["📋 System Instructions<br/>(2k tokens)"]
        Hist["💬 Conversation History<br/>(growing)"]
        Curr["✍️ Current Prompt<br/>(your latest message)"]
        Resp["🤖 Response Being Generated<br/>(streaming out)"]
    end

    style Window fill:#f3f4f6,stroke:#374151,stroke-width:2px
    style Sys fill:#dbeafe
    style Hist fill:#fef3c7
    style Curr fill:#dcfce7
    style Resp fill:#fce7f3
```

Current rough sizes (mid-2026):
- OpenAI GPT-5.5: ~1M tokens via API (400K in Codex)
- OpenAI GPT-5.2: ~400K tokens
- Claude Opus 4.7: 200K tokens
- Google Gemini 2.5 Pro: up to ~2M tokens

These numbers move every few months — search for current values if precision matters.

**Once you fill the window, the model starts forgetting earlier parts of the conversation.** This is why long chats get worse over time — and why starting fresh with a clear prompt often beats trying to fix a derailed conversation.

---

## Why "next-word prediction" is more powerful than it sounds

You might think: "If it just predicts the next word, how can it do math or write code?"

Because to *accurately* predict the next word in a huge variety of contexts, the model had to learn:

- Grammar and syntax (to predict the next word in a sentence)
- Facts (to complete "The capital of France is ___")
- Reasoning patterns (to complete "If A > B and B > C, then ___")
- Code structure (to complete `def factorial(n):` correctly)
- Conversational norms (to follow up appropriately)

Prediction at this scale produces something that *looks like* understanding. Whether it *is* understanding is a real philosophical debate — but for practical purposes, you can treat it like a very capable assistant, as long as you remember what it can't do.

---

## What this means for you, practically

Three takeaways that will guide everything in the rest of the course:

1. **The model has no memory between conversations.** Anything you want it to know, you have to put in the prompt.
2. **Quality drops as the context window fills.** Shorter, focused conversations beat sprawling ones.
3. **The model generates token-by-token without "thinking ahead."** This is why asking it to "think step by step" actually improves answers — it's literally giving it more tokens to work with before committing to a conclusion.

---

## ⚡ Quick check

True or false?

1. An LLM remembers things you told it last week.
2. The longer your conversation goes on, the more likely the model is to lose track.
3. You can paste an entire 1000-page book into a single prompt.
4. The same prompt always produces the same output.

<details>
<summary>👉 Click for answers</summary>

1. **False.** Unless connected to a memory tool, every conversation starts fresh.
2. **True.** The context window fills up. Start new conversations for new topics.
3. **Probably false** for most models — 1000 pages ≈ 300k+ tokens, which exceeds most limits. Gemini 2.5 Pro could handle it though.
4. **False.** Most LLMs have a randomness setting (temperature). Same prompt → similar but not identical outputs.

</details>

---

## 🏋️ Try it yourself

Go to your favorite AI tool and run this experiment:

1. Ask it: *"What is 47 × 89?"*
2. Then ask it: *"What is 47 × 89? Think through it step by step before giving the answer."*

Compare the answers. The second version is almost always more accurate. **You just used your first prompting technique** (chain-of-thought) — by giving the model more tokens to "think" with before committing to an answer.

---

## 📚 Going Deeper

- **Visual:** [The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/) — beautiful explanation of the architecture
- **Video:** Andrej Karpathy's *"Intro to Large Language Models"* (1 hour, free on YouTube)
- **Hands-on:** [Tokenizer playground](https://platform.openai.com/tokenizer) — see how text becomes tokens

---

<table>
<tr>
<td align="left"><a href="./01-what-ai-is.md">← Previous: What AI Is</a></td>
<td align="right"><a href="./03-tool-landscape.md">Next: The Tool Landscape →</a></td>
</tr>
</table>
