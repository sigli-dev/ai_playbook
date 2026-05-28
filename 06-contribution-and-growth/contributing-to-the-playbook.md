# Contributing to the Playbook

This guide covers how to propose changes to the main playbook content — sections, structure, and reference material. For sharing a personal experience with AI, see [Sharing Cases & Stories](sharing-cases-and-stories.md).

## What You Can Contribute

- Fix an error or outdated information
- Expand a stub section with real content
- Add a missing topic that belongs in an existing section
- Improve clarity or examples in existing content

If you are unsure whether a change fits, open a discussion before writing.

## The Process

**1. Identify what you want to change**

Note the file, the section, and what you want to add or fix. If it is a larger change (new section, significant restructure), discuss it with the team first.

**2. Create a branch**

```bash
git checkout main
git pull
git checkout -b content/<section>-<what>
```

Example: `content/05-prompting-add-chain-of-thought`

**3. Make your edits**

Edit the relevant file directly. If you are expanding a stub, replace the `*To be written.*` placeholder entirely — do not leave it alongside new content.

**4. Open a pull request**

```bash
git add <edited-file>
git commit -m "Content: <short description of what changed>"
git push -u origin content/<section>-<what>
```

Open a pull request targeting `main`. In the description, state what you changed and why — one or two sentences is enough. Any team member can approve.

## Writing Guidelines

- Match the tone of the surrounding content — direct, no filler
- Prefer concrete examples over abstract explanation
- Do not introduce new sections without prior discussion
- Stubs are acceptable when the scope of a topic is still unclear
