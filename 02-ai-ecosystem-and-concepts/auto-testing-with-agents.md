# Auto Testing with Agents

Strategies for AI-driven automated testing.

---

## 1. Test Generation

### AI Capability by Test Type

| Test Type   | AI Capability | Human Validation     |
| ----------- | ------------- | -------------------- |
| Unit        | High          | Edge cases, mocks    |
| Integration | Medium        | Environment          |
| E2E         | Medium        | Complex flows        |
| Property    | Low           | Property definitions |

### Example Generation Prompt

```
Generate unit tests for /src/services/userService.ts

Pattern from /tests/services/authService.test.ts:
  describe('login', () => {
    it('returns token for valid credentials', async () => {
      mockRepo.findByEmail.mockResolvedValue(user);
      const result = await service.login(email, password);
      expect(result.token).toBeDefined();
    });
  });

Generate similar tests for:
- register()
- updateProfile()
- deleteAccount()
```

---

## 2. Test Coverage

**Coverage Metrics:**

- Lines covered
- Branches covered
- Functions covered

**Target:** >80% line coverage

---

## 3. Self-Healing Tests

```mermaid
graph TD
    A[Test Fails] --> B[AI Analyzes]
    B --> C{Root Cause?}
    C -->|Code Change| D[Update Test]
    C -->|Real Bug| E[Create Issue]
    C -->|Flaky| F[Stabilize]
```

**Process:**

1. AI analyzes failure
2. Determines cause (code bug vs test bug vs flaky)
3. Applies fix or reports issue

> This pattern exists in the ecosystem but is not a standard out-of-the-box feature. Implementing it requires custom tooling — a harness that feeds failure output to an agent, handles approval steps, and commits changes safely. Treat this as an architectural direction, not something you can enable today without significant setup work.

---

## 4. Quality Benchmarks

| Metric         | Target |
| -------------- | ------ |
| Coverage       | >80%   |
| Flakiness      | <1%    |
| Execution time | <5 min |
