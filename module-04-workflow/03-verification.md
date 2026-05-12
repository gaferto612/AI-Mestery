# Lesson 4.3 — Verification & Safety

> **Time: 20 min · Difficulty: 🟢 Beginner**
> Previous: [← Building Your Prompt Library](./02-prompt-library.md) · Next: [Projects →](../projects/01-personal-assistant.md)

---

## 🎯 What you'll learn

- What AI is genuinely bad at and shouldn't be trusted with
- A simple verification framework based on stakes
- How to use AI safely in your work without losing the productivity gain

---

## The core tension

Throughout this course we've talked about how to *use* AI well. This lesson is the counterweight: how to use it *responsibly*.

```mermaid
flowchart LR
    Productivity[⚡ Productivity gain] -- balance --> Verification[🔍 Verification effort]

    style Productivity fill:#dcfce7,stroke:#166534
    style Verification fill:#fef3c7,stroke:#92400e
```

Too little verification and AI's confident mistakes will hurt you. Too much and you lose the speed advantage. The trick is matching effort to stakes.

---

## The 6 things AI is genuinely bad at

These aren't "AI sometimes gets these wrong." These are categories where you should assume AI is unreliable and act accordingly.

### 1. Citations and sources

AI confidently invents:
- Academic papers that don't exist
- Real authors writing on topics they never wrote about
- Specific quotes that were never said
- URLs that 404

**Verify by:** clicking through to every source. If you can't, don't cite it.

### 2. Specific numbers and statistics

AI will give you a confident-sounding number with no real source.

**Verify by:** treating any unsourced statistic as approximate. For anything that matters, find the actual primary source.

### 3. Current information past the model's cutoff

Models have knowledge cutoffs (often 6-12 months old). They don't know about recent events unless connected to web search.

**Verify by:** using web-search-enabled tools (Perplexity, Claude/GPT with search) for anything time-sensitive, or checking dates explicitly.

### 4. Legal, medical, and financial specifics

AI can explain concepts well. AI cannot apply them safely to *your* specific situation.

**Verify by:** treating AI as a starting point for understanding, then consulting a real professional for the actual decision.

### 5. Code that "looks right"

AI generates plausible-looking code that uses functions that don't exist, libraries with wrong names, or syntax that compiles but does the wrong thing.

**Verify by:** actually running the code. Reading it line by line. Especially for security-sensitive code, never trust on sight.

### 6. Anything where it might agree with you to be nice

Models are trained to be helpful and agreeable. They will often validate ideas they shouldn't.

**Verify by:** explicitly asking for disagreement. "What's the strongest argument against this?"

---

## The verification framework

Match verification effort to stakes:

```mermaid
flowchart TD
    Task[AI produced something] --> Q1{Will anyone<br/>be affected by errors?}

    Q1 -->|No - private notes| Low[🟢 LOW STAKES<br/>Skim only]

    Q1 -->|Yes, mildly| Q2{Is it factual content?}
    Q2 -->|No - draft/format| Med1[🟡 MEDIUM<br/>Read fully<br/>Spot-check facts]
    Q2 -->|Yes - facts/data| Med2[🟠 MEDIUM-HIGH<br/>Verify every claim<br/>Source-check]

    Q1 -->|Yes, significantly| Q3{Health, money,<br/>safety, legal?}
    Q3 -->|No - business decision| High[🔴 HIGH<br/>Verify everything<br/>Get a second human eye]
    Q3 -->|Yes| Critical[⛔ CRITICAL<br/>Treat AI as starting point<br/>Professional review required]

    style Low fill:#dcfce7,stroke:#166534
    style Med1 fill:#fef3c7,stroke:#92400e
    style Med2 fill:#fed7aa,stroke:#9a3412
    style High fill:#fee2e2,stroke:#991b1b
    style Critical fill:#7f1d1d,stroke:#7f1d1d,color:#fff
```

| Stakes | Examples | Verification effort |
|--------|----------|---------------------|
| 🟢 **Low** | Personal note, brainstorm, casual draft | Skim |
| 🟡 **Medium** | Internal memo, code prototype | Read fully, check facts |
| 🟠 **Medium-high** | Public-facing content, business plan | Verify every claim |
| 🔴 **High** | Code that ships, major decisions | Multiple human eyes |
| ⛔ **Critical** | Medical, legal, financial decisions | Professional review |

---

## Three verification tactics that scale

### Tactic 1 — Have AI tag its own uncertainty

Add this to any factual prompt:

```
For each claim in your response, tag it as:
[FACT] - well-established, easily verifiable
[CLAIM] - I believe this but it may need verification
[INFERENCE] - my reasoning, not a fact
[UNCERTAIN] - I'm not confident; please verify
```

You'll be surprised how often the AI itself flags things that should be checked.

### Tactic 2 — Ask "what would you check?"

After getting an output, ask:

> "If you were going to verify this output before publishing it, what are the 3 most important things to check?"

The AI usually does a good job listing its own weak points. Read its list. Check those things.

### Tactic 3 — The independent second pass

For high-stakes outputs, ask a *different model* to critique it. Or ask the same model in a fresh conversation, framed as: "I'm reviewing this for a colleague. What's wrong with it?"

