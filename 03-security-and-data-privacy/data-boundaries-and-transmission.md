# Data Boundaries & Transmission

## 🗂️ Data Classification for AI Usage

Every piece of data you consider sharing with an AI tool falls into one of three categories. When in doubt, assume the stricter classification.

> **No secrets. No client data. No identifiers. No exceptions.**

### ✅ Allowed — Safe to Share

These can be freely used in AI prompts:

- Public open-source code
- Documentation that is already public
- Synthetic or anonymized examples
- Generic architecture diagrams
- Pseudocode
- Error messages with sensitive parts removed

### ⚠️ Restricted — Requires Approval

These may be shared only with approved tools and explicit authorization:

- Internal non-public code
- Internal libraries
- Build logs
- Internal design documents
- Configuration examples (sanitized)

### 🚫 Forbidden — Never Share

These must never appear in any AI prompt, regardless of the tool:

- Client proprietary code
- Client data (PII, business data, datasets)
- Credentials, API keys, tokens
- Secrets and `.env` files
- Access URLs with embedded tokens
- Production logs containing real data
- Contractual or NDA-protected materials

## 🔁 Data Flow & Retention

Understanding what happens to your data after you hit "send" is critical.

AI tools may:

- **Log prompts** for debugging or abuse detection
- **Store conversations** for varying retention periods
- **Use data for model training**, depending on vendor and subscription tier

Even "private" or "enterprise" plans still transmit data to external servers. The difference is in retention and training policies — not in whether data leaves your machine.

```
Developer → IDE Plugin → AI Vendor API → Model → Response
              ↑                ↑
         Data leaves      Data processed
         your machine      externally
```

**Treat every AI prompt as potentially persistent** unless the vendor's data processing agreement explicitly states otherwise.

## ⚖️ GDPR & Legal Considerations

This is not a legal document, but developers need to understand the basics.

### When GDPR Applies

AI tools can become **data processors** the moment you send them personal data. Under GDPR, personal data includes:

- Names, email addresses, phone numbers
- User IDs that can be linked to individuals
- Logs or records that can identify a person

Sending personal data to an AI tool counts as data processing — even if you're "just asking a question."

### Rules

1. **Never include personal data in prompts** — not even as examples
2. **Use anonymization or synthetic data** when you need realistic examples
3. **If unsure, don't send it** — ask your lead or the security team first

> AI tools do not change GDPR obligations — they amplify them.

## 👻 Shadow AI

### What Is Shadow AI?

Shadow AI is the use of AI tools that have not been approved by the company for work purposes. Examples include:

- Browser-based chat tools (free-tier ChatGPT, etc.)
- Free or personal IDE extensions with AI features
- AI-powered clipboard or productivity tools
- Chrome extensions with built-in AI capabilities

### Why It Is Dangerous

- **Unknown data handling** — no visibility into what happens to your input
- **No audit trail** — impossible to investigate incidents
- **No contract or DPA** — no legal protection for the company or client
- **No security guarantees** — no review of the tool's security posture

### Policy

> Only company-approved AI tools may be used for work-related tasks.

If you want to use a tool that isn't currently approved:

1. **Request approval** through the appropriate channel (Security / IT / Architecture)
2. **Wait for review** — do not use the tool while the request is pending
3. **Document the use case** so the review team understands why the tool is needed
