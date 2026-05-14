# AI Tools Landscape

Understanding the AI tool landscape is essential for modern software engineers. This document categorizes AI tools by autonomy level and helps you select the right tool for each task.

---

## 1. Tool Autonomy Tiers

AI tools are categorized by their **autonomy level**—how independently they can execute tasks versus requiring human direction.

### Tier 1: The Guardians

Deterministic tools that enforce pre-defined rules without probabilistic reasoning.

- **What they do:** Scan code for anti-patterns, security vulnerabilities, style violations
- **Scope:** Single line or file
- **Risk Level:** Low
- **Examples:** ESLint, SonarQube, Snyk

These tools are your baseline—every project should have Tier 1 tooling. They catch what humans miss and enforce consistency across teams.

### Tier 2: The Co-Pilots

IDE-integrated tools that provide probabilistic suggestions based on your context.

- **What they do:** Suggest next tokens, lines, or code blocks while you type
- **Scope:** Current file and open tabs
- **Risk Level:** Medium (hallucinations possible)
- **Examples:** GitHub Copilot, Tabnine, Cursor (basic mode)

Co-pilots increase velocity on boilerplate but require your judgment. You are responsible for every character you accept.

### Tier 3: The Orchestrators

Agentic tools that execute high-level plans across your entire repository.

```mermaid
graph TD
    A[Define Intent] --> B[Agent Plans]
    B --> C[Agent Executes]
    C --> D[Agent Observes]
    D --> E{Success?}
    E -->|Yes| F[You Verify]
    E -->|No| B
```

- **What they do:** Multi-step workflows, create files, run commands
- **Scope:** Entire repository
- **Risk Level:** High (architectural decisions)
- **Examples:** Cursor Composer, Devin, Claude Code, GitHub Copilot Workspace

Your role shifts from "Editor" to "Tech Lead"—you define intent, the agent executes.

### Tier 4: The Reasoners

Models that use analytical thinking, not just fast token prediction.

- **What they do:** Solve complex logic, show reasoning path before output
- **Scope:** Complex problem spaces
- **Risk Level:** Variable
- **Examples:** OpenAI o1, DeepSeek R1, Claude with extended thinking

> **Key Insight:** Reasoners show their work—you can audit their reasoning before accepting outputs.

### Tier 5: Physical AI

AI that interacts with physical systems (robotics, autonomous vehicles). Typically outside software engineering scope.

---

## 2. Key Tool Categories

### IDE Integrations

| IDE       | Primary AI Tool | Tier         |
| --------- | --------------- | ------------ |
| VS Code   | GitHub Copilot  | Co-pilot     |
| VS Code   | Cursor          | Orchestrator |
| JetBrains | GitHub Copilot  | Co-pilot     |

### Local vs Cloud Models

**Local (SLMs):** Run on your machine—good for privacy-sensitive tasks. Use [Ollama](https://ollama.ai) to run Phi-4, Llama 3.2, or Mistral locally.

**Cloud LLMs:** More capable but send data externally. GPT-4o, Claude 3.5, Gemini 2.0 are examples.

---

## 3. Tool Selection Guide

```mermaid
flowchart TD
    A[Task] --> B{Complexity}
    B -->|Simple| C[Single File]
    B -->|Medium| D[Multi-file]
    B -->|Complex| E[System-wide]
    C --> C1[Co-pilot]
    D --> D1[Orchestrator]
    E --> E1[Reasoner + Agent]
```

**Use Co-pilot when:** Writing boilerplate, working with familiar patterns, speed matters

**Use Orchestrator when:** Working across files, refactoring, understanding unfamiliar codebases

**Use Reasoner when:** Complex algorithms, need logic verification, mathematically rigorous requirements

---

## 4. Skill Progression

Your AI tool usage should evolve with your career:

| Level           | Focus         | Primary Tools |
| --------------- | ------------- | ------------- |
| Junior (0-2 yr) | Code quality  | Guardians     |
| Mid (2-5 yr)    | Velocity      | Co-pilots     |
| Senior (5+ yr)  | Orchestration | Agents        |

> Don't get stuck at autocomplete level—mastering orchestration is exponential productivity gain.

---

## 5. Getting Started

1. **Install a Co-pilot:** VS Code + GitHub Copilot is the standard starting point
2. **Configure linting:** ESLint with recommended rules
3. **Experiment with Orchestrators:** Try Cursor Composer for multi-file tasks
4. **Review outputs:** Always verify AI-generated code before committing

---

## Cross-References

- [Key Concepts](key-concepts.md) — MCP, tokens, context windows
- [AI Development Workflow](ai-development-workflow.md) — Integration across lifecycle
- [Appendix: Classification of AI Tools](../appendix/classification-of-ai-tools.md) — Detailed tier comparisons
