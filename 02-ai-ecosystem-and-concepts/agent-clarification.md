# Agent Clarification

Guide for effectively communicating with AI agents.

---

## 1. Prompt Structure

Use this framework for clear communication:

```
## Context
[Background: existing patterns, files, technologies]

## Task
[Specific deliverable: what to create/modify]

## Constraints
[Boundaries: no external deps, specific libraries]

## Success Criteria
[How to verify: test conditions, expected outputs]
```

---

## 2. Example Comparison

**Bad Prompt:**

```
Add user authentication
```

**Good Prompt:**

```
Add JWT-based auth to Express API.

Context:
- TypeScript, Express 4.x
- User model at /models/user.ts
- PostgreSQL

Task:
- Create /routes/auth.ts with login/register
- Use bcrypt (12 rounds)
- JWT expiry: 1 hour

Constraints:
- Follow existing error handling pattern
- Use /middleware/auth.ts

Success:
- Invalid creds return 401
- Login returns JWT
- Tests pass: npm run test:auth
```

---

## 3. Task Decomposition

Break complex tasks into agent-digestible steps:

```mermaid
graph TD
    A[Complex Feature] --> B[Step 1: Analysis]
    B --> C[Step 2: Design]
    C --> D[Step 3: Implementation]
    D --> E[Step 4: Testing]
    E --> F[Review]
```

**Decomposition Example:**

Original: "Migrate to microservices"

Decomposed:

1. Identify service boundaries
2. Extract database schema
3. Set up API gateway
4. Extract first service (auth)
5. Integrate and test

---

## 4. Providing Constraints

**Technical:**

- Use TypeScript strict mode
- No eval() or dynamic code
- Use parameterized queries only

**Business:**

- GDPR compliance required
- Maximum 1000 records/page

**Process:**

- Include JSDoc for public APIs
- Tests require 80% coverage

---

## 5. Success Criteria

Define measurable conditions:

```
## Success Criteria
- [ ] Login returns JWT token
- [ ] Invalid credentials = 401 error
- [ ] Test passes: npm run test:auth
- [ ] Lint passes: npm run lint
- [ ] Response time < 200ms
```

---

## 6. Common Anti-Patterns

| Anti-Pattern              | Fix                            |
| ------------------------- | ------------------------------ |
| Ambiguous ("Fix the bug") | Specific steps to reproduce    |
| No context                | Share relevant files           |
| Missing criteria          | Define verification            |
| Over-constraining         | Focus on essential constraints |

---

## 7. Iteration

When refinement is needed:

1. **Be specific about issues:**

   ```
   NOT: "This is wrong"
   BUT: "Return type should be Promise<User | null>"
   ```

2. **Provide examples:**

   ```
   Follow pattern from /services/userService.ts
   ```

3. **Add constraints:**
   ```
   Use null-object pattern (return null, not throw)
   ```

---

## Cross-References

- [AI Tools Landscape](ai-tools-landscape.md)
- [AI Development Workflow](ai-development-workflow.md)
- [Code Generation Guide](code-generation-guide.md)
