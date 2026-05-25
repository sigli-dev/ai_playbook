# 🔒 Section 3 — Security & Data Privacy

> "AI is powerful — but it is still an external system. Treat it like one."

AI tools are external systems that process data outside our direct control. This section defines what data can and cannot be shared, how to use AI tools safely, and how to protect our clients, company, and developers from security, legal, and reputational risks.

This is not about blocking AI. This is about **safe acceleration**. The default is "allowed with rules," not "forbidden."

## What Can Go Wrong with AI?

Before diving into rules, it helps to understand why they exist.

| Risk Category | What It Means in Practice |
|---|---|
| **Data leakage** | Sensitive code, credentials, or client data leaves the company boundary |
| **Regulatory breach** | GDPR, NDA, or contract violations triggered by sharing protected data |
| **Shadow AI** | Unapproved tools used without security review |
| **IP & copyright risk** | Unclear ownership of AI-generated code |
| **Security vulnerabilities** | AI-generated code introduces subtle flaws |
| **False authority** | Developers over-trust AI output and skip verification |

A useful gut check:

> If you wouldn't paste it into a public GitHub issue, don't paste it into an AI prompt.

## In This Section

1. [Data Boundaries & Transmission](data-boundaries-and-transmission.md)
2. [Secrets, Credentials & Environment Variables](secrets-credentials-environment-variables.md)
3. [Restricting AI Access to Sensitive Files](restricting-ai-access-to-files.md)
4. [AI Output Risks](ai-output-risks.md)
5. [Incident Response](incident-response.md)

---

## Quick Checklist

Use this as a mental checklist every time you work with AI tools.

### 📋 Before Using AI

- [ ] Is the data I'm sharing public or properly sanitized?
- [ ] Is this an approved tool?
- [ ] Am I including any secrets, credentials, or identifiers?

### 🔍 After Receiving AI Output

- [ ] Did I review the output line by line?
- [ ] Did I verify security assumptions?
- [ ] Does it comply with client policy?

### ❓ If Unsure

**Stop and ask.** There is no penalty for checking — only for guessing wrong.
