# Lesson 2.3 — Picking Your Stack

> **Time: 15 min · Difficulty: 🟡 Beginner-friendly**
> Previous: [← The Specialists](./02-specialists.md) · Next: [Anatomy of a Prompt →](../module-03-prompting/01-anatomy.md)

---

## 🎯 What you'll learn

- How to pick the right language for *your* project
- A decision tree you can use right now
- A common-sense checklist before you start coding

---

## The decision tree

```mermaid
flowchart TD
    Start([What are you building?]) --> Q1{Is it a research<br/>prototype or<br/>production system?}

    Q1 -->|Research / prototype| Py[🐍 Python<br/>Stop here.]

    Q1 -->|Production| Q2{Where does it run?}

    Q2 -->|Web app| TS[🌐 TypeScript frontend<br/>+ Python backend]
    Q2 -->|Mobile app| Q3{iOS or Android?}
    Q2 -->|Embedded/robot/<br/>real-time system| Cpp["⚡ C++ or Rust<br/>train in Python"]
    Q2 -->|Enterprise backend| Q4{Existing stack?}

    Q3 -->|iOS| Swift[🍎 Swift<br/>+ Core ML]
    Q3 -->|Android| Kotlin[🤖 Kotlin<br/>+ TF Lite]
    Q3 -->|Both| Cross[Train in Python<br/>Deploy to both natively]

    Q4 -->|Java/Kotlin| Java[☕ Java + Deeplearning4j<br/>or Python microservice]
    Q4 -->|.NET| Net[🔷 C# + ML.NET<br/>or Python microservice]
    Q4 -->|New project| TS

    style Py fill:#2563eb,stroke:#1e3a8a,color:#fff
    style TS fill:#3178c6,stroke:#1e3a8a,color:#fff
    style Cpp fill:#f59e0b,stroke:#92400e,color:#fff
    style Swift fill:#f97316,stroke:#9a3412,color:#fff
    style Kotlin fill:#7c3aed,stroke:#4c1d95,color:#fff
    style Java fill:#dc2626,stroke:#7f1d1d,color:#fff
    style Cross fill:#10b981,stroke:#064e3b,color:#fff
    style Net fill:#6366f1,stroke:#3730a3,color:#fff
```

> **Want this as an interactive widget?** Open [`interactive/language-picker.html`](../interactive/language-picker.html) for a step-by-step picker.

---

## Three reference stacks

### Stack A — The "AI Chat App" (most common)

```mermaid
flowchart LR
    User([👤 User]) --> Web[Next.js + TypeScript]
    Web -->|HTTPS| API[Python FastAPI]
    API -->|API call| Claude[🤖 Claude/GPT API]
    API --> DB[(PostgreSQL)]

    style Web fill:#3178c6,color:#fff
    style API fill:#2563eb,color:#fff
    style Claude fill:#7c3aed,color:#fff
```

**Languages:** TypeScript (frontend) + Python (backend).
**Used by:** thousands of AI startups. The default for chatbot-style products.

### Stack B — The "Custom Model" Pipeline

```mermaid
flowchart LR
    Data[(Training Data)] --> Train[Python<br/>PyTorch training]
    Train --> Model[Trained Model]
    Model --> Convert[Convert to ONNX]
    Convert --> Deploy[Rust inference server]
    Deploy --> API[REST API]

    style Train fill:#2563eb,color:#fff
    style Deploy fill:#f59e0b,color:#fff
```

**Languages:** Python (training) + Rust or C++ (serving).
**Used by:** teams that need to run their own model at scale.

### Stack C — The "On-device AI" App

```mermaid
flowchart LR
    Cloud[Python training pipeline] --> Model[Trained Model]
    Model --> Convert[Convert to<br/>Core ML / TF Lite]
    Convert --> iOS[📱 Swift app<br/>iOS]
    Convert --> Android[📱 Kotlin app<br/>Android]

    style Cloud fill:#2563eb,color:#fff
    style iOS fill:#f97316,color:#fff
    style Android fill:#7c3aed,color:#fff
```

