# Prompting

Real talk: classic prompt engineering — spending hours on the perfect phrasing, reading blog posts about "the 7 prompt secrets" — matters a lot less than it used to. Agentic tools handle a lot of that automatically. Claude Code reads your files, asks clarifying questions, breaks tasks into steps on its own. You don't need to be a prompt whisperer to get useful work done.

But here's the thing. When things go sideways (and they will), knowing *why* a prompt failed is what gets you unstuck quickly. And if you ever write anything that runs repeatedly — a system prompt, an agent instruction, a CI review bot — you'll want to actually understand what you're writing.

So this isn't "master prompt engineering." It's the minimum useful mental model.

---

## 🎯 Context beats phrasing

The biggest mistake people make is spending time on *how* to word something when the model just doesn't have enough *information* to do the job well.

Models don't have memory between sessions. Every conversation starts cold. If you ask "refactor this to be cleaner" without pasting the code, the model's going to guess — and it'll guess based on whatever the average codebase in its training data looked like, not yours.

Paste the relevant code. Describe your stack. Say what "done" looks like. One sentence of context is usually worth more than carefully wordsmithing the ask itself.

Anthropic's own engineering team put it bluntly in their [2025 context engineering guide](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents): the central skill is "finding the smallest possible set of high-signal tokens that maximize the likelihood of the desired outcome." That's a fancy way of saying: give it what it needs, nothing more.

---

## ✅ Things that actually work

**Show examples, not just instructions**

This is the highest-leverage thing you can do. Instead of explaining what you want, show it.

```
Convert these to snake_case:
- getUserById → get_user_by_id
- fetchAllRecords → fetch_all_records
- updateUserProfile → ?
```

That works better than "convert camelCase to snake_case" every time. The model picks up on the pattern instantly. Two or three examples is usually enough.

**Say what you don't want**

Negative constraints are weirdly underused. "Refactor this function" leaves everything open. "Refactor this function — don't change the public interface, don't add new dependencies" actually tells the model what success looks like.

**Ask it to think before answering**

For anything involving logic or multiple steps, add something like "think through this step by step before giving me the answer." It sounds a little silly but it genuinely helps — the model reasons better when it's not just generating an answer token by token from the start. There's a reason this became a standard pattern.

**Role/perspective**

Telling the model who it should be changes the output noticeably. "You're a senior backend engineer doing a code review — be direct" gets you different output than "review this code." Not magic, but it works.

**Break complex things up**

If you're asking for something with multiple distinct steps, chain it. Either in one message ("first X, then Y, then Z") or across messages where you can course-correct between steps. The second approach is often better because you catch misunderstandings earlier.

**Use XML tags to structure your prompt**

This one's a bit beyond "just write text" but worth knowing, especially when prompts get longer. Models — Claude in particular — respond well to XML-style tags for separating distinct parts of a prompt:

```
<context>
  We're using a NestJS monorepo, Postgres, Prisma ORM.
</context>

<task>
  Refactor the UserService to use the repository pattern.
</task>

<constraints>
  - Don't change the controller layer
  - Keep existing method signatures
</constraints>
```

It's not magic syntax — the model just finds it easier to separate "background info" from "what I actually want." Useful when you're building reusable prompts or system prompts via the API, less necessary for casual back-and-forth. Speaking of the API — if you're calling models directly, parameters like `temperature`, `max_tokens`, and the `system` field are part of your prompt too. Lowering temperature for deterministic tasks (code generation, extraction) and using the system field to set persistent context are things that prose alone can't do.

---

## 🔧 When the output is bad

Don't just resend the same prompt. That's rarely the fix. Usually the model either misunderstood the problem, made a reasonable guess that wasn't right for your context, or got lost in a long conversation.

Things that actually help:

- Correct it inline — "that's close but I want X instead of Y" works better than starting over
- Ask what it understood — "what do you think I'm asking for?" surfaces misunderstandings fast
- Start a new conversation — long threads accumulate confusion in ways that are hard to undo. Andrej Karpathy made this point in his [Feb 2025 talk](https://www.youtube.com/watch?v=EWvNQjAaOHw): switch tasks, start fresh. Don't drag a confused context along
- Simplify the ask — if it keeps getting it wrong, you're probably asking for too much at once

One more thing from Karpathy's talk worth repeating: model choice matters more than prompt tricks. If you're fighting a model to get basic things right, you might just be on the wrong model. Upgrade before you spend an hour optimizing a prompt.

---

## 🤖 In agentic tools, prompting shifts

In Claude Code, Cursor, or anything that acts on your behalf — the game changes. You're not crafting a perfect one-shot message. You're:

- Scoping a task clearly enough that it knows when to stop
- Cutting it off and redirecting when it goes sideways early
- Writing the persistent instructions (CLAUDE.md, .cursorrules) that shape *every* interaction

That last one is where classic prompt thinking still matters. Your CLAUDE.md is basically a system prompt. Get it right and you stop repeating yourself constantly. See [Context Management](context-management.md) for more on that.

---

## 📖 Terminology you'll run into

These come up in articles, docs, and team conversations. Worth knowing what they mean even if you don't think about them day-to-day:

- **Zero-shot** — just ask, no examples
- **Few-shot** — give 2–3 examples before the real question
- **Chain-of-thought (CoT)** — asking the model to reason step by step before answering
- **System prompt** — the background instruction that runs before the conversation. What's in CLAUDE.md, for example
- **Context window** — the total amount of text (your messages + its replies + any files) the model can "see" at once. Once you're past it, older stuff falls out

---

## 🧰 Tools worth knowing

If you're writing prompts that get reused — agent instructions, CI bots, review automation — these help:

- **Anthropic Console / OpenAI Playground** — test prompts against real models, compare outputs side by side. Use this before committing a system prompt to production
- **PromptPerfect** — paste a prompt, get a polished version. Useful for a quick gut-check
- **LangChain Hub** — community prompt templates. Good for seeing how others structure common tasks
- **The model itself** — ask it "how would you rewrite this prompt to get better results?" Surprisingly effective

For one-off work in Claude Code or Cursor, none of this is necessary. For anything running repeatedly, the investment is worth it.

---

## 📚 Further reading

Good starting points if you want to go deeper — all from 2025:

- [How I Use LLMs — Andrej Karpathy](https://www.youtube.com/watch?v=EWvNQjAaOHw) (Feb 2025, ~2h) — practical daily workflow from someone who actually builds with these things. More useful than most written guides.
- [Effective Context Engineering for AI Agents — Anthropic Engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) — reframes the whole problem away from "prompt craft" toward context curation. Directly relevant for agents.
- [Building Effective Agents — Anthropic](https://www.anthropic.com/research/building-effective-agents) — if you're building anything agentic, read this before reaching for a framework.
- [Claude Prompt Engineering Best Practices — Anthropic Docs](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/claude-4-best-practices) — the official reference. Dry but accurate.
- [GPT-4.1 Prompting Guide — OpenAI Cookbook](https://cookbook.openai.com/examples/gpt4-1_prompting_guide) — model-specific but the agentic patterns section is worth reading regardless of which model you're using.
