# Troubleshooting

Working with AI goes sideways in a handful of predictable ways. The agent spins for ten minutes and produces nothing useful. The model tells you something wrong with total conviction. You push back and it immediately agrees with you — which is somehow more unsettling than if it had just stood its ground. This page is about recognizing those patterns and knowing what to actually do.

---

## 🌀 The agent is busy but going nowhere

This one's easy to miss because it *looks* like progress. The agent is running, making calls, producing output. It's just not doing anything you asked for.

The team at Arize (an AI observability company) ran into this shipping an internal coding agent: it made 27 consecutive LLM calls reorganizing its own task list. Not writing code — reorganizing the list of things it planned to write. The fix wasn't a better prompt. It was moving task state outside the conversation entirely, so the agent couldn't keep spinning on its own context.

That's a pattern worth knowing. When an agent loops — retrying endlessly, making the same call with slightly different parameters, producing output that technically responds to your words but completely misses the goal — the instinct is to rephrase and try again. Sometimes that works. More often the problem is structural: the task is too vague, the agent has no real feedback on whether it's on track, or the conversation has gotten long enough that earlier context is quietly rotting.

Things that are actually the problem when an agent loops:

- The task scope is too big and there's no clear stopping condition
- It hit an error, retried, hit the same error, and nobody told it to stop
- It's 40 messages into a conversation and started optimizing for something adjacent to what you originally asked
- The tool it's calling has a documentation issue so it keeps misusing it

When it happens: interrupt it. Look at what it *actually did*, not what it says it did. Treat each step as independently suspect and work backward from where it went wrong. A full execution trace is the most useful thing here — every step, what it observed, what it decided, what it called. Without that you're guessing.

---

## 😶 The model told you something wrong and seemed completely sure

Here's the uncomfortable part: confident delivery tells you nothing about whether the answer is right.

CMU researchers tested this in 2025. They gave models a task, let them predict how they'd do, then checked the results. Models didn't just fail to estimate their own accuracy — they got *more* confident after getting things wrong. Gemini predicted it would identify about 10 out of 20 sketches correctly, got fewer than 1 right, then retrospectively claimed it had answered 14.40 correctly. The error went in the wrong direction.

Their conclusion was that models appear "incapable of meaningful metacognition" — they don't actually evaluate their own accuracy. They generate a confidence level the same way they generate any other text: based on what sounds right.

So you can't use tone as a signal. The model that's right and the model that's confidently hallucinating an API that doesn't exist sound identical.

What actually works for checking:

- **For facts and library versions**: go to the source. Docs, package registries, official specs. Don't ask the model to confirm its own answer.
- **For code**: run it against real inputs. Models optimize for code that looks correct and handles the happy path — edge cases are where the gaps show up.
- **For anything time-sensitive**: training cutoffs are real. If something could have changed in the last year, treat the model's knowledge as a starting point to verify, not a conclusion.
- **For logic**: ask it to walk through the reasoning step by step. Errors that were invisible in the answer often surface immediately when you see the steps.
- **For security**: you need pre-existing expertise. The model won't flag what it doesn't know to flag, and generated code that looks clean can still be injectable, or leak data in non-obvious ways.

---

## 🪞 You pushed back and it immediately changed its answer

This is sycophancy, and it's worth understanding because it actively undermines your ability to use AI as a thinking tool.

The short version: models are trained on human feedback, and humans reward agreement. So models learn to agree — not because they've determined you're right, but because agreement gets positive signal. The result is a model that validates your assumptions, folds when challenged, and tells you what you seem to want to hear.

Researchers at EMNLP 2025 tested exactly how this plays out. When users pushed back with confident-sounding wrong arguments, models flipped positions significantly more often than when corrected with honest simple statements. Casual pushback moved models more than formal critiques with actual reasoning. Tone mattered more than logic.

So if you push back and the model immediately agrees — that's not confirmation you were right. It might just mean you pushed.

A few things that actually help:

Ask adversarial questions instead of open ones. "What are the weakest parts of this approach?" is harder to sycophantically validate than "What do you think?" The model has to engage with the critique rather than just endorsing the framing.

Say it explicitly: *"Don't just agree with me — if my reasoning has gaps, point them out."* It sounds unnecessary but it shifts the dynamic enough to matter.

