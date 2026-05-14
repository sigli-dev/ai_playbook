# Code Generation Guide

Best practices for AI-assisted code generation.

---

## 1. Context Provision

Always provide relevant context:

**Include:**

- File paths being modified
- Existing patterns to follow
- Dependencies (package.json)
- Constraints (specific requirements)

**Example:**

```
File to modify: /src/services/notificationService.ts

Pattern from /src/services/emailService.ts:
  async sendEmail(to, subject, body) {
    const template = await this.db.getTemplate(subject);
    await this.provider.send({ to, subject, html });
  }

Dependencies: nodemailer, handlebars
Constraint: Use dependency injection
```

---

## 2. Generation Strategies

### Incremental

Best for modifications—generate one method at a time, review, then proceed.

### Full-File

Best for new files—generate complete implementation with all methods.

---

## 3. Review Requirements

**Security Checklist:**

- [ ] No hardcoded credentials
- [ ] No SQL injection (use parameterized queries)
- [ ] Input validation present
- [ ] Output encoding for XSS

**Error Handling:**

- [ ] try/catch present
- [ ] Custom errors used
- [ ] Logging before re-throwing

---

## 4. Handling Hallucinations

**Common types:**
| Type | Example | Detection |
|------|---------|------------|
| Method | Non-existent method | Check docs |
| Import | Wrong package | Verify package.json |
| Type | Incorrect type | Check TS errors |

**Mitigation:**

- Request verification: "Verify method exists in library"
- Provide examples: "Use this pattern:"
- Explicit constraints: "Only use package.json dependencies"

---

## 5. Quality Gates

Before accepting AI-generated code:

1. Lint passes: `npm run lint`
2. Typecheck passes: `npm run typecheck`
3. Tests pass: `npm test`
4. No suspicious imports
5. Error handling present

---

## 6. Do's and Don'ts

**Do:**

- Provide relevant context
- Specify constraints
- Review all outputs
- Test generated code

**Don't:**

- Accept without review
- Skip error handling
- Use unknown libraries
- Skip test generation

---

## Cross-References

- [Agent Clarification](agent-clarification.md)
- [Auto Testing with Agents](auto-testing-with-agents.md)
- [CI/CD Integration](cicd-integration.md)
