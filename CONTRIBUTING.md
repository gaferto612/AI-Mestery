# Contributing to AI Mastery

Thanks for wanting to help. This course is better when more people contribute. Here's how.

---

## Ways to contribute

### 🐛 Fix typos and broken links
The lowest-friction contribution. Open a PR with the fix. Done.

### 📝 Improve existing lessons
Found a confusing passage? A diagram that doesn't quite work? A better example?
Open an issue or PR. Be specific about *why* your version is clearer.

### ✨ Add new content
- A new exercise for an existing module
- A new starter prompt for the prompt library lesson
- A new diagram that explains something better than the current one
- A translation of a lesson into another language

### 🐦 Update outdated information
This is a fast-moving field. If a model name, statistic, or capability has changed, fix it.

### 🌐 Translate
Translations are very welcome. Put translated content in `translations/<language-code>/`. Open an issue first so we can coordinate.

---

## Style conventions

To keep the course coherent, please match these patterns when you contribute:

### Lesson structure
Each lesson follows this template:

```
# Lesson X.Y — Title

> Time · Difficulty · Previous/Next links

## 🎯 What you'll learn
- Three bullet points

## Body content
With mermaid diagrams, tables, and concrete examples.

## ⚡ Quick check
Self-test questions with collapsible answers.

## 🏋️ Try it yourself
One actionable challenge.

## 📚 Going Deeper
Links to external resources.

## Footer navigation
```

### Voice
- **Direct.** "Use X" not "you might consider potentially using X."
- **Concrete.** Specific examples over abstract principles.
- **Honest.** Name what AI is bad at, not just what it's good at.
- **No hype.** Avoid "revolutionary," "game-changing," "unprecedented."

### Diagrams
Use Mermaid. GitHub renders it natively. See [the GitHub Mermaid docs](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) for syntax.

### Color coding by module
- 🟦 Module 1 (Foundations) — blues
- 🟨 Module 2 (Languages) — yellows/golds
- 🟩 Module 3 (Prompting) — greens
- 🟪 Module 4 (Workflow) — purples

---

## PR checklist

Before opening a pull request:

- [ ] Your change builds (markdown renders correctly on GitHub)
- [ ] Internal links still work (re-check after renaming files)
- [ ] Diagrams render (paste your `mermaid` block into the [Mermaid Live Editor](https://mermaid.live) to verify)
- [ ] No broken external links
- [ ] No leaked API keys (yes, this has happened to other repos)
- [ ] Your change is focused — one improvement per PR

---

## What we won't merge

- Marketing for specific products (course should stay vendor-neutral where possible)
- Adding affiliate links
- Generated content that wasn't reviewed by a human
- Major reorganizations without prior discussion in an issue
- Changes that significantly add length without adding clarity

---

## Reporting issues

Open an issue with:

- **What you expected:** the behavior or content you anticipated
- **What you found instead:** the actual issue
- **Where:** specific file and section
- **Suggested fix:** if you have one

A good bug report is worth a thousand "this is broken" messages.

---

## Code of conduct

Be kind. Critique ideas, not people. Assume good intent. The course should be welcoming to people at all levels of AI literacy — including beginners who feel intimidated by jargon. Write like you're teaching a friend.

If something genuinely problematic happens, open an issue.

---

## License

By contributing, you agree that your contributions are licensed under the same [MIT License](./LICENSE) as the rest of the project.

---

Thanks again. The course is better because of you.
