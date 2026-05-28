# Incident Response

Working with AI tools requires careful judgment. Every prompt you send, every piece of data you share — these are decisions that carry real consequences. This section is not about blame, but it is about responsibility. When something goes wrong, what matters most is that you recognize it, report it, and help fix it.

## 🤔 Think Before You Act

Most incidents are preventable. Before sending a prompt or sharing data with an AI tool, ask yourself:

- Does this contain client data, PII, or anything confidential?
- Am I about to paste credentials, API keys, or tokens?
- Is this tool approved for use with company data?
- Would I be comfortable if this prompt were reviewed by Security?

If the answer to any of these gives you pause — stop and reconsider. A few seconds of thought can prevent hours of incident response.

## 🚨 What Counts as an Incident

Any of the following should be treated as a security incident:

- **Accidental data sharing** — client data, PII, or internal code sent to an AI tool
- **Prompting with secrets** — credentials, API keys, or tokens included in a prompt
- **Use of unapproved tools** — work data processed by a tool not reviewed by the company
- **Suspicious AI output** — generated code that appears to contain real credentials, internal URLs, or data that shouldn't exist in a model's output

If you're not sure whether something qualifies — report it anyway. False alarms are always better than missed incidents.

## 🔥 What to Do

1. **Stop using the tool immediately** — do not continue the session or try to "fix" it in-place
2. **Do not delete evidence** — keep the conversation, prompt history, or screenshots intact
3. **Report to Security and/or your manager** — use the established incident reporting channel
4. **Rotate any exposed credentials** — assume compromise and generate new keys/tokens
5. **Document what happened** — a brief factual summary helps the response team act quickly

Speed matters. The faster an incident is reported, the smaller its impact.

## 🤝 No Blame — But Full Accountability

This is important and worth stating clearly:

- **No punishment for honest mistakes.** Everyone is learning how to work with these tools.
- **The focus is on mitigation, not blame.** The goal is to fix the issue and prevent recurrence.
- **Reporting is encouraged, not penalized.** A reported incident is a learning opportunity. An unreported incident is a risk.

However, this does not mean anything goes:

- **Repeated carelessness is not the same as an honest mistake.** If the same type of incident keeps happening, that signals a need for additional training or a change in process.
- **Ignoring known guidelines is not experimentation.** The playbook exists to help you — reading it and following it is part of the job.
- **Not reporting is the real problem.** Hiding an incident puts the entire team at risk and erodes the trust that makes a no-blame culture possible.

> The only bad incident is an unreported one — but the best incident is the one you prevented by thinking twice.

## Responsible Experimentation

AI tools are new to most teams. Experimentation is expected and encouraged — but responsible experimentation means:

- **Know the boundaries first.** Read the approved tools list and data handling guidelines before you start.
- **Use test data when exploring.** Never experiment with real client data or production credentials.
- **Ask when unsure.** A quick question to a colleague or Security is always better than a guess.
- **Own your actions.** If something goes wrong during experimentation, report it immediately.

Leadership commits to treating every report as a chance to improve processes — not as a reason to restrict access or single someone out. In return, every team member commits to exercising good judgment and taking the guidelines seriously.

## 📰 Why This Matters — Real-World Incidents

These are not hypothetical scenarios. Major companies have already faced serious consequences from careless AI tool usage.

### Samsung — Engineers Leaked Proprietary Code via ChatGPT (2023)

Within weeks of allowing ChatGPT usage, three separate incidents occurred at Samsung's semiconductor division. One engineer pasted proprietary source code to get help fixing a bug. Another submitted code related to defective equipment identification. A third uploaded an entire internal meeting recording to generate minutes. All inputs entered OpenAI's training data pipeline. Samsung responded by banning all generative AI tools company-wide.

**Lesson**: Every prompt you submit to an external AI tool is data you no longer control.

### Amazon — AI Output Resembled Confidential Internal Data (2023)

Amazon's legal team discovered that ChatGPT outputs were "closely resembling" existing Amazon confidential data — a strong indication that employees had been feeding proprietary information into the tool. Amazon issued a company-wide ban on sharing confidential data with ChatGPT and accelerated development of its own internal AI coding assistant.

**Lesson**: What goes into a model can come back out — potentially to your competitors.

### OpenAI / ChatGPT — Platform Bug Exposed User Data (2023)

A bug in ChatGPT's infrastructure caused users to see other users' chat history titles. More critically, 1.2% of ChatGPT Plus subscribers had their payment information (name, billing address, partial credit card data) exposed to other users. This incident contributed to Italy temporarily banning ChatGPT and eventually fining OpenAI €15 million for GDPR violations.

**Lesson**: Even the platform itself can fail. Assume anything you send to a third-party tool could be exposed.

### Arup — $25 Million Lost to Deepfake Video Call (2024)

A finance employee at engineering firm Arup received a request from what appeared to be the company's CFO. To verify, the employee joined a video call where the CFO and several senior executives appeared to confirm the transaction. Every person on the call was an AI-generated deepfake. The employee made 15 transfers totaling $25 million — none of which was recovered.

**Lesson**: AI risk extends beyond text prompts. Deepfakes can impersonate real people convincingly enough to bypass human judgment.

### Microsoft Copilot — Private Repositories Exposed Through Caching (2024–2025)

Security researchers discovered that Microsoft Copilot and Bing's caching mechanism retained and served code from over 20,000 GitHub repositories that had since been made private. This included code from Microsoft, Google, Intel, IBM, and PayPal — along with over 300 exposed API keys and tokens. Repository owners believed their data was private, but Copilot was still serving it.

**Lesson**: Making data "private" after it was public does not guarantee AI tools have forgotten it.

---

> These incidents happened at some of the most well-resourced companies in the world. The common thread is not malicious intent — it is a moment of carelessness, a reasonable-seeming shortcut, or a misunderstanding of how these tools handle data. That is exactly why thinking twice matters.

## 🔄 After an Incident

Once the immediate response is complete:

1. **Root cause analysis** — what led to the mistake? Was it a UX issue, a knowledge gap, or a process failure?
2. **Playbook update** — if the incident reveals a gap in this guide, propose an update
3. **Team communication** — share anonymized lessons learned with the broader team
4. **Prevention measures** — consider tooling guardrails, updated checklists, or training

The goal is never to make people afraid of using AI tools. The goal is to make sure everyone uses them thoughtfully.
