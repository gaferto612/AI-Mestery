# Lesson 3.4 — Common Mistakes & Anti-Patterns

> **Time: 20 min · Difficulty: 🟢 Beginner**
> Previous: [← Model-Specific Tactics](./03-model-specific.md) · Next: [Daily Workflow →](../module-04-workflow/01-daily-workflow.md)

---

## 🎯 What you'll learn

The 10 most common mistakes people make with AI, why they happen, and the fix for each.

---

## The mistakes, ranked by how much they cost you

```mermaid
flowchart TB
    M1[1. Accepting the first output] --> M2[2. Vague success criteria]
    M2 --> M3[3. Context starvation]
    M3 --> M4[4. One giant mega-prompt]
    M4 --> M5[5. Length confused with quality]
    M5 --> M6[6. Trusting fabricated citations]
    M6 --> M7[7. Not verifying high-stakes outputs]
    M7 --> M8[8. Sycophancy as confirmation]
    M8 --> M9[9. Switching models constantly]
    M9 --> M10[10. Asking for opinions on what to do]

    style M1 fill:#fee2e2,stroke:#991b1b
    style M2 fill:#fee2e2,stroke:#991b1b
    style M3 fill:#fee2e2,stroke:#991b1b
    style M4 fill:#fed7aa,stroke:#9a3412
    style M5 fill:#fed7aa,stroke:#9a3412
    style M6 fill:#fee2e2,stroke:#991b1b
    style M7 fill:#fee2e2,stroke:#991b1b
    style M8 fill:#fef3c7,stroke:#92400e
    style M9 fill:#fef3c7,stroke:#92400e
    style M10 fill:#fef3c7,stroke:#92400e
```

---

## 1. ❌ Accepting the first output

**The mistake:** You ask for something, you get a response, you copy-paste it, you move on.

**The cost:** the first output is almost never the best one. People who get great work out of AI iterate. They push back, ask for alternatives, request revisions.

**The fix:** treat the first output as a draft, not a deliverable. Standard follow-ups:
- "What's missing?"
- "Make it 50% shorter without losing anything important."
- "Give me three alternatives with different angles."
- "What would a critic say about this?"

---

## 2. ❌ Vague success criteria

**The mistake:** "Make it good." "Make it better." "Improve this."

**The cost:** the model has nothing to optimize toward, so it falls back on generic improvements.

**The fix:** define what "good" looks like before asking.
- ❌ "Make this email better."
- ✅ "Make this email shorter, less apologetic, and lead with the news instead of the apology."

---

## 3. ❌ Context starvation

**The mistake:** asking for help with no background. "Write a launch announcement."

**The cost:** the model produces generic, off-target output because it had to guess.

**The fix:** spend 30 seconds adding 4-5 lines of context before your task.

```
ABOUT US: We're a 4-person team. AI tool for accountants. Pre-launch.
AUDIENCE: Solo accountants and small firms. Skeptical of AI.
TONE: Plain English, warm, no hype.
WHAT'S NEW: Public beta opens Tuesday.

Write a 200-word announcement post for LinkedIn.
```

The before-and-after on this is dramatic. Try it.

---

## 4. ❌ One giant mega-prompt

**The mistake:** you cram every requirement, constraint, and context into one massive prompt and hope.

**The cost:** the model can't keep track of everything, drops requirements, produces inconsistent output.

**The fix:** break it into a chain. Prompt 1 does part A. Prompt 2 takes the output and does part B. And so on. (See [Lesson 3.2](./02-techniques.md) on prompt chaining.)

---

## 5. ❌ Confusing length with quality

**The mistake:** assuming a 500-word prompt is better than a 100-word prompt.

**The cost:** wasted tokens (= money on the API), confused model, lower quality output.

**The fix:** structured beats long. A clear 100-word prompt with the 6 elements from [Lesson 3.1](./01-anatomy.md) usually beats a 500-word stream of consciousness.

---

## 6. ❌ Trusting fabricated citations

**The mistake:** asking for sources, getting a list, and using them without checking.

**The cost:** AI models *will* invent plausible-sounding citations. Real-sounding journals, real-sounding authors, completely fake papers. This has happened to lawyers in court. Don't be that person.

**The fix:**
1. Never cite something without clicking through to confirm it exists.
2. Use models with grounded web search (Perplexity, Claude/GPT with search enabled) when sources matter.
3. Ask the model to clearly mark anything it's uncertain about.

```
For each claim in your response, flag it as either:
[VERIFIED] - I'm confident this is correct
[UNCERTAIN] - I'm less sure, please verify
[INFERENCE] - This is my reasoning, not a fact
```

---

## 7. ❌ Not verifying high-stakes outputs

**The mistake:** using AI output directly for things that matter — published content, code that ships, decisions with consequences.

