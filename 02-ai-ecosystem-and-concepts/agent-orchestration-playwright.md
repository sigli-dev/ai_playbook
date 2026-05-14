# Agent Orchestration with Playwright

Orchestration of AI agents using MCP and Playwright for E2E testing automation.

---

## 1. Playwright Setup

### Installation

```bash
npm init playwright@latest
npx playwright install chromium
```

### Basic Configuration

```typescript
// playwright.config.ts
export default {
  testDir: "./tests/e2e",
  reporter: "html",
  use: {
    baseURL: "http://localhost:3000",
    trace: "on-first-retry",
  },
  webServer: {
    command: "npm run dev",
    url: "http://localhost:3000",
    reuseExistingServer: true,
  },
};
```

---

## 2. MCP Integration

Playwright MCP server enables AI to control browsers:

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-playwright"]
    }
  }
}
```

### Available Tools

| Tool           | Description    |
| -------------- | -------------- |
| launch_browser | Start browser  |
| navigate       | Go to URL      |
| click          | Click element  |
| fill           | Fill input     |
| screenshot     | Capture screen |

---

## 3. Orchestration Pattern

```mermaid
graph TD
    A[AI Agent] --> B[Generate Code]
    B --> C[Generate Tests]
    C --> D[Playwright Run]
    D --> E{Pass?}
    E -->|Yes| F[Create PR]
    E -->|No| B
```

**Process:**

1. Agent generates code
2. Agent generates E2E tests
3. Playwright runs tests via MCP
4. On failure: analyze and regenerate
5. On success: create PR

---

## 4. E2E Test Example

```typescript
test("user login flow", async ({ page }) => {
  await page.goto("/login");
  await page.fill('[name="email"]', "test@example.com");
  await page.fill('[name="password"]', "password");
  await page.click('[type="submit"]');

  await expect(page).toHaveURL("/dashboard");
  await expect(page.locator(".welcome")).toBeVisible();
});
```

---

## 5. Reporting

Test results should include:

- Pass/fail status
- Execution time
- Screenshots on failure
- Trace for debugging

---

## Cross-References

- [Key Concepts](key-concepts.md)
- [MCP Server Specifications](mcp-server-specifications.md)
- [Auto Testing with Agents](auto-testing-with-agents.md)
- [CI/CD Integration](cicd-integration.md)
