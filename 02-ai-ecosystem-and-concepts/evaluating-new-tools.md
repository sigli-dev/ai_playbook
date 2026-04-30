# Evaluating New AI Tools

New AI tools drop constantly. Some of them are genuinely useful, most of them are incremental, and a few are noise dressed up with a good landing page. The problem is they all look similar from the outside — chat UI, code generation, "10x your productivity" in the headline.

This is a rough framework for cutting through that.

---

## First: what category is it?

Before anything else, figure out what tier of tool you're actually looking at. An autocomplete plugin (Tier 2), a full agentic coding tool (Tier 3), and a reasoning model API (Tier 4) have almost nothing in common operationally — different risk profiles, different workflows, different things that can go wrong.

The [classification appendix](../appendix/classification-of-ai-tools.md) covers this in detail. If you're not sure where something fits, start there.

---

## Questions worth asking before you invest time

**What does it actually do that you can't do already?**
Not in marketing terms — in concrete workflow terms. What specific task gets meaningfully faster or better? If you can't answer this clearly after 10 minutes with the tool, that's a signal.

**Where does your code go?**
Does it send data to an external server? Which one? Is there a self-hosted option? For client work with NDAs or sensitive codebases, this might be a hard blocker before anything else matters. Check the privacy docs, not just the marketing page. See [data boundaries](../03-security-and-data-privacy/data-boundaries-and-transmission.md) for what to look out for.

**Which underlying model is it using?**
A lot of tools are wrappers around GPT-5, Claude, or Gemini with a UI on top. That's fine, but it's useful to know — because the model quality is the ceiling of what the tool can do, and if you're already using the underlying model elsewhere, the question becomes what the wrapper is actually adding.

**What's the cost model?**
Per seat? Usage-based? Free with a cap? Tools with usage-based pricing can get expensive fast on agentic tasks that make many API calls. Run a realistic workload estimate before committing a team to something.

**How mature is it?**
Is this a v0.1 from a two-person startup, or something that's been in production for a year? Early tools change rapidly — workflows you build around them break, features disappear, pricing shifts. That's not necessarily a reason to avoid them, but it's a reason to not build deep dependencies early.

---

## The short evaluation loop

Don't read reviews, read the tool. Give it a real task from your actual work — not a toy example — and see what happens. A 30-minute trial on a genuine problem tells you more than an hour of research.

A few things to specifically probe:

- **The failure cases.** What happens when it gets something wrong? Does it hallucinate confidently or flag uncertainty? How does it handle context it doesn't have?
- **The workflow fit.** Does it slot into how you actually work, or does it require changing how you work to use it? The latter isn't always bad, but it's a higher adoption cost.
- **The ceiling.** Push it on a task that's genuinely hard. Most tools shine on easy demos. The interesting question is where they break.

---

## Comparing tools against each other

When you're choosing between two tools that do similar things, these are the dimensions that usually matter most in practice:

| Dimension | What to look at |
|---|---|
| **Model quality** | Which model underneath? How does it perform on *your* tasks specifically? |
| **Context window** | How much code/conversation can it hold? Matters a lot for large codebases |
| **IDE integration** | Native extension vs. browser vs. standalone app — friction adds up |
| **Privacy / data handling** | Where does code go, can it be opted out, enterprise options? |
| **Agentic capability** | Can it take multi-step actions or is it chat-only? |
| **Cost** | Per seat vs. usage-based, and what does realistic usage actually cost? |
| **Stability** | How often does it break, change APIs, or shift pricing? |

Don't weight these equally — the right tradeoffs depend on what you're using it for. A browser-based chat tool for quick questions has a completely different priority stack than a coding agent you're running on a client project.

---

## Common traps

**Evaluating on demo tasks.** Tools are optimized to look good on simple, self-contained examples. Test with real work.

**Trusting benchmarks.** MMLU scores and HumanEval results tell you something about model capability, but they don't tell you how a tool performs on your specific codebase, in your specific workflow. Take benchmarks as a starting point, not a conclusion.

**Adopting because it's new.** Novelty isn't a reason. "We should try this" is a reasonable instinct; make sure you can articulate what you're hoping to learn from the trial.

**Buying before you've validated the use case.** Especially for team licenses — run a real trial with the people who'll actually use it before committing. What works for one developer's workflow doesn't always generalize.

**Assuming the best tool today is the best tool in six months.** This space moves fast. A tool that's clearly ahead right now might be matched or beaten within a quarter. Don't over-invest in integrations or workflows that create lock-in unless the tool has earned that trust.

---

## When to wait vs. when to adopt

A rough heuristic:

**Adopt now** if: it solves a concrete pain you have today, data handling is acceptable, and the cost is justified by a realistic productivity estimate.

**Wait** if: it's promising but immature, the use case is speculative, or you'd be building workflow dependencies on something that's still changing rapidly.

**Skip** if: the core capability is already covered by something you're using, or the data handling doesn't meet your client requirements.

Most tools that matter eventually reach a stability point where adopting them is lower risk. There's rarely a first-mover advantage significant enough to justify adopting something unstable for production work.

---

## Keeping up without drowning in noise

The release cadence of new AI tools is genuinely relentless. A few things that help:

- Follow a small number of practitioners you trust rather than every product announcement (Simon Willison's blog is good for this — he covers new tools with actual hands-on notes)
- When a colleague recommends something, ask specifically what task it helped with — concrete use cases matter more than general enthusiasm
- Check back on tools you dismissed 3-6 months later — the gap between "interesting prototype" and "actually useful" is often shorter than expected

You don't need to evaluate everything. You need to know enough to recognize when something is worth a closer look.
