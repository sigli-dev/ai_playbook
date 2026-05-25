# MCP in Practice

MCP (Model Context Protocol) is how AI tools reach outside themselves. Without it, the model only knows what you paste into the chat. With it, the model can read your database, open a browser, call your internal API, look at a Figma file — whatever the connected server exposes.

Anthropic published the spec in late 2024 and it got adopted fast. Claude, Cursor, Claude Desktop, and a growing list of other tools all support it. The idea is simple: any tool that implements the protocol can plug into any compatible client. Write the server once, use it anywhere.

---

## ⚡ The actual problem it solves

Before MCP, working with an agent on anything real meant a lot of manual fetching. Grab the Jira ticket, paste it. Run the query, paste the result. Pull the relevant code, paste that too. It works, but it breaks down fast on multi-step tasks — by the time you've assembled enough context, you've spent more time than you saved.

With MCP connected, the agent does that loop. You ask it to look at the open bug tickets related to the auth service and find any overlap with recent commits. It goes and does it. You don't manually assemble the context.

The other thing it unlocks is feedback loops. An agent that can only write code has no way to know if the code works. An agent that can run tests, check logs, or open a browser gets information back and can course-correct. That's when agentic workflows start feeling genuinely different from autocomplete.

---

## 🔌 Tools worth knowing about

There are hundreds of MCP servers at this point. These five give you a sense of the range.

### Playwright

Browser automation. The agent can open pages, click elements, fill forms, take screenshots, check what's actually rendered. This is the main answer to one of the real limitations of AI-assisted frontend work: **the agent can't see the browser by default**.

You can ask it to write a React component all day, but without something like Playwright it has no feedback loop on whether the UI actually works. With Playwright connected:

```
"Open staging, log in as the test user, go through the checkout flow, 
screenshot each step and tell me if anything looks broken."
```

That's a real thing you can ask. The agent will actually do it and come back with findings.

Worth noting: it's better at functional checks (does this button submit the form?) than visual ones (does this look right?). Don't expect it to catch that your spacing is 2px off from the design. But for "does this actually work end-to-end" it's solid.

### GitHub

Issues, PRs, commits, CI runs — read and write access to your repos. The pattern that shows up a lot: point it at a failing CI run, have it find the relevant code, and ask for a fix. Or have it go through a backlog of bug reports and group them by affected area before you sit down to prioritize.

Without this, you're the middleman between the AI and your repository. With it, that whole category of task becomes something you can just describe.

### Filesystem

Less exciting than the others but probably the most foundational. Direct access to files outside the current working directory — useful when you're working across multiple repos, need to touch config files in different places, or want the agent to compare something in one project against something in another.

Claude Code gives you this for free within the working directory. This fills the gap when the task reaches outside it.

### Postgres (or any database MCP)

The agent can query your database directly. Set it up read-only against a replica (not production, please) and suddenly "how many users signed up this week by plan" or "show me all orders in a failed state from the last 24 hours" are things you can ask from your editor without writing a query yourself.

Also useful for: having the agent validate a migration against the real schema before you run it, checking that a new index would actually hit the right rows, or just exploring data while debugging.

### Figma

Lets the agent read Figma files — components, frames, design tokens, spacing, colors. If you're implementing a design, this cuts out a lot of tab-switching. Instead of manually reading measurements off Figma and cross-referencing with your CSS, the agent can look at both and tell you where they diverge.

Practical: works better scoped to a specific page or component. Pointing it at a whole large Figma project is slow and burns context fast.

---

## 🔍 Finding servers

No single authoritative registry, but these are the places people actually look:

- **[modelcontextprotocol.io/servers](https://modelcontextprotocol.io/servers)** — official list from Anthropic, conservatively curated
- **[mcp.so](https://mcp.so)** and **[glama.ai/mcp/servers](https://glama.ai/mcp/servers)** — community directories, more volume, less vetting
- GitHub search for `mcp-server` — the long tail, lots of niche integrations

Most community servers are small and open source. Before running one: skim the code, check what permissions it's asking for, and don't give it credentials it doesn't need for the thing you want to do.

---

## 🔨 Building your own

The barrier is lower than it sounds. An MCP server is a process that speaks the MCP protocol over stdio or HTTP. If you've built a REST API, the concepts are familiar — you're just exposing functions instead of endpoints.

The official TypeScript and Python SDKs handle the protocol layer. You define your tools: what they're called, what parameters they take, what they return. The SDK handles the rest.

A minimal TypeScript server:

```typescript
import { McpServer } from "@modelcontextprotocol/sdk/server/mcp.js";
import { StdioServerTransport } from "@modelcontextprotocol/sdk/server/stdio.js";
import { z } from "zod";

const server = new McpServer({ name: "deploy-status", version: "1.0.0" });

server.tool(
  "get_deployment_status",
  { environment: z.enum(["staging", "production"]) },
  async ({ environment }) => {
    const status = await fetchDeploymentStatus(environment);
    return { content: [{ type: "text", text: JSON.stringify(status) }] };
  }
);

await server.connect(new StdioServerTransport());
```

That's the whole shape of it. Add more `server.tool()` calls for more capabilities.

**When it's worth building one:**

- You have internal tooling that no public server covers — an internal CLI, a private API, a custom deployment pipeline
- You want guardrails: expose specific operations with specific validation rather than raw access to something broad
- You're building something for a client (see below)

---

## 🤝 Building MCP for clients

Worth flagging as an option when you're scoping integrations: instead of building a custom chatbot UI, you can build an MCP server that exposes your product's functionality and let clients use it from whatever AI tool they're already in.

If you're building a project management tool, an MCP server that exposes "list my tasks," "create ticket," "get project status" means your client can interact with it from Claude Code or Cursor — without you owning or maintaining an AI chat interface at all. They bring their own AI layer; you just give it hands into your product.

It's not the right answer every time, but it's worth having in the options.

---

## ⚠️ Gotchas

**Permissions creep.** Every server you add expands what the agent can touch. Add them for tasks you actually have, not because they sound useful.

**Credentials.** MCP servers often need API keys. Environment variables, not config files committed to the repo. Some servers request wider access than they need — scope down where you can.

**Community code is code you're running.** When you install something from a random repo, you're running that code on your machine with whatever credentials you've handed it. Skim the source first.

**Tool count affects context.** Lots of attached servers adds token overhead to every request. Usually fine, but noticeable on very long agentic tasks.

---

## Further reading

- [Model Context Protocol — official docs](https://modelcontextprotocol.io)
- [Building a server — quickstart](https://modelcontextprotocol.io/quickstart/server)
- [Anthropic — Building Effective Agents](https://www.anthropic.com/research/building-effective-agents) — particularly useful for understanding when MCP-backed agents are actually the right choice vs. overkill
