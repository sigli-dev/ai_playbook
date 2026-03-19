# Restricting AI Access to Sensitive Files

Policies and awareness are essential — but they depend on people making the right decision every time. Technical controls reduce that burden by keeping sensitive files out of AI context automatically.

No single method is sufficient. The practical approach is **defense in depth** — layering multiple controls so that if one fails, others still protect you.

## The Core Problem

AI coding tools — IDE extensions, CLI assistants, chat interfaces — often have broad filesystem access. By default, many of them will:

- **Index your entire project** to provide better suggestions
- **Read files automatically** when they appear relevant to your prompt
- **Include file contents as context** without explicitly asking you

This means a `.env` file, a credentials config, or a production database string can end up in an AI prompt without you ever copy-pasting it yourself.

## Layer 1 — .gitignore (Baseline)

Your `.gitignore` is the first line of defense. Several AI tools respect it by default for file discovery and indexing.

```gitignore
# Secrets and credentials
.env
.env.*
.env.local
.env.production

# Key files
*.pem
*.key
*.p12
*.pfx

# Credential files
credentials.json
service-account.json
secrets/
```

**What it helps with:**
- **Cursor** excludes gitignored files from AI indexing and context by default
- **Claude Code** excludes gitignored files from codebase scanning
- Prevents secrets from being committed to the repository

**What it does not prevent:**
- AI tools with direct filesystem access can still open gitignored files
- `.gitignore` tells Git what to skip — it is not an access control mechanism
- GitHub Copilot does not use `.gitignore` for content exclusion

> `.gitignore` is necessary but not sufficient. Treat it as a baseline, not a solution.

## Layer 2 — Tool-Specific Ignore Files

Each major AI coding tool has its own mechanism for excluding files from AI context.

### GitHub Copilot — Organization-Level Content Exclusion

Copilot's content exclusion is configured in **GitHub.com settings**, not in a local file.

**Where:** GitHub.com → Organization/Repository → Settings → Copilot → Content exclusion

```
# Exclude secrets and credentials
"*":
  - "**/.env"
  - "**/.env.*"
  - "**/secrets/**"
  - "**/credentials/**"
  - "*.pem"
  - "*.key"
```

**What it prevents:**
- Code completions are disabled in matched files
- Content from matched files is excluded from informing suggestions elsewhere
- Copilot Chat will not use the matched files in responses

**Limitations:**
- Only available on **Copilot Business and Enterprise** plans — not individual or free tiers
- Copilot CLI and Agent mode do **not** respect content exclusions as of late 2024

> There is no official `.copilotignore` file. Community extensions exist, but they are not a reliable security control.

### Cursor — .cursorignore

Place a `.cursorignore` file in the project root. Syntax is the same as `.gitignore`.

```gitignore
# .cursorignore — prevent AI from accessing these files
.env
.env.*
secrets/
*.pem
*.key
credentials.json
config/production.yaml
```

Cursor also supports `.cursorindexingignore` for files you want excluded from indexing but still allow manual attachment.

**What it prevents:**
- Files listed in `.cursorignore` are excluded from AI completions and chat context

**Limitations:**
- `.cursorindexingignore` does not prevent a developer from manually dragging a file into context
- Cursor describes enforcement as "best-effort" — not guaranteed in all edge cases

### Claude Code — Settings-Based Deny Rules

Configure in `.claude/settings.json` in the project root:

```json
{
  "permissions": {
    "deny": [
      "Read(.env)",
      "Read(.env.*)",
      "Read(secrets/**)",
      "Read(**/*.pem)",
      "Read(**/*.key)"
    ]
  }
}
```

**What it is intended to prevent:**
- File reads matching the deny patterns are blocked

**Limitations:**
- As of early 2025, there are documented enforcement issues — deny rules may not reliably block all access. Check the Claude Code GitHub repository for the latest status before relying on this as your only control.

### VS Code — Limited Options

VS Code has no universal "exclude from AI" setting. `files.exclude` hides files from the Explorer panel but **does not prevent AI extensions from reading them**.

```json
{
  "github.copilot.enable": {
    "*": true,
    "plaintext": false,
    "ini": false,
    "properties": false
  }
}
```

This disables Copilot for entire file types (e.g., `.env` files are typically detected as `ini` or `properties`) — but it is a blunt instrument, not a file-level control.

## Layer 3 — Encrypt Secrets at Rest

