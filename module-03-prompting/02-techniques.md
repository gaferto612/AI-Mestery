# Lesson 3.2 — Seven Techniques That Actually Work

> **Time: 35 min · Difficulty: 🟡 Intermediate**
> Previous: [← Anatomy of a Prompt](./01-anatomy.md) · Next: [Model-Specific Tactics →](./03-model-specific.md)

---

## 🎯 What you'll learn

Seven evidence-backed prompting techniques, when to use each, and copy-pasteable examples.

> Open [`interactive/technique-picker.html`](../interactive/technique-picker.html) for a tool that picks the right technique for your task.

---

## When to use which

```mermaid
flowchart TD
    Start([Your task]) --> Q1{Multi-step<br/>reasoning needed?}
    Q1 -->|Yes| CoT[2. Chain-of-Thought]
    Q1 -->|No| Q2{Specific format<br/>or style?}
    Q2 -->|Yes| FS[1. Few-Shot Examples]
    Q2 -->|No| Q3{Creative or<br/>open-ended?}
    Q3 -->|Yes| Role[3. Role Assignment]
    Q3 -->|No| Q4{High stakes<br/>or complex?}
    Q4 -->|Yes| Critique[5. Self-Critique]
    Q4 -->|No| Q5{Don't know<br/>where to start?}
    Q5 -->|Yes| Reverse[4. Reverse Prompt]
    Q5 -->|No| Q6{Need structured<br/>output?}
    Q6 -->|Yes| Contract[6. Output Contract]
    Q6 -->|No| Chain[7. Prompt Chaining]

    style CoT fill:#dbeafe,stroke:#1e40af
    style FS fill:#dcfce7,stroke:#166534
    style Role fill:#fef3c7,stroke:#92400e
    style Critique fill:#fce7f3,stroke:#9d174d
    style Reverse fill:#ede9fe,stroke:#5b21b6
    style Contract fill:#fed7aa,stroke:#9a3412
    style Chain fill:#a7f3d0,stroke:#065f46
```

---

## 1. Few-Shot Prompting — Show, Don't Tell

Give the model 2–5 examples of the input-output pattern you want.

**Why it works:** the model is fundamentally a pattern-matcher. Examples are more concrete than instructions.

**Use when:** the output has a specific format, tone, or style you want consistently reproduced.

### Example

```
Classify each customer email as URGENT, NORMAL, or SPAM.

Examples:
Input: "My order arrived broken, I need a refund today!"
Output: URGENT

Input: "Hi, when can I expect my delivery?"
Output: NORMAL

Input: "CONGRATULATIONS YOU WON A PRIZE CLICK HERE"
Output: SPAM

Now classify:
Input: "I've been on hold for 45 minutes and this is unacceptable."
Output:
```

**Research note:** even *randomly labeled* examples often beat zero-shot. The format and distribution matter as much as the correctness.

---

## 2. Chain-of-Thought (CoT) — Make It Think

Ask the model to reason through the problem before giving the answer.

**Why it works:** the model generates token-by-token without "thinking ahead." Asking it to reason out loud gives it more tokens to work with before committing.

**Use when:** math, logic, multi-step analysis, anything where one careless step ruins the answer.

### Example — without CoT

```
A store sells apples for $0.50 each and oranges for $0.75 each.
If I buy 4 apples and 3 oranges, then use a 10% discount, what's the total?
```

The model might rush and get it wrong.

### Example — with CoT

```
A store sells apples for $0.50 each and oranges for $0.75 each.
If I buy 4 apples and 3 oranges, then use a 10% discount, what's the total?

Think through this step by step before giving the final answer:
1. Cost of apples
2. Cost of oranges
3. Subtotal
4. Discount
5. Final total
```

Much more reliable. Across published reasoning benchmarks, CoT typically improves accuracy by anywhere from a few percentage points to dramatic jumps on hard logic problems.

**Skip when:** simple lookups, factual recall, creative writing. CoT adds noise when no reasoning is needed.

---

## 3. Role Assignment — Set the Persona

Open the prompt with "You are a [specific expert]…"

**Why it works:** the model has learned how different experts talk and think. A "senior tax accountant" produces different text than a "creative copywriter."

**Use when:** you want a particular voice, depth, or perspective.

### Example

```
You are a constitutional law professor with 30 years of experience teaching
first-year law students. Your specialty is explaining complex precedents in
plain English without losing nuance.

Explain the holding in Brown v. Board of Education to a high school
sophomore who has never studied law.
```

**Keep roles realistic.** "You are a 10x genius rockstar" is not a role — it's flattery, and flattery is noise. "You are a senior backend engineer who specializes in PostgreSQL performance" is a role.

---

## 4. The Reverse-Prompt Trick — Let It Ask First

Before requesting your output, ask the model what it would need.

**Why it works:** the model often surfaces requirements you'd have missed.

**Use when:** complex deliverable, lots of context the model needs.

### Example

