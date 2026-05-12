# Lesson 1.3 — The AI Tool Landscape

> **Time: 15 min · Difficulty: 🟢 Beginner**
> Previous: [← How LLMs Work](./02-how-llms-work.md) · Next: [Why Python Won →](../module-02-languages/01-python.md)

---

## 🎯 What you'll learn

- Who makes the AI tools you'll hear about
- Which tool to pick for which job
- The "build vs. use" decision

---

## The major players (2026)

```mermaid
flowchart TB
    subgraph Frontier["🚀 Frontier Labs"]
        Anth[Anthropic<br/><b>Claude</b>]
        OAI[OpenAI<br/><b>ChatGPT / GPT</b>]
        Goog[Google<br/><b>Gemini</b>]
    end

    subgraph Open["🔓 Open-Weight Models"]
        Meta[Meta<br/><b>Llama</b>]
        Mist[Mistral<br/><b>Mistral / Mixtral</b>]
        DS[DeepSeek<br/><b>DeepSeek</b>]
        Qwen[Alibaba<br/><b>Qwen</b>]
    end

    subgraph Specialized["🎯 Specialized"]
        Perp[Perplexity<br/>Search-focused]
        MJ[Midjourney<br/>Image generation]
        Eleven[ElevenLabs<br/>Voice]
        GH[GitHub Copilot<br/>Code in IDE]
    end

    style Frontier fill:#dbeafe,stroke:#1e40af,stroke-width:2px
    style Open fill:#dcfce7,stroke:#166534,stroke-width:2px
    style Specialized fill:#fef3c7,stroke:#92400e,stroke-width:2px
```

### Frontier labs
These three build the most capable models. Their products compete head-to-head on quality. Different strengths, all excellent.

### Open-weight models
Free to download, run locally, and modify. Lower-quality than frontier models on average, but no API costs, full privacy, and you can fine-tune them.

### Specialized tools
Built for specific tasks. Often better at their one job than a general model would be.

---

## Which tool for which job?

This is opinionated based on 2026 strengths. All three frontier models are excellent at most things — the differences below are at the margins.

| Task | Best pick | Why |
|------|-----------|-----|
| Long document analysis | **Claude** | Best at following long, complex instructions and producing structured analysis |
| Coding (in chat) | **Claude / GPT** | Both excellent. Claude often produces cleaner refactors. |
| Coding (in IDE) | **GitHub Copilot / Claude Code / Cursor** | Tight integration with your editor |
| Quick research with citations | **Perplexity** | Designed around web search + sources |
| Creative writing | **Claude** | Generally strongest at maintaining voice and nuance |
| Image generation | **Midjourney / DALL·E / Stable Diffusion** | Specialized tools beat general chatbots here |
| Local/private use | **Llama / Mistral / Qwen** | Run on your own machine, no data leaves |
| Multimodal (images + text) | **GPT / Gemini** | Strong vision integration |
| Voice conversations | **ChatGPT Advanced Voice / ElevenLabs** | Real-time, natural-sounding |
| Anything in the Google ecosystem | **Gemini** | Direct integration with Docs, Gmail, etc. |

> **The honest truth:** for 90% of everyday tasks, any of the top frontier models will do beautifully. Pick one, learn it well, and you'll get more value than switching constantly.

---

## Free vs. paid: what you actually get

```mermaid
flowchart LR
    subgraph Free["🆓 Free Tiers"]
        F1[Limited messages/day]
        F2[Smaller/older models]
        F3[No persistent features]
    end

    subgraph Paid["💳 ~$20/month"]
        P1[Latest top-tier model]
        P2[Higher usage limits]
        P3[Tools: web, files, image gen]
        P4[Memory & projects]
    end

    subgraph API["🔌 API (Pay-per-use)"]
        A1[For developers building apps]
        A2[Pennies per request]
        A3[No UI — code only]
    end

    Free --> Paid
    Paid --> API

    style Free fill:#fef3c7,stroke:#92400e
    style Paid fill:#dcfce7,stroke:#166534
    style API fill:#dbeafe,stroke:#1e40af
```

