# Key Concepts — MCP, Tokens, Context Windows

Understanding these foundational concepts is essential for effective AI-assisted development.

---

## 1. Tokens

Tokens are the basic units of text that LLMs process.

- **1 token ≈ 0.75 words** (English)
- API pricing is per 1M tokens
- Token limits vary by model

**Quick Reference:**
| Model | Max Input | Max Output |
|-------|-----------|------------|
| GPT-4o | 128K | 16K |
| Claude 3.5 | 200K | 8K |
| Gemini 2.0 | 1M | 8K |

---

## 2. Context Window

The **context window** is the "RAM" of the AI—it defines how much information can be processed at once.

```mermaid
graph LR
    subgraph Context
        A[System<br/>2K] --> B[Project<br/>50K]
        B --> C[File<br/>10K]
        C --> D[History<br/>10K]
    end
```

**Key Insight:** If your project exceeds the context window, the model "forgets" the beginning. Structure prompts with critical information first.

---

## 3. Model Context Protocol (MCP)

MCP is an open standard that connects AI assistants to external tools—essentially "USB for AI agents."

```mermaid
graph TD
    A[AI App] --> B[MCP Client]
    B <--> C[Protocol]
    C --> D[Filesystem]
    C --> E[GitHub]
    C --> F[Database]
```

### Common MCP Servers

| Server     | Purpose                |
| ---------- | ---------------------- |
| Filesystem | Read/write local files |
| GitHub     | Repository operations  |
| PostgreSQL | Database queries       |
| Terminal   | Execute shell commands |

### Basic Setup

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/path/to/project"
      ]
    }
  }
}
```

> **Key Insight:** Without MCP, AI is a chat bot. With MCP, AI becomes a development partner that can see files and run tests.

---

## 4. RAG (Retrieval-Augmented Generation)

RAG gives LLMs access to external knowledge by "looking up" relevant information to ground responses.

```mermaid
graph TD
    A[Query] --> B[Embedding]
    B --> C[Vector Search]
    C --> D[LLM]
    D --> E[Grounded Response]
```

**Use Cases:**

- Company documentation search
- Private API knowledge
- Codebase-aware assistance

---

## 5. Prompt Engineering Techniques

### Chain of Thought (CoT)

Force reasoning step-by-step:

```
NOT: "Write a sorting algorithm"
BUT: "Write merge sort with time complexity analysis"
```

### Few-Shot Learning

Provide examples in prompts:

```
Examples: userName → user_name
Convert: processUserAccountData
```

### Temperature

| Value   | Use                  |
| ------- | -------------------- |
| 0.0-0.2 | Code (deterministic) |
| 0.5-0.7 | General              |
| 0.7-0.9 | Creative             |

---

## 6. Agentic Loop

```mermaid
stateDiagram-v2
    [*] --> Plan
    Plan --> Act
    Act --> Observe
    Observe --> Success?: Yes
    Success?: Yes --> [*]
    Success?: No --> Refine
    Refine --> Plan
```

**Cycle:** Plan → Act → Observe → Refine

---

## Cross-References

- [AI Tools Landscape](ai-tools-landscape.md)
- [MCP Server Specifications](mcp-server-specifications.md)
- [Appendix: Glossary](../appendix/glossary.md)
