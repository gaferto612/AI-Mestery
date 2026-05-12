# 🧠 AI Mastery — An Interactive Course

> **A complete, free, hands-on course for learning how to work with AI effectively.**
> No prior experience required. Self-paced. Built around diagrams, interactive widgets, and real exercises.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Lessons](https://img.shields.io/badge/Lessons-12-blue.svg)](#-the-curriculum)
[![Made with Markdown](https://img.shields.io/badge/Made%20with-Markdown-1f425f.svg)](https://www.markdownguide.org/)
[![Mermaid Diagrams](https://img.shields.io/badge/Diagrams-Mermaid-ff3670.svg)](https://mermaid.js.org/)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](./CONTRIBUTING.md)

---

## 🎯 What You'll Learn

By the end of this course you will be able to:

- ✅ Explain how modern AI works without the jargon
- ✅ Pick the right programming language for any AI project
- ✅ Write prompts that consistently produce useful output
- ✅ Build a daily workflow that makes AI a genuine multiplier
- ✅ Know what AI is *bad* at and when **not** to use it
- ✅ Build your own AI-powered projects

---

## 🗺️ The Learning Path

```mermaid
flowchart LR
    Start([🚀 Start Here]) --> M1[📚 Module 1<br/>Foundations]
    M1 --> M2[💻 Module 2<br/>Languages]
    M1 --> M3[✍️ Module 3<br/>Prompting]
    M2 --> M4[⚙️ Module 4<br/>Workflow]
    M3 --> M4
    M4 --> Projects[🛠️ Projects]
    Projects --> Done([🏆 Mastery])

    style Start fill:#1f3a5f,stroke:#1f3a5f,color:#fff
    style Done fill:#2ea043,stroke:#2ea043,color:#fff
    style M1 fill:#dbeafe,stroke:#1f3a5f
    style M2 fill:#fef3c7,stroke:#92400e
    style M3 fill:#dcfce7,stroke:#166534
    style M4 fill:#fce7f3,stroke:#9d174d
    style Projects fill:#ede9fe,stroke:#5b21b6
```

You don't have to go in order. **Module 1 is required.** After that, pick your path:
- **I want to build AI products** → Module 2 → Module 4
- **I want to use AI better at work or school** → Module 3 → Module 4
- **I want everything** → 1 → 2 → 3 → 4 → Projects

---

## 📚 The Curriculum

### 🟦 Module 1 — Foundations
*Time: ~1 hour. Required for everyone.*

| # | Lesson | What You'll Learn |
|---|--------|-------------------|
| 1.1 | [What AI Actually Is](./module-01-foundations/01-what-ai-is.md) | The clear, no-hype mental model |
| 1.2 | [How LLMs Work](./module-01-foundations/02-how-llms-work.md) | Tokens, training, and the autocomplete idea |
| 1.3 | [The AI Tool Landscape](./module-01-foundations/03-tool-landscape.md) | Claude, GPT, Gemini, and friends |

### 🟨 Module 2 — Programming Languages for AI
*Time: ~1.5 hours. For builders and developers.*

| # | Lesson | What You'll Learn |
|---|--------|-------------------|
| 2.1 | [Why Python Won](./module-02-languages/01-python.md) | The dominant language, with examples |
| 2.2 | [The Specialists](./module-02-languages/02-specialists.md) | C++, Rust, Julia, R, Java, JS, Swift |
| 2.3 | [Picking Your Stack](./module-02-languages/03-picking-stack.md) | Decision framework + flowchart |

### 🟩 Module 3 — Prompting Mastery
*Time: ~2 hours. For everyone. The single most valuable module.*

| # | Lesson | What You'll Learn |
|---|--------|-------------------|
| 3.1 | [Anatomy of a Great Prompt](./module-03-prompting/01-anatomy.md) | The 6-part structure that always works |
| 3.2 | [Seven Techniques That Work](./module-03-prompting/02-techniques.md) | Few-shot, CoT, role, self-critique, more |
| 3.3 | [Model-Specific Tactics](./module-03-prompting/03-model-specific.md) | Claude vs. GPT vs. Gemini |
| 3.4 | [Common Mistakes & Anti-Patterns](./module-03-prompting/04-mistakes.md) | What to stop doing immediately |

### 🟪 Module 4 — Daily Workflow & Mindset
*Time: ~1 hour. Where the real productivity gains live.*

| # | Lesson | What You'll Learn |
|---|--------|-------------------|
| 4.1 | [The Daily Workflow](./module-04-workflow/01-daily-workflow.md) | Habits of people who get 10x value |
| 4.2 | [Building Your Prompt Library](./module-04-workflow/02-prompt-library.md) | Your personal compounding asset |
| 4.3 | [Verification & Safety](./module-04-workflow/03-verification.md) | What to never trust AI for |

---

## 🎮 Interactive Tools

Open these in your browser — they don't need installation.

| Tool | What It Does |
|------|--------------|
| 🧱 [**Prompt Builder**](./interactive/prompt-builder.html) | Build a perfect prompt step-by-step with a guided form |
| 🎯 [**Technique Picker**](./interactive/technique-picker.html) | Answer 3 questions, get the right prompting technique |
| ❓ [**Knowledge Quiz**](./interactive/quiz.html) | Test what you've learned with 20 scored questions |
| 🌳 [**Language Decision Tree**](./interactive/language-picker.html) | Pick the right language for your AI project |

> **How to use them:** download the repo, open the HTML file in any browser. No setup required.

---

## 🏋️ Exercises

Every lesson ends with a "Try It" box. Beyond that, the [`exercises/`](./exercises) folder has standalone challenges:

- [`exercises/prompting/`](./exercises/prompting) — 15 prompting challenges with example solutions
- [`exercises/python/`](./exercises/python) — Beginner-friendly Python AI snippets
- [`exercises/workflow/`](./exercises/workflow) — Real-world workflow design tasks

---

## 🛠️ Capstone Projects

After completing the course, build one (or all):

| Project | Difficulty | What You'll Build |
|---------|:----------:|-------------------|
| [Personal AI Assistant](./projects/01-personal-assistant.md) | ⭐ | A prompt template library tailored to your work |
| [Document Q&A Bot](./projects/02-document-qa.md) | ⭐⭐ | Ask questions about your own PDFs |
| [Code Review Helper](./projects/03-code-reviewer.md) | ⭐⭐⭐ | An AI that reviews your code against your style guide |

---

## 🚀 How to Use This Repo

**Option 1 — Read it on GitHub.** All lessons render with diagrams directly in your browser. Just start at [Module 1, Lesson 1](./module-01-foundations/01-what-ai-is.md).

**Option 2 — Clone it locally:**

```bash
git clone https://github.com/YOUR-USERNAME/ai-mastery.git
cd ai-mastery
```

Then open `README.md` in any markdown reader, or open the interactive HTML files directly in your browser.

**Option 3 — Fork it.** Make it your own. Add your notes, your prompts, your projects. This is yours.

> 📦 **Publishing this for the first time?** See [HOW-TO-PUBLISH.md](./HOW-TO-PUBLISH.md) for a step-by-step guide.

---

## 📊 Recommended Time Investment

```mermaid
pie title Suggested Hours Per Module
    "Module 1: Foundations" : 1
    "Module 2: Languages" : 1.5
    "Module 3: Prompting" : 2
    "Module 4: Workflow" : 1
    "Exercises & Projects" : 4.5
```

**Total: ~10 hours from zero to confident.** Spread over 2–4 weeks at 30 min/day is ideal.

---

## 🤝 Contributing

Found a typo? Have a better example? Want to add a translation? See [CONTRIBUTING.md](./CONTRIBUTING.md). All PRs welcome.

---

## 📜 License

MIT — use it, fork it, teach with it, sell courses based on it. See [LICENSE](./LICENSE).

---

## 🙏 Acknowledgments

Built drawing on research from Anthropic, DeepLearning.AI, Microsoft AI-For-Beginners, the Lakera prompting guide, and the broader open-source AI education community. See individual lessons for source citations.

---

<p align="center">
  <strong>Ready?</strong> → <a href="./module-01-foundations/01-what-ai-is.md">Start with Lesson 1.1</a>
</p>
