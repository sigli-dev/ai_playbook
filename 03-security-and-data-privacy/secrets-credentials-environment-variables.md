# Secrets, Credentials & Environment Variables

> Secrets must never appear in AI prompts or AI-generated examples.

This rule has no exceptions, no grey areas, and no "just this once."

## What Counts as a Secret

Anything that grants access to a system or identifies a protected resource:

- `.env` files and their contents
- AWS credentials and access keys
- OAuth tokens and refresh tokens
- Database connection strings
- Internal URLs with embedded tokens
- API keys (even "test" keys that hit real infrastructure)
- SSH keys and certificates
- Service account credentials

## How Secrets End Up in Prompts

It rarely happens on purpose. Common patterns include:

- **Copy-pasting a config file** to ask "why isn't this working?"
- **Including a full `.env`** alongside code for context
- **Sharing a curl command** that contains an Authorization header
- **Pasting a log snippet** that includes a connection string
- **Sharing a docker-compose file** with hardcoded credentials

The risk is not malicious intent — it's habit and speed. AI workflows encourage fast copy-paste, and that is exactly when secrets slip through.

## Safe Alternatives

Instead of sharing real values, use these approaches:

### Use Placeholders

```bash
# Instead of this:
DATABASE_URL=postgres://admin:s3cretP@ss@prod-db.internal:5432/myapp

# Share this:
DATABASE_URL=postgres://<USER>:<PASSWORD>@<HOST>:<PORT>/<DATABASE>
```

### Use Fake Values

```yaml
# Instead of real credentials:
api_key: "sk-test-FAKE-VALUE-FOR-EXAMPLE-ONLY"
aws_access_key_id: "AKIAIOSFODNN7EXAMPLE"
```

### Describe the Behavior

Instead of pasting a config, describe what it does:

> "I have a database connection configured with SSL enabled, connecting to a PostgreSQL instance on port 5432. The connection fails with a timeout after 30 seconds."

This gives the AI everything it needs without exposing anything sensitive.

## What to Do If You Accidentally Share a Secret

1. **Assume it is compromised** — do not hope it wasn't logged
2. **Rotate the credential immediately** — generate a new key/token/password
3. **Report the incident** — follow the process in [Incident Response](incident-response.md)
4. **Review the scope** — determine what the credential had access to
5. **Document the rotation** — confirm the old credential is revoked