**Languages:** Python (training) + Swift / Kotlin (deployment).
**Used by:** privacy-focused apps, offline-capable features.

---

## Pre-flight checklist before you start coding

Before you write a single line, answer these:

- [ ] **What does "done" look like?** Specific output, specific user, specific success.
- [ ] **Will users ever see latency?** If yes, design around it from day one.
- [ ] **Do you need to train a model, or can you call an API?** API is almost always faster to ship.
- [ ] **Privacy:** can the data leave your servers? If no, you need local/open models.
- [ ] **Cost ceiling:** what's your per-user-per-month budget? API calls add up fast.
- [ ] **What's your team's existing stack?** Rewriting in a new language to "do AI properly" is usually a mistake.

---

## "Should I learn a new language, or build with what I know?"

```mermaid
flowchart TD
    Q1{Do you already<br/>know a language?} -->|No| LearnPython[🐍 Learn Python<br/>It's the default for a reason]
    Q1 -->|Yes| Q2{Can you call AI APIs<br/>from that language?}
    Q2 -->|Yes, easily| Stay[✅ Stay where you are<br/>Add AI via API calls]
    Q2 -->|It's awkward| Q3{Is your current<br/>language one of these?<br/>Cobol, Fortran, etc.}
    Q3 -->|Yes| Learn[🐍 Learn Python<br/>or 🌐 TypeScript for products]
    Q3 -->|No| Stay

    style LearnPython fill:#2563eb,color:#fff
    style Stay fill:#10b981,color:#fff
    style Learn fill:#2563eb,color:#fff
```

**The point:** for most people, the right move is *not* "stop everything and learn Python." It's "keep your current language and learn to call AI APIs well from it." You can call Claude or GPT APIs from literally any modern language — they're just HTTP requests.

---

## The skills that matter more than language choice

Languages come and go. The skills that actually compound:

1. **Reading code well** — you'll read more than you write
2. **Reading documentation** — every library has its quirks
3. **Debugging systematically** — bisecting problems, reading errors
4. **Writing clear prompts** (Module 3) — this matters more than syntax
5. **Knowing when to *not* use AI** — judgment

Whichever language you pick, these are the skills that will make you valuable five years from now.

---

## ⚡ Quick check

For each goal, pick a stack:

1. "I want to add a 'summarize this' button to my company's React app."
2. "I want to build the world's most accurate medical image classifier from scratch."
3. "I want a voice assistant that runs entirely on my iPhone with no internet."
4. "I want a chatbot for my Discord server."

<details>
<summary>👉 Click for answers</summary>

1. **TypeScript only.** Call the Claude or OpenAI API directly from your React app's backend. No Python needed.
2. **Python with PyTorch** for training. Serving probably also Python, or Rust if scale demands it.
3. **Swift + Core ML.** Either fine-tune an open model on Mac and convert, or use Apple's Foundation Models framework.
4. **Whatever language has the best Discord library you know.** Python (`discord.py`) and JavaScript (`discord.js`) both work great. Then API call to Claude/GPT.

</details>

---

## 🏋️ Try it yourself

Look at one of your current or upcoming projects. Walk it through the decision tree above. What's the right stack? If you're not sure, ask Claude or GPT:

> "I want to build [your project]. Walk me through what languages and tools I'd need, and which decisions would change the answer."

Compare its answer to your own. This is exactly the kind of question AI is great at.

---

## ✅ Module 2 complete!

You now understand:
- Why Python is the default for AI
- The other languages that matter and when to use them
- How to pick the right stack for your project

**Next up:** Module 3 — Prompting Mastery. This is the most important module in the course, whether you're a builder or just a user.

---

<table>
<tr>
<td align="left"><a href="./02-specialists.md">← Previous: The Specialists</a></td>
<td align="right"><a href="../module-03-prompting/01-anatomy.md">Next: Anatomy of a Great Prompt →</a></td>
</tr>
</table>
