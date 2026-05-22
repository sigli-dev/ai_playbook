# MCP Server Specifications

Technical guidance for setting up and configuring MCP servers—essential knowledge for engineers working with AI agents.

---

## 1. What is MCP?

**Model Context Protocol (MCP)** is an open standard that connects AI assistants to external tools and data sources. Think of it as "USB for AI agents"—just as USB lets your computer connect to printers, keyboards, and drives, MCP lets AI connect to your development environment.

### Why MCP Matters

Without MCP, AI is essentially "blind and deaf"—it can only process text you paste into the chat. With MCP, AI can:

- **Read and write files** in your project
- **Execute commands** in your terminal
- **Query databases** for live data
- **Interact with GitHub** for repository operations
- **Call external APIs** for real-world integrations

### The Core Concept

MCP establishes a **client-server architecture**:

```mermaid
graph TD
    A[AI Application<br/>Claude, Cursor] --> B[MCP Client]
    B <--> C[JSON-RPC Protocol]
    C --> D[MCP Server]
    D --> E[Tool: Filesystem]
    D --> F[Tool: GitHub]
    D --> G[Tool: Database]
    D --> H[Tool: Custom]

    style A fill:#e3f2fd
    style D fill:#c8e6c9
```

**How it works:**

1. Your AI application includes an MCP client
2. MCP servers run as separate processes (local or remote)
3. The client sends requests using JSON-RPC 2.0
4. Servers execute operations and return results
5. AI incorporates results into its response

---

## 2. MCP Architecture Deep Dive

### Protocol Layer

MCP uses **JSON-RPC 2.0**—a lightweight remote procedure call protocol. This means:

- **Requests:** Client asks server to do something
- **Responses:** Server returns results
- **Notifications:** One-way messages (no response needed)

### Available Tools

Each MCP server exposes **tools** that AI can call:

| Tool Type        | Capabilities              |
| ---------------- | ------------------------- |
| `tools/list`     | Enumerate available tools |
| `tools/call`     | Execute a specific tool   |
| `resources/list` | List accessible resources |
| `resources/read` | Read resource content     |

### Server Capabilities

MCP servers declare what they can do:

```json
{
  "capabilities": {
    "tools": {},
    "resources": {},
    "prompt": {}
  }
}
```

---

## 3. Local Server Configuration

Local servers run on your machine and connect to local resources.

### Filesystem Server

**Purpose:** Read and write files in specified directories.

**Concept:** The AI gets controlled access to your project's files—it can read existing code and write new code, but only within the allowed directories.

```bash
# Basic usage
npx -y @modelcontextprotocol/server-filesystem /path/to/project
```

**What it enables:**

- Listing directory contents
- Reading file contents
- Creating new files
- Modifying existing files

### Terminal Server

**Purpose:** Execute shell commands.

**Concept:** AI can run commands like `npm install`, `npm test`, or git operations. This is powerful but requires careful security configuration.

> There is no official terminal server in the `@modelcontextprotocol` registry. Terminal access requires a custom implementation or a vetted third-party package — check the [MCP server registry](https://github.com/modelcontextprotocol/servers) for current options before picking one.

**Security Note:** In production, restrict which commands the AI can execute to prevent malicious operations.

---

## 4. Remote Server Integration

Remote servers run elsewhere (different machine, container, or cloud) and connect over network.

### GitHub Server

**Purpose:** Interact with GitHub repositories—create issues, PRs, review code.

**Concept:** The AI can perform repository operations without you leaving the chat interface.

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

**Required Setup:**

1. Generate a GitHub Personal Access Token
2. Select scopes: `repo` (full control) or `repo:read` (read-only)
3. Add token to environment variables (never hardcode)

**Capabilities:**

- Read repository contents
- Create and manage issues
- Create pull requests
- Trigger workflows

### PostgreSQL Server

**Purpose:** Execute database queries directly.

**Concept:** AI can query your database to understand data structures, verify operations, or debug issues.

```bash
docker run --rm -i ghcr.io/modelcontextprotocol/server-postgres \
  postgresql://user:password@localhost:5432/mydb
```

**Security Best Practice:**

- Create a **read-only user** for MCP:
  ```sql
  CREATE USER mcp_read WITH PASSWORD 'secure_password';
  GRANT CONNECT ON DATABASE mydb TO mcp_read;
  GRANT USAGE ON SCHEMA public TO mcp_read;
  GRANT SELECT ON ALL TABLES IN SCHEMA public TO mcp_read;
  ```

---

## 5. Tool Configuration

### Claude Code

Claude Code reads MCP server config from `settings.json`. Two scopes:

| Scope | Path | When to use |
| ----- | ---- | ----------- |
| User | `~/.claude/settings.json` | Servers you want available in every project |
| Project | `.claude/settings.json` | Servers specific to this repo (commit this file) |

Both use the same format:

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-filesystem",
        "/path/to/your/project"
      ]
    },
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

Project-level config is the right default for most work — it keeps the server list close to the codebase and makes onboarding straightforward.

### Claude Desktop

Config file locations:

| OS      | Path                                                                   |
| ------- | ---------------------------------------------------------------------- |
| macOS   | `~/Library/Application Support/Claude/claude_desktop_config.json`     |
| Windows | `%APPDATA%\Claude\claude_desktop_config.json`                          |
| Linux   | `~/.config/Claude/claude_desktop_config.json`                          |

The `"mcpServers"` format is identical to Claude Code.

---

## 6. Security Considerations

### Principle of Least Privilege

Only grant the access that's absolutely necessary:

| Server     | Minimum Access                  |
| ---------- | ------------------------------- |
| Filesystem | Specific project directory only |
| GitHub     | Read-only if possible           |
| Database   | Query-only (no DROP, DELETE)    |

### Environment Variables

**Never hardcode tokens** in configuration files:

```json
// WRONG
"GITHUB_TOKEN": "ghp_xxxxxxxxxxxx"

// CORRECT
"GITHUB_TOKEN": "${GITHUB_TOKEN}"
```

### Git Ignore

Add your config to `.gitignore`:

```
# .gitignore
claude_desktop_config.json
.env.local
```

### Network Isolation

For remote servers, use Docker networks:

```yaml
services:
  mcp-server:
    networks:
      - mcp_internal

networks:
  mcp_internal:
    driver: bridge
```

---

## 7. Verification & Troubleshooting

### Testing Your Setup

```bash
# Verify npx works
npx -y @modelcontextprotocol/server-filesystem . --help
```

### Checking Connection

In Claude Code, run `/mcp` inside a session — it lists all configured servers and their connection status. Alternatively, `claude mcp list` from the terminal shows the same information outside a session.

### Common Issues

| Issue               | Solution                         |
| ------------------- | -------------------------------- |
| Server not starting | Check npx is installed           |
| Token error         | Verify environment variable      |
| Permission denied   | Check file/directory permissions |
| Timeout             | Increase timeout in config       |