Even if an AI tool bypasses ignore rules, encryption ensures it reads ciphertext, not plaintext.

### git-crypt

Encrypts specific files transparently in the Git repository.

```bash
git-crypt init
git-crypt add-gpg-user USER_GPG_KEY_ID
```

Configure in `.gitattributes`:

```gitattributes
.env filter=git-crypt diff=git-crypt
.env.* filter=git-crypt diff=git-crypt
secrets/** filter=git-crypt diff=git-crypt
*.key filter=git-crypt diff=git-crypt
```

**Trade-off:** Files are decrypted on disk after `git-crypt unlock`, so local AI tools can still read the plaintext. This primarily protects data in the repository.

### SOPS (Secrets OPerationS)

Encrypts **values** while keeping file structure readable — useful for config files that need to be reviewable.

```yaml
# What an AI tool sees:
database:
    host: ENC[AES256_GCM,data:8xQmN2k...,type:str]
    password: ENC[AES256_GCM,data:0wGVsVZ...,type:str]
    port: 5432
```

Configure in `.sops.yaml`:

```yaml
creation_rules:
  - path_regex: \.env$
    age: >-
      age1ql3z7hjy54pw3hyww5ayyfg7zqgvc7w3j2elw8zmrj2kg5sfn9aqmcac8p
  - path_regex: secrets/.*\.yaml$
    age: >-
      age1ql3z7hjy54pw3hyww5ayyfg7zqgvc7w3j2elw8zmrj2kg5sfn9aqmcac8p
```

### dotenvx

Encrypts `.env` files into a `.env.vault` file that is safe to commit:

```bash
dotenvx encrypt
# Creates .env.vault (commit this) and .env.keys (do NOT commit this)
```

Add to `.gitignore`:

```gitignore
.env
.env.keys
```

## Layer 4 — Pre-Commit Hooks

Catch secrets before they enter the Git history — reducing the chance they propagate to AI tools that index repositories.

### gitleaks

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks
```

### trufflehog

Notable for `--only-verified` — it tests whether detected credentials are actually live, reducing false positives.

```yaml
repos:
  - repo: local
    hooks:
      - id: trufflehog
        name: TruffleHog
        entry: bash -c 'trufflehog git file://. --since-commit HEAD --only-verified --fail'
        language: system
        stages: ["pre-commit"]
```

### detect-secrets

Uses a baseline approach — you record known/accepted secrets and only flag **new** ones:

```bash
detect-secrets scan > .secrets.baseline
detect-secrets audit .secrets.baseline
```

```yaml
repos:
  - repo: https://github.com/Yelp/detect-secrets
    rev: v1.5.0
    hooks:
      - id: detect-secrets
        args: ['--baseline', '.secrets.baseline']
```

**Limitation of all pre-commit hooks:** They only run at commit time. They do not prevent AI tools from reading files while you are editing.

## Layer 5 — Remove Secrets from Disk Entirely

The most reliable protection is to not have plaintext secrets on your workstation at all. If there is nothing to read, no AI tool can leak it.

**Use a secrets manager for runtime injection:**

- **HashiCorp Vault** — fetch secrets at application startup
- **AWS Secrets Manager / Parameter Store** — inject via environment at deploy time
- **1Password CLI** — reference secrets with `op://` URIs, resolved at runtime
- **Doppler** — sync secrets to the environment without local files

```bash
# Instead of a .env file on disk:
op run --env-file=.env.tpl -- npm start
```

This approach eliminates the local `.env` file entirely. The application receives secrets at runtime, and there is nothing on disk for an AI tool to discover.

## Summary — Defense in Depth

| Layer | What It Does | Limitation |
|---|---|---|
| `.gitignore` | Prevents secrets from being tracked by Git | Does not stop local AI filesystem access |
| Tool-specific ignore files | Prevents AI tools from indexing/using specific files | Enforcement varies; some tools have known gaps |
| Encryption at rest | Files are ciphertext even if read | Plaintext exposed after local decryption |
| Pre-commit hooks | Catches secrets before they enter Git history | Only runs at commit time, not during editing |
| No secrets on disk | Most reliable — nothing to find | Requires infrastructure (secrets manager) |

Start with what you can implement today (`.gitignore` + tool-specific ignore files) and work toward the stronger controls (encryption, secrets managers) as your team's infrastructure supports them.

> The best configuration is the one your entire team actually uses. A perfect setup that only one developer follows is worse than a simple one everyone adopts.
