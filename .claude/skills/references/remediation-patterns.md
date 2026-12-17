# High-Signal Remediation Patterns

## Authorization & SSRF (`A01:2025`)
- Scope every entity query and mutation by the authenticated principal/tenant/ownership predicate on the server side.
- For outbound HTTP calls taking URLs or hosts: parse strictly, enforce `https` (unless explicitly justified), resolve/block loopback, link-local, RFC1918/private IP ranges, and cloud metadata endpoints (`169.254.169.254`), and disable unintended redirects.

## Injection & Input Validation (`A05:2025`, `API3`)
- Use parameterized queries/prepared statements everywhere; never interpolate untrusted input into raw SQL, shell commands, or dynamic code/expression strings.
- Bind requests to explicit input DTOs/models rather than raw domain/database entities to prevent mass assignment (`API3`).
- Validate format, length, range, and allowlisted values at the boundary; encode output contextually.

## Exceptional Conditions, Secrets & Logging (`A02`, `A04`, `A09`, `A10:2025`)
- Return generic, safe error responses to callers while logging correlation IDs and structured details internally; scrub tokens, passwords, keys, and sensitive PII from logs.
- Load secrets from environment/secret stores—never commit credentials or signing keys to source control.
- Ensure `try`/`finally` or `using` / async disposal releases resources and handles cancellation/timeouts cleanly without failing open on security checks.