Same model, fresh context, evaluator framing → catches a surprising number of issues.

---

## Privacy and data safety

```mermaid
flowchart TD
    Data[Data you want to share with AI] --> Q1{Is it confidential?}
    Q1 -->|No - public info| Send[✅ Use any AI tool]
    Q1 -->|Yes| Q2{Customer/personal data?}
    Q2 -->|No - internal but not sensitive| Q3{Does your company have<br/>an enterprise AI agreement?}
    Q2 -->|Yes - PII, PHI, financial| Local[⚠️ Use a local/private model<br/>OR strip identifiers first]
    Q3 -->|Yes| Enterprise[✅ Use the enterprise tier]
    Q3 -->|No| Caution[⚠️ Strip specifics<br/>OR ask permission first]

    style Send fill:#dcfce7,stroke:#166534
    style Enterprise fill:#dcfce7,stroke:#166534
    style Caution fill:#fef3c7,stroke:#92400e
    style Local fill:#fee2e2,stroke:#991b1b
```

**Rules of thumb:**

- ❌ **Never paste:** social security numbers, full credit card numbers, medical records, passwords, security tokens, customer PII.
- ⚠️ **Be careful with:** internal company strategy, unreleased plans, competitive info, anything covered by NDA.
- ✅ **Generally fine:** public information, your own anonymized notes, code that's already public, generic work tasks.

When in doubt, anonymize first. "John Smith, age 47, lives at 123 Main Street" becomes "the customer." The AI can still help; the privacy risk drops.

---

## What about hallucinations?

A **hallucination** is when AI confidently states something false. They happen with every model, including the best ones.

Three patterns:

```mermaid
flowchart TB
    H1[Confidently invented facts<br/><i>'The capital of Australia is Sydney'</i>]
    H2[Made-up citations<br/><i>'According to Smith et al. 2019...'</i>]
    H3[Plausible but wrong reasoning<br/><i>Math that looks right but isn't</i>]

    H1 --> Fix1[Verify facts you don't know]
    H2 --> Fix2[Click every citation]
    H3 --> Fix3[Check work on calculations]

    style H1 fill:#fee2e2,stroke:#991b1b
    style H2 fill:#fee2e2,stroke:#991b1b
    style H3 fill:#fee2e2,stroke:#991b1b
    style Fix1 fill:#dcfce7,stroke:#166534
    style Fix2 fill:#dcfce7,stroke:#166534
    style Fix3 fill:#dcfce7,stroke:#166534
```

**Why they happen:** the model is predicting plausible text, not retrieving facts from a database. When it doesn't actually "know" something, it generates something that *sounds* right, because that's what its training optimized for.

**The fix isn't to trust less.** It's to verify the right things. You're not adversaries with AI — you're collaborators where you do the verification it can't.

---

## The ethics of using AI in your work

A few situations where being upfront matters:

- **At school:** check your institution's AI policy. "I used AI for [specific thing]" is usually better than hiding it.
- **In published writing:** disclose AI involvement honestly. Readers care.
- **In client work:** if your client expects "your" work, get clarity on whether AI use is acceptable.
- **In hiring:** many companies now expect AI-augmented work. Some forbid it. Know the rules.

The world is still figuring out norms. But "I didn't think to mention it" rarely lands well when it comes out later. Default to transparency.

---

## ⚡ Quick check

For each scenario, what level of verification?

1. Using AI to draft your weekly status update for your manager.
2. Using AI to help write a research paper you're submitting to a journal.
3. Using AI to summarize your own meeting notes that nobody else will see.
4. Using AI to draft a legal contract for your small business.
5. Using AI to generate a marketing email going to 50,000 customers.

<details>
<summary>👉 Click for answers</summary>

1. **Medium.** Read it through, fact-check anything specific.
2. **High.** Every claim, every citation must be verified independently. Many journals require disclosure.
3. **Low.** Skim. Personal stakes only.
4. **Critical.** Use AI to understand and draft, but a real lawyer must review before signing.
5. **High.** Going to 50k people means every error gets seen by thousands. Verify thoroughly.

</details>

---

## 🏋️ Try it yourself

For the AI work you did today (or this week), apply the framework:
- What stakes was each output at?
- Did you verify proportionally?
- Were there any items you should have verified more carefully?

This isn't about feeling bad. It's about building the reflex of "what's the appropriate verification level here?" before you hit publish.

---

## ✅ Module 4 Complete!

You now know:
- The daily workflow that actually generates productivity gains
- How to build a prompt library that compounds
- How to verify AI output proportionally to stakes
- What AI is genuinely bad at and shouldn't be trusted with

**You've completed the course curriculum.** Where to next?

→ [**Capstone Projects**](../projects/01-personal-assistant.md) — build something real
→ [**Exercises**](../exercises/) — practice with structured challenges
→ [**Interactive Tools**](../interactive/) — open the widgets in your browser

---

<table>
<tr>
<td align="left"><a href="./02-prompt-library.md">← Previous: Prompt Library</a></td>
<td align="right"><a href="../projects/01-personal-assistant.md">Next: Capstone Projects →</a></td>
</tr>
</table>
