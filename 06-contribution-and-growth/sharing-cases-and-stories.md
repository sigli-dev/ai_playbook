# Sharing Cases & Stories

The [Cases & Stories](../05-working-with-ai/cases-and-stories/README.md) section is where developers document real AI usage experiences. Adding your own case follows a standard contribution flow.

## Step 1 — Create a branch

Create a new branch from `main` for your case. Use a short descriptive name.

```bash
git checkout main
git pull
git checkout -b case/<short-description>
```

Example: `case/claude-code-refactor-legacy-module`

## Step 2 — Write your case

Copy the template and fill it in:

```bash
cp playbook/05-working-with-ai/cases-and-stories/_template.md \
   playbook/05-working-with-ai/cases-and-stories/<short-description>.md
```

Name the file after what the case is about — the problem, the tool, or the outcome. Keep it lowercase with hyphens.

Examples:
- `legacy-module-refactor.md`
- `claude-code-test-generation.md`
- `context-window-overflow-debugging.md`

Open the file and fill in each section:

- **Author & Date** — your name and the month it happened
- **Summary** — one sentence that captures the story
- **The Problem** — what situation triggered this, and why it was worth solving with AI
- **Tools & Solution** — what tools you used and how you approached it
- **Output** — what changed or improved as a result

No minimum length. Concrete and honest beats polished and vague.

## Step 3 — Commit and open a pull request

Stage your file, commit, and push:

```bash
git add playbook/05-working-with-ai/cases-and-stories/<your-file>.md
git commit -m "Add case: <short description>"
git push -u origin case/<short-description>
```

Then open a pull request targeting `main`. Set the title to match your commit message. No formal review process — any team member can approve.
