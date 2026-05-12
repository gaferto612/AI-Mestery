# 📝 Prompting Exercises

Fifteen challenges to sharpen your prompting. Each has a brief and an example solution.

> 💡 **How to do these well:** write your prompt before looking at the solution. Run it. Compare results. Then look. The point isn't to memorize answers — it's to develop your own taste.

---

## Foundation (Module 3.1)

### Exercise 1 — The six-element rewrite

Take this lazy prompt and rewrite it using all six elements from Lesson 3.1:

> *"Write me an email to my landlord about my broken heating."*

<details>
<summary>👉 Example solution</summary>

```
ROLE: You are a tenant who writes clear, calm, factual emails to landlords.

TASK: Write an email to my landlord requesting urgent repair of the heating system.

CONTEXT:
- I live in apartment 4B at 123 Elm Street, Aalborg.
- The heating has been broken since Monday 6 days ago.
- It's currently 4°C outside.
- I have a 6-month-old baby.
- I texted the landlord on Tuesday with no reply.
- My lease says heating repair is the landlord's responsibility.

CONSTRAINTS:
- Under 150 words.
- Calm and professional tone — not angry.
- Document the timeline factually.
- State a specific request and a specific deadline.

OUTPUT FORMAT:
- Subject line
- Email body

EXAMPLES: -
```
</details>

---

### Exercise 2 — Context starvation rescue

This prompt is starving the model of context:

> *"Write a launch announcement for our new product."*

List the **8 pieces of context** the AI would need to do this well.

<details>
<summary>👉 Example solution</summary>

1. What the product actually is
2. Who built it (company name + size + stage)
3. Who the audience is (existing users? new market?)
4. What problem it solves
5. The brand voice (formal? playful? technical?)
6. Where the announcement goes (LinkedIn? blog? email?)
7. The call-to-action (sign up? buy? schedule demo?)
8. Date and any embargo / coordination constraints

Bonus: pricing, availability geography, link to the product.
</details>

---

### Exercise 3 — The "make it good" trap

Take this output a colleague accepted from AI:

> *"Our new platform leverages cutting-edge AI to deliver synergistic value across stakeholder verticals, empowering users to achieve unprecedented outcomes."*

Write a prompt that would have generated something useful instead.

<details>
<summary>👉 Example solution</summary>

The original prompt was probably "make it sound professional" or "improve this." A better prompt:

```
Rewrite this sentence so a skeptical reader could tell exactly:
- What the product does
- Who it's for
- What outcome they'd see

Ban these words: leverage, synergy, empower, cutting-edge, unprecedented, value, solution, vertical, stakeholder.

Original: [paste]

Output: one revised sentence under 25 words.
```
</details>

---

## Techniques (Module 3.2)

### Exercise 4 — Few-shot for tone

You're writing in a distinctive voice (say, your own LinkedIn voice). Set up a few-shot prompt that captures the pattern using 3 examples of posts you've written.

<details>
<summary>👉 Example solution</summary>

```
You write LinkedIn posts in this voice. Three real examples:

Example 1:
"Three years ago I refused to use ChatGPT in client work.
Today I refuse to deliver client work without it.
What changed wasn't the tool. It was where I stopped pretending."

Example 2:
"The senior engineers I learn most from share one habit:
They write their reasoning before writing their code.
You can see the difference in their PRs."

Example 3:
"'Best practices' is what we call our scars.
Treat them like advice from someone older, not commandments.
Some apply to you. Some don't. Almost none apply forever."

Now write a new post in this voice on the topic of [TOPIC].
Constraints: 3 lines, no emojis, no hashtags, lead with the unexpected.
```

The pattern is captured by example, not described in words.
</details>

---

### Exercise 5 — Chain-of-thought for a tricky logic problem

Get the AI to solve this without CoT, then with CoT. Compare:

> *Three people are in a queue. Alice is not first. The person in front of Bob is not Carol. Who is where?*

<details>
<summary>👉 Example solution</summary>

**Without CoT:** the model often just blurts an answer and gets it wrong.

**With CoT prompt:**
```
[problem]

Think through this step by step:
1. What positions are possible?
2. Apply constraint 1: Alice is not first.
3. Apply constraint 2: the person in front of Bob is not Carol.
4. Check which arrangements satisfy both.
5. Then state the final answer.
```

