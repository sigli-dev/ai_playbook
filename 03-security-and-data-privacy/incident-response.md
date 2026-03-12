# Incident Response

Mistakes happen. What matters is how quickly they are identified, reported, and resolved. This section exists to make reporting easy and safe — not to assign blame.

## What Counts as an Incident

Any of the following should be treated as a security incident:

- **Accidental data sharing** — client data, PII, or internal code sent to an AI tool
- **Prompting with secrets** — credentials, API keys, or tokens included in a prompt
- **Use of unapproved tools** — work data processed by a tool not reviewed by the company
- **Suspicious AI output** — generated code that appears to contain real credentials, internal URLs, or data that shouldn't exist in a model's output

If you're not sure whether something qualifies — report it anyway. False alarms are always better than missed incidents.

## What to Do

1. **Stop using the tool immediately** — do not continue the session or try to "fix" it in-place
2. **Do not delete evidence** — keep the conversation, prompt history, or screenshots intact
3. **Report to Security and/or your manager** — use the established incident reporting channel
4. **Rotate any exposed credentials** — assume compromise and generate new keys/tokens
5. **Document what happened** — a brief factual summary helps the response team act quickly

## What Will Not Happen

This is important and worth stating clearly:

- **No punishment for honest mistakes.** Everyone is learning how to work with these tools.
- **The focus is on mitigation, not blame.** The goal is to fix the issue and prevent recurrence.
- **Reporting is encouraged, not penalized.** A reported incident is a learning opportunity. An unreported incident is a risk.

> The only bad incident is an unreported one.

## Psychological Safety

AI tools are new to most teams. Developers are experimenting, learning boundaries, and occasionally making errors. This is expected and acceptable.

What we ask:

- Be honest about what happened
- Act quickly to contain the impact
- Share lessons learned so others benefit

Leadership commits to treating every report as a chance to improve processes — not as a reason to restrict access or single someone out.

## After an Incident

Once the immediate response is complete:

1. **Root cause analysis** — what led to the mistake? Was it a UX issue, a knowledge gap, or a process failure?
2. **Playbook update** — if the incident reveals a gap in this guide, propose an update
3. **Team communication** — share anonymized lessons learned with the broader team
4. **Prevention measures** — consider tooling guardrails, updated checklists, or training