**Recommendation for most people:** Start free on one tool. If you find yourself using it daily and hitting limits, upgrade. The $20/month for a top-tier model pays for itself in the first week if you use it as a real work tool.

---

## Use vs. build — which path is for you?

```mermaid
flowchart TD
    Start([What's your goal?]) --> Q1{Do you want to write code?}
    Q1 -->|No| Use[🟢 USE existing tools<br/>Focus on Module 3<br/>Skip Module 2]
    Q1 -->|Yes| Q2{Build products,<br/>or use AI to code faster?}
    Q2 -->|Use AI to code faster| UseDev[🟢 USE + GitHub Copilot/Claude Code<br/>Focus on Modules 3 & 4]
    Q2 -->|Build AI-powered products| Build[🟦 BUILD with APIs<br/>Do everything: 1 → 2 → 3 → 4]

    style Use fill:#dcfce7,stroke:#166534
    style UseDev fill:#dbeafe,stroke:#1e40af
    style Build fill:#fef3c7,stroke:#92400e
```

**Most people are users, not builders — and that's fine.** Mastering Module 3 (prompting) + Module 4 (workflow) without ever touching code will put you ahead of 90% of professionals.

If you want to build, you'll add Module 2 and the projects on top.

---

## What about "AI agents"?

You'll hear "agent" everywhere. The simple definition:

> **An AI agent is an LLM that can take actions** — not just generate text, but actually do things: search the web, run code, send emails, control a browser, call other tools.

```mermaid
flowchart LR
    User([User]) --> Agent[🤖 Agent]
    Agent -.thinks.-> Plan[Plans steps]
    Agent --> Tool1[🔍 Web search]
    Agent --> Tool2[💻 Code execution]
    Agent --> Tool3[📧 Send email]
    Agent --> Tool4[📂 Read files]
    Tool1 --> Agent
    Tool2 --> Agent
    Tool3 --> Agent
    Tool4 --> Agent
    Agent --> Result([Final result])

    style Agent fill:#2563eb,stroke:#1e3a8a,color:#fff
    style Result fill:#2ea043,stroke:#166534,color:#fff
```

Examples you can use today:
- **Claude with tools** — web search, code execution, file creation
- **ChatGPT with tools** — same idea
- **Claude Code / Cursor / Codex** — agents that work in your codebase
- **AutoGPT / CrewAI** — frameworks for building your own

For now, just know agents exist. We'll touch them again in Module 4.

---

## ⚡ Quick check

For each scenario, what would you pick?

1. You need to summarize a 100-page legal document.
2. You're a Python developer and want autocompletion in your editor.
3. You want to ask "what's happening in the news right now?"
4. You need to generate a logo concept for your side project.
5. You're a doctor and need to analyze patient records without sending them to a cloud.

<details>
<summary>👉 Click for answers</summary>

1. **Claude** — long context window, excellent at structured analysis of long documents
2. **GitHub Copilot or Claude Code** — IDE-integrated agents
3. **Perplexity** (or any frontier model with web search enabled)
4. **Midjourney or DALL·E** — specialized image models beat general chatbots
5. **A local Llama or Mistral model** — no data leaves your machine. Privacy first.

</details>

---

## 🏋️ Try it yourself

Pick **one** tool to be your "main" tool for the rest of this course. Don't keep switching. The fastest way to get good at AI is to deeply learn one tool's quirks rather than skimming three.

A good default: **Claude** (claude.ai) or **ChatGPT** (chat.openai.com). Both have free tiers.

---

## ✅ Module 1 complete!

You now understand:
- What AI actually is and how it nests inside ML and generative AI
- How LLMs work — training, tokens, context windows
- The tool landscape and how to pick the right one

**Where to next?**

- 🟨 **Want to build AI products?** Go to [Module 2 — Programming Languages](../module-02-languages/01-python.md)
- 🟩 **Want to use AI better?** Jump to [Module 3 — Prompting Mastery](../module-03-prompting/01-anatomy.md) *(recommended for most people)*

---

<table>
<tr>
<td align="left"><a href="./02-how-llms-work.md">← Previous: How LLMs Work</a></td>
<td align="right"><a href="../module-02-languages/01-python.md">Next: Why Python Won →</a></td>
</tr>
</table>
