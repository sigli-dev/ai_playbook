# Context Management

If prompting is "how do I say it," context management is "what does the model actually see when I hit enter." That's a bigger deal than it sounds.

Every interaction with an AI tool — a one-shot question in Claude.ai, a Claude Code session, a Cursor tab — ultimately turns into a single input to the model: a window full of tokens. Your prompt is in there, yes. But so is the system prompt, your CLAUDE.md, the files the agent opened, the output of every tool call it ran, the whole conversation so far, and anything it decided to retrieve on its own. The model doesn't see "your question." It sees a giant pile of tokens, and you control less of that pile than you think.

Managing that pile — what goes in, what comes out, and when to reset — is the daily job. It used to be a small part of working with these tools. With agents, it's most of the job.

---

## Context engineering, context management — same thing?

Related, not identical. The terminology settled in June 2025, when Shopify's Tobi Lütke tweeted that "context engineering" described the core skill better than "prompt engineering," and Andrej Karpathy immediately amplified it, calling it "the delicate art and science of filling the context window with just the right information for the next step." LangChain's Harrison Chase offered a working definition around the same time: "building dynamic systems to provide the right information and tools in the right format such that the LLM can plausibly accomplish the task."

The practical split:

- **Context engineering** is the systems-level discipline — designing what goes into the window across an agent's whole run. If you're building agents, tuning a CLAUDE.md, writing a retrieval layer, or deciding when to auto-summarize, you're doing context engineering.
- **Context management** is the day-to-day developer practice — picking what files to reference, clearing a long conversation, noticing when the model's getting distracted, starting fresh when things get weird.

Most of this chapter is the day-to-day view. But they're the same skill at different scales.

---

## Why it got harder

Three things shifted in 2024–2025.

**Agentic tools run loops.** Claude Code or Cursor doesn't send one message to the model. It runs 20, 50, 100+ steps, each one appending tool output to the window. Your typed instruction is a small fraction of what the model sees by step 30. The rest is exploration noise, file dumps, stack traces, and the model's own previous attempts.

**Long contexts aren't free.** Anthropic and Google shipped 200K–1M token windows, which created the fantasy that you could stuff anything in. Chroma's [July 2025 "Context Rot" study](https://www.trychroma.com/research/context-rot) tested 18 frontier models and found performance degrades at *every* length increment — not just near the limit. The older "Lost in the Middle" finding (Liu et al., 2023) extends: models attend well to the beginning and end of context, and the middle gets fuzzy. A 2025 follow-up showed length alone degrades performance 13–85%, even when the "filler" is whitespace.

**Multi-agent work introduces isolation problems.** Subagents have their own windows. What you pass between them — and in what shape — determines whether the system works or drifts.

The net effect: the winning skill isn't writing a better prompt. It's keeping the window clean across a long, messy run.

---

## How context fails

Drew Breunig's [June 2025 post "How Long Contexts Fail"](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html) gives the cleanest taxonomy. Worth memorizing the names because you'll see them happen:

- **Context rot** — performance slowly degrading as the window fills. Not a cliff, a slope. (Chroma, 2025.)
- **Context poisoning** — a hallucination or wrong fact gets into context early and keeps getting referenced. In one Gemini 2.5 agent run, a poisoned "goals" section caused the agent to chase impossible objectives for an extended chain of steps.
- **Context distraction** — the window gets so big the model over-attends to it and neglects its training. Observed around 100K+ tokens in agent runs, where agents start repeating past actions instead of planning new ones.
- **Context confusion** — too many tools or options in context, model picks the wrong one. A quantized Llama 3.1 8B failed with 46 tools available but succeeded with 19. The window had room; the model didn't.
- **Context clash** — early wrong answers stay visible and bias later reasoning. A Microsoft/Salesforce study measured a 39% average drop in multi-turn conversations from this alone.

Everyone doing real agent work hits these. Naming them is the first step to fixing them.

---

## What actually works

**CLAUDE.md / .cursorrules / AGENTS.md — do it, keep it short.**

These are effectively persistent system prompts. Every session, every time. Worth getting right.

What to put in them: the stack, the conventions your codebase *actually* follows (not the ones you aspire to), where tests live, what commands run, known pitfalls. What to leave out: generic advice ("write clean code," "follow DRY"), things the model already knows. Birgitta Bockeler's [Feb 2026 piece on Martin Fowler's site](https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html) puts it well: "every line should earn its place by solving a real problem you've encountered."

Copying someone else's CLAUDE.md without editing is a classic mistake. You end up with contradictory instructions and no idea why the model's behaving oddly.

**Start new conversations. Often.**

Karpathy's advice from his [Feb 2025 talk](https://www.youtube.com/watch?v=EWvNQjAaOHw) is still the single highest-leverage practice: switch tasks, start fresh, don't drag confused context along. If your conversation is 40 messages deep and the model's making the same mistake three times, don't debug the thread. Start over with a cleaner setup.

This feels wasteful — all that context, gone — but it's almost always the fastest fix. You were paying attention the whole time. You can set it up again in 30 seconds with better framing.

**Use `/compact` and `/clear` deliberately, not reactively.**

Claude Code auto-compacts near 95% fill. That's the floor, not the goal. HumanLayer's Dex Horthy recommends keeping window utilization around 40–60% for best output quality — not because you can't fill it, but because output degrades as you do. Compact before you hit the wall. Clear when you're done with a subtask.

