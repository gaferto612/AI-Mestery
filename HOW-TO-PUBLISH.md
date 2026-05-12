# 🚀 How to Publish This to GitHub

You have the full course as a folder. Now let's get it on GitHub so you can share it, fork it, and use it as a real learning home.

This guide assumes you've never published a repo. Skip ahead if you have.

---

## Option 1 — The web upload way (no command line)

The easiest path. Takes about 5 minutes.

### 1. Create a GitHub account
If you don't have one: go to [github.com](https://github.com) and sign up. Free.

### 2. Create a new repository
- Click the `+` in the top-right corner → **New repository**
- **Name:** `ai-mastery` (or anything you like)
- **Description:** "An interactive course for learning AI — diagrams, exercises, projects"
- **Public** (so others can learn from it)
- ✅ Don't tick "Add a README" — you already have one
- Click **Create repository**

### 3. Upload the files
On the new empty repo page, click **"uploading an existing file"** in the quick-setup section.

- Drag the entire `ai-mastery` folder contents (NOT the folder itself — its insides) into the upload zone
- Or click "choose your files" and select everything from inside the folder
- Wait for upload to finish
- Scroll down, write a commit message like "Initial commit", click **Commit changes**

Done. Your course is live at `github.com/YOUR-USERNAME/ai-mastery`.

### 4. Verify it works
- Click the README.md — make sure the badges and diagrams render
- Click into a lesson — make sure the Mermaid diagrams show as actual diagrams (not code)
- Open one of the `interactive/*.html` files by going to it, then clicking the "Raw" button — that gives you the raw HTML which the browser will render

> **Tip:** for the HTML widgets to be linkable directly from the README, you need GitHub Pages. See the "GitHub Pages" section below.

---

## Option 2 — The Git command-line way

If you're comfortable with the terminal:

```bash
cd ai-mastery   # the unzipped folder

git init
git add .
git commit -m "Initial commit"

# Create the empty repo on github.com first, then:
git remote add origin https://github.com/YOUR-USERNAME/ai-mastery.git
git branch -M main
git push -u origin main
```

---

## Optional: enable GitHub Pages

This makes your interactive widgets directly runnable from the web — anyone can click a link and use them. No download needed.

1. In your repo on GitHub, go to **Settings** → **Pages** (in the left sidebar)
2. Under **Source**, pick **Deploy from a branch**
3. Branch: `main`, folder: `/ (root)`
4. Click **Save**
5. Wait ~1 minute, then refresh. GitHub will show you the URL.

Your widgets will then be live at, for example:
- `https://YOUR-USERNAME.github.io/ai-mastery/interactive/prompt-builder.html`
- `https://YOUR-USERNAME.github.io/ai-mastery/interactive/quiz.html`

Update the links in `README.md` to point to these URLs if you want one-click access for visitors.

---

## After publishing

A few small things that make a course repo feel polished:

### Add topics
On the repo page, click the ⚙️ next to "About" (top right). Add topics like:
`ai`, `ai-learning`, `prompt-engineering`, `claude`, `gpt`, `interactive-course`, `mermaid`, `tutorial`

These help people find your repo via GitHub search.

### Pin it on your profile
Go to your GitHub profile, click "Customize your pins," select `ai-mastery`. Now it shows up first when visitors land on your profile.

### Share it
- Post the link on LinkedIn, Twitter/X, Bluesky, or your community of choice
- Submit to [Awesome AI Learning](https://github.com/youssefHosni/Awesome-AI-Data-GitHub-Repos) lists
- Tell people who'd benefit

---

## Updating the repo later

Once it's published, updating is easy.

**Via web:** click any file, click the pencil ✏️, edit, scroll down, commit.

**Via terminal:**
```bash
# Make your changes
git add .
git commit -m "Describe what changed"
git push
```

---

## What if something doesn't render right?

- **Mermaid diagrams not showing?** They should — GitHub renders them natively. If you see raw code, the issue is usually a syntax error in the diagram. Try pasting it into [mermaid.live](https://mermaid.live) to debug.
- **Links broken?** GitHub is case-sensitive. `README.md` ≠ `readme.md`. Double-check capitalization.
- **HTML widgets not opening directly?** If you just click them on GitHub you'll see source code. Either download the repo and open locally, OR enable GitHub Pages (above).

---

That's it. You now have a real, public, polished course on GitHub. Good luck — and don't forget to star your own repo. 😉