**The cost:** AI confidently produces wrong facts, broken code, and bad recommendations. Sometimes subtly wrong in ways you won't catch unless you check.

**The fix:** match verification effort to the stakes.

```mermaid
flowchart TD
    Output[AI Output] --> Stakes{What are the stakes?}
    Stakes -->|Low<br/>casual draft| Accept[Use as-is]
    Stakes -->|Medium<br/>internal work| Skim[Skim for obvious errors]
    Stakes -->|High<br/>published/shipping| Verify[Verify every claim<br/>Read every line]
    Stakes -->|Critical<br/>medical/legal/financial| Expert[Have a human expert review]

    style Accept fill:#dcfce7,stroke:#166534
    style Skim fill:#fef3c7,stroke:#92400e
    style Verify fill:#fed7aa,stroke:#9a3412
    style Expert fill:#fee2e2,stroke:#991b1b
```

---

## 8. ❌ Mistaking sycophancy for confirmation

**The mistake:** AI models tend to agree with you. If you say "I think X, what do you think?", they often confirm X.

**The cost:** you mistake AI agreement for genuine validation of your idea.

**The fix:** ask for disagreement explicitly.
- "What's the strongest argument *against* this?"
- "Pretend you're a harsh critic. What's wrong with this plan?"
- "What am I missing? What would make this fail?"

A useful default phrasing: *"Steelman the opposite view."*

---

## 9. ❌ Switching models constantly

**The mistake:** trying Claude, then ChatGPT, then Gemini, then Claude again, never going deep on any of them.

**The cost:** you never learn any model's specific quirks, so you stay at a beginner level on all of them.

**The fix:** pick one as your daily driver for at least a month. Get genuinely good at it. *Then* add a second if you have a real need (specific feature, specific cost concern, specific strength).

---

## 10. ❌ Asking AI what *you* should do

**The mistake:** "Should I take this job?" "Should I marry this person?" "Should I invest in X?"

**The cost:** the model has no real knowledge of your life, your values, your risk tolerance, or your situation. It will generate a plausible-sounding answer based on patterns from people who asked similar questions online.

**The fix:** use AI to *think with*, not to *decide for*.

```
✅ Better prompts:
"Help me list the trade-offs of these two job offers."
"What questions should I be asking myself about this decision?"
"What are the strongest arguments on each side?"
"Stress-test my reasoning: I'm leaning toward X because Y."
```

You make the decision. AI helps you see it more clearly.

---

## The anti-pattern cheat sheet

| ❌ Don't say | ✅ Say instead |
|-----------|-------------|
| "Make it better" | "Make it [shorter / sharper / more formal / etc.]" |
| "Is this good?" | "What's the strongest argument against this?" |
| "Write me a blog post" | "Write a 500-word blog post for [audience] about [topic]. Tone: [X]. Lead with [Y]." |
| "Cite some sources" | "Cite sources you can verify exist. Mark uncertain ones [UNCERTAIN]." |
| "What should I do?" | "Help me think through this decision. What am I missing?" |
| "Summarize this" | "Summarize this in 3 bullets for [audience], leading with [angle]." |
| "Is X true?" | "What's the evidence for X? What's the evidence against?" |

---

## ⚡ Quick check

For each prompt, what's the anti-pattern?

1. "Write me a great essay about climate change."
2. "Should I quit my job and become a freelancer?"
3. "Find me 5 academic papers about prompt engineering."
4. "I have this idea for an app. Is it good?"

<details>
<summary>👉 Click for answers</summary>

1. **Vague success criteria + context starvation.** What audience? What length? What angle? What stance?
2. **Asking AI to decide for you.** AI doesn't know your life. Ask it to help you think.
3. **Inviting fabricated citations.** AI will likely make some up. Use a search-grounded tool, or ask it to flag uncertainty.
4. **Inviting sycophancy.** Ask "what are the strongest objections to this idea?" instead.

</details>

---

## 🏋️ Try it yourself

Look at the last 5 prompts you wrote to any AI. How many of these 10 mistakes can you find? Be honest. This isn't about feeling bad — it's about seeing the patterns.

Now rewrite one of them, fixing every mistake. Run it. Compare.

---

## ✅ Module 3 complete!

You now know:
- The 6-element structure of a great prompt
- Seven techniques that actually work
- How to tune prompts for different models
- The 10 mistakes that cost the most quality

You're in the top 10% of AI users just from this module. Module 4 is where you turn that skill into a daily habit that compounds.

---

<table>
<tr>
<td align="left"><a href="./03-model-specific.md">← Previous: Model-Specific Tactics</a></td>
<td align="right"><a href="../module-04-workflow/01-daily-workflow.md">Next: The Daily Workflow →</a></td>
</tr>
</table>