Answer: positions are 1-2-3. Alice ≠ 1, so Alice is 2 or 3. "Person in front of Bob is not Carol" means either Bob is first (no one in front), or the one in front is Alice. If Bob is first → Alice is 2 or 3 and Carol fills the other → Carol=3 is fine. If Bob is 2 → in front is 1, can't be Carol → 1 is Alice, but Alice can't be 1 → contradiction. If Bob is 3 → in front is 2, can't be Carol → 2 is Alice, leaving Carol at 1 — valid.

Two arrangements satisfy: **Bob–Alice–Carol** or **Carol–Alice–Bob**.

The exercise isn't to get one answer — it's to notice that CoT makes the model actually work through it rather than guess.
</details>

---

### Exercise 6 — Role-as-tool

Solve the same task three times with different roles and compare:

> *"Critique this opening paragraph of my essay: [paste any paragraph]"*

- Role 1: "harsh literary critic"
- Role 2: "supportive writing teacher"
- Role 3: "skeptical reader who buys exactly 0 essays a year"

<details>
<summary>👉 What you'll notice</summary>

Each role surfaces *different* problems. The harsh critic finds craft issues. The supportive teacher finds confidence gaps. The skeptical reader finds the place they'd close the tab.

Lesson: use roles like lenses, not personalities.
</details>

---

### Exercise 7 — The reverse prompt

You want AI help with a complex task, but you're not sure what info you need to give it. Practice the reverse prompt:

> *"I want to write a personal essay about leaving my job. Before writing anything, ask me the 7 most important questions you'd need answered first."*

<details>
<summary>👉 Why this works</summary>

The model surfaces questions like:
- Who's the audience? (peers? recruiters? future you?)
- What's the emotion underneath the decision?
- What changed for you that hadn't changed before?
- What's the takeaway you want a reader to leave with?
- What level of professional discretion is appropriate?
- What tone do you want — reflective, defiant, grateful?
- What's the venue — public blog, LinkedIn, private journal?

Most of these you wouldn't have thought to specify. That's the whole point.
</details>

---

### Exercise 8 — The output contract

Turn this vague request into a strict output contract:

> *"Summarize this article for our internal newsletter."*

<details>
<summary>👉 Example solution</summary>

```
OUTPUT CONTRACT:
- Format: JSON
- Fields: {
    "headline": string (under 8 words),
    "deck": string (one sentence, under 25 words),
    "bullets": string[] (exactly 3 items, each under 15 words),
    "implication": string (one sentence answering "so what for us?"),
    "tags": string[] (1-3 single-word tags)
  }
- Headline must be in active voice
- No promotional language
- Before responding, verify your output matches this contract exactly
```

Now the output is machine-parseable AND consistent run to run.
</details>

---

### Exercise 9 — Prompt chaining

Decompose this into 3-4 chained prompts:

> *"Take these 20 customer support tickets and tell me what we should improve."*

<details>
<summary>👉 Example solution</summary>

**Chain:**
1. **Categorize:** "For each ticket, output: {ticket_id, category, severity, root_cause_guess}. Categories: [list yours]."
2. **Aggregate:** "Given these categorized tickets, what 3-5 themes emerge? For each: count, severity, representative examples."
3. **Prioritize:** "Given these themes, which 3 should we tackle first? Score on: impact (how many users), severity, fix difficulty."
4. **Action plan:** "For the top 3, propose one concrete improvement each."

Each step has less to do. Each is testable. Each is auditable.
</details>

---

## Real-world patterns

### Exercise 10 — Negotiation drafting

Write a prompt for drafting an email asking for a raise. You should be able to plug it into any AI and get a usable first draft.

<details>
<summary>👉 Example solution</summary>

```
ROLE: You are a career coach who specializes in salary negotiation.

TASK: Draft an email to my manager requesting a 15% raise meeting.

CONTEXT:
- I've been in role 18 months.
- I've taken on additional scope: [LIST 2-3 SPECIFICS].
- Industry data suggests I'm 12% below market for my title.
- My manager is data-driven, respects directness, dislikes preamble.
- I have a strong relationship with them.

CONSTRAINTS:
- Under 130 words.
- Lead with what I want (a meeting), not the case.
- Reference one concrete recent win.
- No apologetic hedging.
- Don't quote a specific salary number in the email — save that for the meeting.

OUTPUT: subject line + email body. Then a 2-sentence rationale on choices made.
```
</details>

