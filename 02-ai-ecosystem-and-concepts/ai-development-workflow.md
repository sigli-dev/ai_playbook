# AI Development Workflow

This document maps AI integration points across the complete development lifecycle—practical guidance for engineers.

---

## 1. Phase Overview

```mermaid
flowchart LR
    A[Requirements] --> B[Planning]
    B --> C[Environment Setup]
    C --> D[Clarification]
    D --> E[Code Generation]
    E --> F[Testing]
    F --> G[CI/CD]
    
    style A fill:#e3f2fd
    style B fill:#e3f2fd
    style C fill:#e3f2fd
    style D fill:#fff3e0
    style E fill:#c8e6c9
    style F fill:#c8e6c9
    style G fill:#e1f5fe
```

---

## 2. Requirements Gathering

AI helps analyze and structure requirements from various inputs.

### Process

1. **Input** — User stories, feature requests, feedback
2. **Analysis** — AI extracts technical scope, dependencies, edge cases
3. **Output** — Structured requirements with questions clarified

### Example Prompt

```
Analyze: "Add dashboard showing user activity over 30 days"

Provide:
1. Technical scope (endpoints, DB queries, components)
2. Dependencies (existing logging, RBAC)
3. Edge cases (empty data, date_range validation)
4. Questions (what constitutes "activity"?)
```

### Structured Output

AI produces structured requirements:
- **Scope:** Frontend, backend, database
- **Acceptance criteria:** Measurable conditions
- **Edge cases:** Error scenarios
- **Clarifying questions:** Ambiguities to resolve

---

## 3. Planning & Preparation

AI assists with technical planning and estimation.

### Technical Planning

Provide context: existing codebase, tech stack, scale requirements. AI recommends:
- API design approach
- Database schema changes
- Architecture considerations
- Risk factors

### Estimation

Three-point estimation helps account for uncertainty:
- Optimistic / Realistic / Pessimistic
- Confidence level
- Key risks to track

---

## 4. Environment Setup

### Installing AI Tools

1. **VS Code + Copilot:** Install GitHub Copilot extension
2. **Cursor:** Download from cursor.sh
3. **Configure:** Set API keys in environment variables

### MCP Configuration

```json
{
  "servers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "."]
    }
  }
}
```

### Security

- Never commit API keys to version control
- Use `.env` files with `.gitignore`
- Validate environment on startup

---

## 5. Agent Clarification

Clear communication with AI agents using structured prompts:

```
## Context
[Background: existing patterns, files to modify]

## Task
[Specific deliverable]

## Constraints
[Boundaries: no new deps, specific libraries]

## Success Criteria
[How to verify: test conditions]
```

**Good vs Bad Prompt:**

| Bad | Good |
|-----|------|
| "Add auth" | "Add JWT login to /api/auth/login using bcrypt, return token |

See [Agent Clarification](agent-clarification.md) for detailed guidance.

---

## 6. Code Generation

### Context Provision

Always provide:
- Files being modified
- Existing patterns to follow
- Project dependencies
- Specific constraints

### Review Requirements

AI-generated code requires human review for:
- **Security:** No SQL injection, exposed secrets
- **Error handling:** Proper try/catch, logging
- **Testing:** Edge cases covered

See [Code Generation Guide](code-generation-guide.md) for details.

---

## 7. Auto Testing

### Test Generation by Type

| Type | AI Capability | Human Validation |
|------|--------------|------------------|
| Unit | High | Edge cases, mocks |
| Integration | Medium | Environment |
| E2E | Medium | Complex flows |

### Coverage

Target: >80% line coverage. AI can identify gaps and generate targeted tests.

See [Auto Testing with Agents](auto-testing-with-agents.md) for details.

---

## 8. CI/CD Integration

### Pipeline Stages

```mermaid
graph TD
    A[Commit] --> B[Lint]
    B --> C[Unit Tests]
    C --> D[Integration]
    D --> E[E2E]
    E --> F{Pass?}
    F -->|Yes| G[Deploy]
    F -->|No| H[Fail]
```

### Quality Gates

- Coverage ≥80%
- Lint: 0 errors
- Typecheck: 0 errors
- All tests passing

See [CI/CD Integration](cicd-integration.md) for pipeline setup.

---

## 9. Agent Orchestration

Combining AI agents with MCP for automated workflows:

```mermaid
graph TD
    A[Agent] --> B[Generate Code]
    B --> C[Generate Tests]
    C --> D[Run Tests]
    D --> E{Pass?}
    E -->|Yes| F[Create PR]
    E -->|No| B
```

**Process:** Agent generates code → generates tests → runs via MCP → on failure: regenerate → on success: create PR.

See [Agent Orchestration with Playwright](agent-orchestration-playwright.md) for details.

---

## Cross-References

- [AI Tools Landscape](ai-tools-landscape.md) — Tool selection
- [Key Concepts](key-concepts.md) — Foundations
- [MCP Server Specifications](mcp-server-specifications.md) — Setup details