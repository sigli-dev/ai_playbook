# Company-Recommended Tools

Here's what we use and where our experience is strongest.

We have an active subscription with Claude — that's the primary tool and where most of our collective knowledge is. GitHub Copilot and Codex CLI are both capable tools with genuine strengths; they're worth knowing, and you'll encounter them in client environments.

> ⚠️ **Client projects may override this.** Some clients have approved tool lists, restrictions, or no-AI policies altogether. What you use on a given engagement may not be up to you — check before you start.

## 🤖 Claude

**Claude.ai** — The web interface: no setup, good for reasoning through problems, writing, and quick questions. The fallback when you don't need tools or aren't at your development setup.

**Claude Desktop** — The desktop app with access to your operating system. Through MCP integrations it can reach into your filesystem, connect to local tools, and bridge to external services. The right choice when you need Claude to work across things — files outside a single project, system state, applications that aren't just a codebase.

**Claude Code** — The terminal agent. Give it a task and it reads your files, makes changes, runs commands, and works through multi-step problems without you driving every step. This is where most of our shared experience is — it's what we use for internal work, and where the collective knowledge base is deepest. If you're investing time in one tool, start here.

## 🐙 GitHub Copilot

**GitHub Copilot** — IDE-embedded agent for VS Code and JetBrains. Agent mode can make multi-file edits, run terminal commands, and iterate on errors — all within your editor. Each step is proposed before it runs, so you stay in the loop throughout. The right choice if you want to stay inside your IDE and keep tight control over what executes.

## 💻 Codex CLI

**Codex CLI** — OpenAI's terminal agent. Same category as Claude Code: reads your files, runs commands, works through multi-step coding tasks from the terminal. Worth knowing if you're working in an environment where OpenAI is the preferred provider.

## 🗺️ When to reach for which

The tools serve different environments more than they compete. If you're doing agentic coding work, the choice is usually about where you want to work: Claude Code and Codex CLI run in the terminal; Copilot keeps you in the IDE. Claude Desktop sits apart — it's for work that crosses application boundaries or needs OS-level access.

| Tool | Type | Best for |
|------|------|----------|
| Claude.ai | Web chat | Quick questions, reasoning, writing — no setup needed |
| Claude Desktop | Desktop app | Cross-app tasks, MCP integrations, OS-level access |
| Claude Code | Terminal agent | Agentic coding; where most of our experience is |
| GitHub Copilot | IDE agent | Multi-file edits and commands inside your editor; interactive — you approve each step |
| Codex CLI | Terminal agent | Same ground as Claude Code; useful when OpenAI is preferred |