---

### Exercise 11 — Hard conversation, three drafts

Draft a message giving difficult feedback to a teammate. Generate three versions: blunt, direct-but-warm, very diplomatic. Notice how the prompt should differ for each.

<details>
<summary>👉 What to notice</summary>

The role assignment changes most. "A blunt senior who values clarity over feelings" vs "a warm mentor who leads with concern" vs "a senior diplomat for whom relationships are infrastructure."

Same task. Different lens. Three different — and useful — messages.
</details>

---

### Exercise 12 — The pre-mortem

Write a prompt that helps you stress-test a plan you're considering. The output should be specific to your situation, not generic advice.

<details>
<summary>👉 Example solution</summary>

```
Imagine it's 6 months from now and the plan below failed badly.
Write the post-mortem.

What were the warning signs in months 1-2 that I ignored?
What assumption turned out to be wrong?
What boring, predictable thing did I overlook?

Be specific and concrete to MY plan, not generic startup advice.

MY PLAN:
[paste your plan in detail — what you'll do, when, what success looks like]

Format:
- Timeline of how it unfolded (5-7 dated bullets)
- The 3 most important warning signs
- The single assumption that turned out to be wrong
- 3 things I should do differently this week to prevent this
```
</details>

---

### Exercise 13 — Steelman

Take a strongly-held view of yours. Write a prompt that gets AI to genuinely argue against it. Notice if it pulls punches.

<details>
<summary>👉 Tactic</summary>

The naive prompt "argue against X" often gets weak rebuttals because the model tries to be agreeable. Better:

```
I believe [X]. I want you to write the strongest possible case against X — 
the version a brilliant, sympathetic critic with no political motive would make.

Your job is not to be balanced. Your job is to find the cracks in my view 
that I have overlooked. Pull no punches. Reference specific evidence I would 
have to grapple with.

If you find yourself agreeing with me or hedging, that's a sign you're 
not doing the exercise.
```

You'll notice the model can do this well — but only when you explicitly grant permission. By default it nudges toward agreement.
</details>

---

### Exercise 14 — Multi-prompt research

Pick a topic you want to learn. Design a 5-prompt chain that takes you from total ignorance to a working summary, with citations, in 30 minutes.

<details>
<summary>👉 Example chain</summary>

1. *"Give me a 10-bullet primer on [TOPIC] for someone with no background. Each bullet a complete sentence."*
2. *"For each of those 10 points, what's the most important thing a beginner misunderstands? List as: Point → Misconception → Reality."*
3. *"What are the 5 most influential books, papers, or people in this field? For each, one sentence on why."*
4. *"What are the 3 active debates or open questions in this field as of 2026? What are the camps and their evidence?"* (use a search-enabled tool for this)
5. *"Generate 5 questions a sharp interviewer would ask someone claiming basic literacy in this field."*

By the end you have a primer, a debate map, sources, and a self-test. Roughly 30 minutes.
</details>

---

### Exercise 15 — The personal-style prompt

Write one prompt that produces a response in your own writing voice, based on a few samples of your writing. Use it on a real task you have this week.

<details>
<summary>👉 Tactic</summary>

This is a high-value reusable. The structure:

```
You are an extension of my writing voice. Here are 3 paragraphs I wrote:

[Paragraph 1]
[Paragraph 2]  
[Paragraph 3]

Analyze the patterns: sentence length, vocabulary range, rhythm, how I open, how I close, what I avoid.

Now write [NEW PIECE] in this voice.

Before delivering, verify it matches the patterns you identified. Flag any moments where you had to guess.
```

Save this as a template. Update the 3 samples once a quarter as your voice evolves. Result: AI drafts that don't feel like AI drafts.
</details>

---

<table>
<tr>
<td align="left"><a href="../README.md">← Back to exercises</a></td>
<td align="right"><a href="../python/README.md">Python exercises →</a></td>
</tr>
</table>