```
I want you to write a 1500-word article on prompt engineering for
non-technical professionals.

Before you write anything, list the 7 most important questions you'd need
me to answer to do this well. Don't write the article yet.
```

Then you answer the questions, and now you have a much richer brief than you'd have provided on your own.

---

## 5. Self-Critique and Iterate

Ask the model to evaluate its own output against the criteria, then revise.

**Why it works:** evaluation is often easier than generation. The model can spot weaknesses in its own draft.

**Use when:** quality matters more than speed. High-stakes outputs.

### Example

```
[Your original task here]

After producing the draft, score it 0-5 on:
- Correctness
- Completeness
- Clarity
- Actionability

If any score is below 4, revise and produce a new version.
Show me both the score and the final version.
```

This works especially well with Claude, which is well-tuned for "contract-style" evaluation steps.

---

## 6. Output Contract — Lock the Format

Specify the *exact* shape of the response, including a self-check.

**Why it works:** "be concise" is vague. "Three bullets, each under 15 words, each starting with a verb" is testable.

**Use when:** the output feeds into something else (a document, a database, a workflow).

### Example

```
[Your task]

Output contract:
- Format: JSON object
- Fields: { "summary": string, "key_points": string[], "confidence": "high"|"med"|"low" }
- "summary" must be one sentence, under 25 words
- "key_points" must have 3-5 items
- Before returning, verify your output matches this contract exactly.
```

Then your code can reliably parse the result.

---

## 7. Prompt Chaining — Break Big Tasks Into Steps

For complex tasks, don't try to do it in one prompt. Chain multiple prompts.

```mermaid
flowchart LR
    Input[📥 Big task] --> P1[Prompt 1<br/>Extract key facts]
    P1 --> P2[Prompt 2<br/>Generate outline]
    P2 --> P3[Prompt 3<br/>Write draft]
    P3 --> P4[Prompt 4<br/>Critique & revise]
    P4 --> Output[📤 Final output]

    style Input fill:#dbeafe
    style Output fill:#dcfce7
    style P1 fill:#fef3c7
    style P2 fill:#fef3c7
    style P3 fill:#fef3c7
    style P4 fill:#fef3c7
```

**Why it works:** each step has less to do, less to go wrong, and you can fix problems mid-pipeline.

**Use when:** the task has clear sub-stages, or a single prompt keeps failing.

### Example: writing a research summary

- **Prompt 1:** "Extract the 10 most important claims from this paper, with quotes."
- **Prompt 2:** "Group these claims into 3-4 themes."
- **Prompt 3:** "Write a 500-word summary organized around those themes."
- **Prompt 4:** "Review the summary for accuracy against the original claims."

Four small prompts beat one giant one.

---

## Combining techniques

The best prompts use 2–3 techniques together. Here's a real example combining role + few-shot + chain-of-thought + output contract:

```
ROLE: You are a senior customer success manager.

TASK: Analyze this customer feedback and decide what action to take.

EXAMPLES (few-shot):
Feedback: "App crashed twice during my presentation. Embarrassed."
Decision: { "severity": "high", "action": "personal_email", "owner": "CS" }

Feedback: "Wish you had a dark mode."
Decision: { "severity": "low", "action": "log_feature_request", "owner": "Product" }

NOW ANALYZE:
Feedback: "Pricing went up 30% with no notice. Considering canceling."

PROCESS (chain-of-thought):
1. Identify the underlying issue
2. Assess severity (revenue impact, churn risk)
3. Decide on action
4. Pick the right owner

OUTPUT CONTRACT:
{ "reasoning": "...", "severity": "low|med|high", "action": "...", "owner": "..." }
```

This single prompt would replace a 30-minute meeting.

---

## ⚡ Quick check

Match the technique to the situation:

1. The model keeps formatting its output inconsistently across runs.
2. You're solving a logic puzzle and the model keeps getting it wrong.
3. You want feedback in the voice of a particular kind of expert.
4. You've given the AI a complex task and you don't know what info it needs.

<details>
<summary>👉 Click for answers</summary>

1. **Few-shot** — show it 2-3 examples of the format you want.
2. **Chain-of-thought** — "think step by step before answering."
3. **Role assignment** — "You are a [specific expert]..."
4. **Reverse prompt** — "Before doing the task, list the questions you'd need answered."

</details>

---

## 🏋️ Try it yourself

Pick one of these challenges. Solve it twice — once with no technique, once using two techniques together. Compare.

1. Draft a difficult email to your boss asking for a raise.
2. Plan a 7-day trip to a city you've never visited.
3. Debug a piece of code you're stuck on.
4. Write a product description that doesn't sound like AI wrote it.

---

## 📚 Going Deeper

See the [`exercises/prompting/`](../exercises/prompting) folder for 15 hands-on challenges with example solutions.

---

<table>
<tr>
<td align="left"><a href="./01-anatomy.md">← Previous: Anatomy of a Prompt</a></td>
<td align="right"><a href="./03-model-specific.md">Next: Model-Specific Tactics →</a></td>
</tr>
</table>