**Delegate exploration to subagents.**

When you tell Claude Code to "find all the places X is used," the default is a bunch of grep/glob/read calls that dump their output straight into your main window. That's pure noise for your actual task.

Spawn a subagent for exploration. It runs in its own context, does the messy searching, and returns a clean summary. Your primary context stays focused. Anthropic's [effective harnesses post](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) shows this pattern paying off on long runs — at the cost of more total tokens (up to 15x for heavy multi-agent work, which is fine when it buys you a task completing correctly instead of drifting).

**Reference specific files and lines, not whole directories.**

"Look at the codebase" pulls in everything. "Look at `services/auth/validator.ts:45–120`" pulls in the 75 lines you actually care about. The second one works better. Every time.

**Keep a working scratchpad for long tasks.**

Long-running agent tasks benefit from a plain-text file the agent updates as it goes — `todo.md`, `progress.md`, whatever. The Manus team's [July 2025 post](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) explains why: continuously rewriting the task list into recent context pushes objectives into the recency window the model actually attends to. It's a counter-move against lost-in-the-middle.

**Parallel work in git worktrees.**

For bigger tasks where you'd otherwise be juggling agents, separate worktrees give each agent focused context over only the files it owns. Tools like Conductor automate this. You avoid the context-mixing that happens when one agent can see everything.

**Compress reversibly, not destructively.**

When you do summarize, preserve the references you can re-expand later — file paths, URLs, symbol names. Manus's rule: keep the pointer, drop the content. If the agent needs to look again, it can. If you threw the pointer away too, it can't.

---

## Pitfalls

The ones that actually catch people:

**Treating the window as free real estate.** 200K is the ceiling, not the working zone. Stuff everything in and the model gets worse at your actual task, even though it "can see" all your content.

**Leaving wrong answers in context.** If the model takes a bad first attempt at a problem, clearing that attempt matters more than correcting it. The wrong attempt keeps influencing subsequent reasoning. This is the "context clash" effect — measurable, not theoretical.

**Removing tools mid-conversation to "clean up."** That invalidates the KV-cache from that point forward and forces expensive recomputation. If a tool shouldn't be used, mask it; don't delete it. (Mostly matters when you're building on the API, not chatting.)

**Putting high-change data at the top of system prompts.** A timestamp with second precision at the start of your CLAUDE.md kills cache hits on every message. Anything that changes frequently belongs later in the prompt, not first.

**Confusing context length with context quality.** A 50-turn conversation isn't "more context." It's more noise. An agent that explored extensively to reach a conclusion isn't better-informed — it's carrying more residue. Length degrades performance independent of relevance (Du et al., 2025).

**Generic rules in CLAUDE.md.** "Write tests" or "follow SOLID" do nothing. The instruction has to be specific enough that a competent engineer who'd never seen this codebase could apply it. Anything less just wastes tokens and trains no behavior.

**Skipping the review step.** Horthy puts it bluntly: review the research and the plan, not just the code. A bad line in a plan can produce hundreds of bad lines of code. The cheapest place to correct drift is before the model writes anything.

---

## Mental model to walk away with

Think of the context window like RAM: fixed size, fills up fast, contents determine behavior. Your job isn't to fill it. Your job is to keep what's relevant near the top and sweep out the rest.

For most casual interactions the default behavior of your tool will be fine. For anything non-trivial — agentic work, long sessions, multi-file refactors — the difference between "this worked" and "this wasted an hour" is almost always a context problem, not a prompting one.

See also: [Prompting](prompting.md) — the sister chapter. Everything here assumes you've got the prompting basics down.

---

## Further reading

All 2025 and 2026, primary sources, roughly in order of usefulness:

- [Effective Context Engineering for AI Agents — Anthropic Engineering](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (Sept 2025). The canonical reference. Covers compaction, subagents, structured notes, tool design. Read this one first.
- [Context Rot — Chroma Research](https://www.trychroma.com/research/context-rot) (July 2025). Empirical study across 18 frontier models showing performance degrades at every length increment. Put hard numbers on what practitioners already suspected.
- [How Long Contexts Fail — Drew Breunig](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html) (June 2025). The cleanest taxonomy of failure modes (poisoning, distraction, confusion, clash) with examples. Short, worth rereading.
- [Context Engineering for Agents — LangChain](https://blog.langchain.com/context-engineering-for-agents/) (July 2025). The "write / select / compress / isolate" framework. Useful shared vocabulary even if you don't use LangGraph.
- [Context Engineering for AI Agents: Lessons from Building Manus — Yichao 'Peak' Ji](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) (July 2025). Production lessons from a heavily-agentic product. KV-cache discipline, scratchpad design, the "keep errors in" principle.
- [Advanced Context Engineering for Coding Agents — Dex Horthy / HumanLayer](https://github.com/humanlayer/advanced-context-engineering-for-coding-agents/blob/main/ace-fca.md) (Aug 2025). Most coding-specific of the bunch. The research → plan → implement cycle and the 40–60% utilization target come from here.
- [Context Engineering for Coding Agents — Birgitta Bockeler / Martin Fowler](https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html) (Feb 2026). Grounded practitioner view. Good on CLAUDE.md discipline and the "illusion of control" caveat — context work improves odds, not outcomes.
- [Effective Harnesses for Long-Running Agents — Anthropic Engineering](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) (2025). How Anthropic solves multi-session context continuity. Relevant if you're building harnesses or running very long agent sessions.
