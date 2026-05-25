# Anti-Patterns

These are the habits that make AI-assisted development worse, not better. Some of them are obvious in hindsight. Most of them feel fine, even productive, until they quietly cause problems.

---

## 🚨 Merging code you didn't read

The most common one, and the one with the highest blast radius.

AI-generated code looks confident. It's formatted correctly, it compiles, the variable names make sense. That presentation tricks your brain into skipping the review. But models hallucinate APIs that don't exist, miss edge cases that were obvious from context you didn't paste, and occasionally write security issues that pass a casual glance. The classic one: generated SQL that works perfectly in the happy path and is trivially injectable if you actually look at it.

You're still the one who hits merge. Read it like you'd read a PR from a junior dev you don't know well yet — because that's roughly what it is. "The AI wrote it" is not a substitute for review.

---

## 🔄 Looping on bad output without stopping to think

You ask for something, it's wrong, you say "that's not right, try again." Still wrong. You rephrase. Still wrong. Twenty minutes later you're deep in a conversation that's produced nothing usable.

This one's easy to fall into because *it almost works* — sometimes the third attempt does come out right, and that reinforces the loop. But after two failed attempts, the better move is to stop and ask: did the model understand what I was asking? Is the problem too big to tackle in one go? Is this conversation too long and too muddled to be useful anymore?

The answers are usually: no, yes, and yes. Start fresh with a smaller, clearer ask.

---

## 🗑️ Dumping your entire codebase as context

More context doesn't automatically mean better answers. Paste ten files when two are relevant and the model has to figure out which parts matter — it doesn't always get that right. You'll get answers that are technically consistent with everything you pasted but miss the actual point.

Focused context works better: the specific file, the specific function, the schema for the table. If you're not sure what's relevant, describe the problem in words first. That usually makes it obvious what to actually include.

---

## 🖼️ Expecting AI to just "get" your frontend

This one catches people off guard. You ask an agent to build a component, it writes reasonable-looking React, you run it, and something's just... off. The layout breaks at a certain viewport. The hover state doesn't work. The spacing is wrong. The agent has no idea, because **it can't see the browser**.

The agent lives in files and terminals. It can write the code, but it has no feedback loop on what the UI actually looks like or how it behaves interactively. It doesn't know that your button is hidden behind another element, that the animation stutters on Safari, or that the font renders differently on Windows.

This isn't a prompt problem — it's a fundamental mismatch between what the agent can observe and what frontend work actually requires.

**MCP helps partially.** With [Playwright MCP](https://modelcontextprotocol.io/servers) connected, the agent can open a real browser, click things, take screenshots, and check whether interactions work. It closes the feedback loop on functional behavior — "does this button submit the form?" becomes something it can actually verify. Visual and aesthetic judgment is still weak though. The agent can tell you the button is clickable; it can't tell you the button looks bad.

In practice: use AI heavily for logic, state management, API integration — the parts that live in code. For the visual and interactive layer, stay in the loop yourself. Let the agent write the first pass, then take over for the parts where you need eyes.

---

## 🎯 Using AI as a source of truth

Models are bad at being authoritative on:

- Current library versions and recent API changes (ask about a framework version that released 6 months ago and you'll often get plausible-but-wrong info)
- Whether a specific package is maintained or has known vulnerabilities
- Legal or compliance specifics
- Anything that changed after the training cutoff

The frustrating part is they answer confidently regardless. The wrong answer and the right answer come out in the same tone. So if you're making a decision that actually matters — which version to pin, whether a dependency is safe, what a regulation actually says — verify it somewhere authoritative before acting on what the model told you.

Use it to reason, explain, and generate. Verify facts elsewhere.

---

## 🕹️ Letting an agent run too long unsupervised

Agentic tools can do a lot autonomously. That's the point. But there's a failure mode where you hand off a big task, go make coffee, and come back to find the agent made a bunch of decisions you didn't agree to — refactored things you didn't ask to refactor, made architectural choices you would've pushed back on, or just went confidently in the wrong direction for 15 minutes.

The bigger the task, the more important it is to define checkpoints upfront. "Implement the auth module" is a lot of surface area to review after the fact. "Start with the session store, stop there and show me" keeps you in control without killing the productivity gain.

As you work with a specific tool more, you get a feel for where it can go solo and where it needs a leash. Start tighter than you think you need to.

---

## 🏗️ Offloading architectural decisions

AI is good at implementing things. It's less reliable for decisions about *what* to build and *how* it fits together — especially when those decisions depend on your specific team, codebase history, and constraints the model has no visibility into.

"What's the best architecture for this?" will get you a reasonable generic answer. It won't know that your team has tried event sourcing before and it went badly, that your monolith has specific seams that make a particular split natural, or that adding another service means another on-call rotation nobody has capacity for.

Use it as a sounding board. Bring your own context. Push back when the suggestion doesn't fit — the model will update, it won't sulk.

---

## 🪄 Not questioning suspiciously clean output

If you ask about something genuinely complex and the answer comes back neat and tidy and complete, be a little skeptical. Either the problem is simpler than you thought (definitely possible), or the model glossed over something hard.

Ask it to walk through the reasoning. Look for the part where it hand-waves. Hard problems leave rough edges — if the output has none, either you got lucky or something got skipped.

---

## 📉 Skill atrophy

This one moves slowly and is easy to miss until it isn't.

If you stop reading the code you merge, stop working through hard problems manually, and stop understanding *why* things work — you gradually lose the ability to catch when the AI is wrong. Which means you lose the thing that makes AI-assisted development safe.

The developers who get the most out of AI aren't the ones who outsource the most thinking. They're the ones who still know what they're doing and use AI to do it faster. Keep building the underlying knowledge. The occasional hard problem you work through yourself isn't wasted time — it's what keeps the rest of it from falling apart.
