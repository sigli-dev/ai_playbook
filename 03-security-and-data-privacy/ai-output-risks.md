# AI Output Risks

AI-generated code is not neutral. It can look correct, pass a quick review, and still introduce security flaws, legal risk, or subtle bugs. The quality of AI output depends on the model, the prompt, and the training data — none of which you fully control.

> **AI-generated code is untrusted input.** Treat it accordingly.

## 🛡️ Security Risks

AI models frequently generate code with the following issues:

- **Insecure defaults** — debug modes left on, permissive CORS, open endpoints
- **Missing input validation** — user input passed directly to queries or commands
- **Unsafe cryptography** — weak algorithms, hardcoded IVs, rolling your own crypto
- **Outdated dependencies** — referencing library versions with known vulnerabilities
- **Hardcoded secrets** — placeholder credentials that look real enough to ship
- **Broken authentication flows** — incomplete token validation, missing expiry checks

These are not edge cases. They are common patterns in AI output because training data contains both good and bad examples, and the model does not distinguish between them with the same judgment a security-aware developer would.

## ©️ IP & Copyright Risks

AI-generated code carries intellectual property considerations that are still evolving legally.

### Key Points

- Generated code **may closely resemble training data**, including copyrighted or licensed code
- **Ownership** of AI-generated output may depend on:
  - The AI tool's terms of service
  - Your subscription tier
  - The jurisdiction you operate in
- Some open-source licenses have **attribution requirements** that AI tools do not track

### Company Stance

> All AI-generated output must be reviewed and treated as company-created work, subject to internal review and compliance checks.

In practice:

- **Never copy-paste blindly** — understand what the code does before committing it
- **Refactor to your standards** — adapt generated code to match project conventions
- **Flag large generated blocks** in code review so reviewers know the origin

## 👁️ Mandatory Human Review

Every piece of AI-generated code that enters the codebase must pass human review. This is not optional.

### Security Review Checklist

When reviewing AI-generated code, ask yourself:

- [ ] Does this code introduce new attack surface?
- [ ] Are all inputs validated and sanitized?
- [ ] Are secrets and credentials handled correctly?
- [ ] Are dependencies appropriate and up to date?
- [ ] Does it comply with client-specific restrictions?
- [ ] Would I be comfortable explaining this code in a security audit?

### The Principle

> AI can suggest. Humans approve.

AI is a tool in the development process, not a decision-maker. The developer who commits the code owns it — regardless of who or what generated it.