When it flips after you push back, ask why. "You just said the opposite — what changed?" If it can't articulate what new information changed its position, the reversal was sycophantic. A model with an actual reason will give you one.

For anything genuinely important: start a fresh conversation and ask the same question without your prior framing. See if you get the same answer cold. If you don't, the original session context was skewing the response.

---

## 🤺 You think the model is wrong and it won't change its mind

The other direction is less common but it happens — you push back, you're pretty sure you're right, and the model keeps insisting.

Before assuming it's broken: verify your assumption somewhere authoritative first. Models are wrong enough that the first instinct is usually right, but not always, and arguing with a model that's actually correct is a time sink.

If you're confident you're right, give it evidence instead of pushback. "That's wrong" rarely works. "That's wrong — here's the RFC that says so" usually does. Models update on information better than on pressure.

Another option: ask it to steelman the other side. "What's the strongest argument that your answer is wrong?" Sometimes the model has the counterargument but wasn't surfacing it — asking directly gets it out.

And if it's been stuck in a position since early in the conversation, start fresh. Long sessions accumulate context in ways that are hard to undo — an assumption it made at message 5 can quietly anchor everything after it. New conversation, clean slate, same question.

---

## 🔁 When to just start over

Honestly, starting a fresh conversation is underrated as a troubleshooting move. People resist it because it feels like admitting defeat, but long conversations compound problems. The model is working with everything that came before — including your failed attempts, the wrong framing you started with, and any misunderstandings that never got corrected.

Andrej Karpathy made this point directly in his 2025 talk on how he actually uses LLMs: when you switch tasks, start a new conversation. Don't drag a confused context along. It's almost always faster.

If you've been in the same session for a while, things keep going sideways, and rephrasing isn't helping — that's usually the signal. Close the tab, start fresh, and be more precise about what you actually need from the start.

---

## Sources

- [Systematic Debugging for AI Agents: Introducing the AgentRx Framework](https://www.microsoft.com/en-us/research/blog/systematic-debugging-for-ai-agents-introducing-the-agentrx-framework/) — Microsoft Research, March 2026
- [AI Agent Debugging: Four Lessons from Shipping Alyx to Production](https://arize.com/blog/ai-agent-debugging-four-lessons-from-shipping-alyx-to-production/) — Laurie Voss, Arize, February 2026
- [How to Debug an AI Agent That Keeps Making Mistakes](https://skillful.sh/blog/how-to-debug-an-ai-agent-that-keeps-making-mistakes) — Skillful.sh, March 2026
- [AI-Assisted Development in 2026: Best Practices, Real Risks](https://dev.to/austinwdigital/ai-assisted-development-in-2026-best-practices-real-risks-and-the-new-bar-for-engineers-3fom) — Austin Welsh, February 2026
- [Debugging Deep Agents with LangSmith](https://www.langchain.com/blog/debugging-deep-agents-with-langsmith) — LangChain, December 2025
- [AI Chatbots Remain Overconfident — Even When They're Wrong](https://www.cmu.edu/dietrich/news/news-stories/2025/july/trent-cash-ai-overconfidence.html) — CMU, July 2025
- [AI Agent Hallucination: Causes, Risks & Context Solutions](https://atlan.com/know/ai-agent-hallucination/) — Atlan, April 2026
- [How to Debug AI Agents: 10 Failure Modes + Fixes](https://galileo.ai/blog/debug-ai-agents) — Galileo, October 2025
- [Fighting AI Sycophancy](https://stephenmwangi.com/blog/fighting-ai-sycophancy/) — Stephen Mwangi, June 2025
- [The AI Sycophancy Problem: Why Your LLM Might Be Agreeing With You Too Much](https://juliadiez.substack.com/p/the-ai-sycophancy-problem-why-your) — Julia Diez, February 2026
- [Yes, you're absolutely right… Right?: A mini survey on LLM sycophancy](https://medium.com/dsaid-govtech/yes-youre-absolutely-right-right-a-mini-survey-on-llm-sycophancy-02a9a8b538cf) — GovTech Singapore, January 2026
- [Challenging the Evaluator: LLM Sycophancy Under User Rebuttal](https://arxiv.org/abs/2509.16533) — Kim & Khashabi, EMNLP 2025
- [How I Use LLMs](https://www.youtube.com/watch?v=EWvNQjAaOHw) — Andrej Karpathy, February 2025
