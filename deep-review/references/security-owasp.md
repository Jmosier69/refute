# Security angle — OWASP Top 10 anchored

Used by the `security` angle in all modes, and as the core of Mode D.

For every finding, state **both exploitability and impact**. "This is unsanitised" is not a
finding; "an authenticated low-privilege user can pass `X` here and read another tenant's rows"
is.

## A01 — Broken access control

Missing or wrong authorization on a new route or action. **Missing tenancy scoping** — a query
that filters by id but not by owner. IDOR: an identifier accepted from the request and trusted.
Privilege checks performed in the UI but not the server. Mass assignment reaching a role or
owner column.

## A02 — Cryptographic failures

Secrets in code, logs, error messages, or committed config. Weak or homemade crypto. Predictable
tokens. Passwords hashed with a fast algorithm. Sensitive data logged at info level. TLS
verification disabled.

## A03 — Injection

SQL and NoSQL injection, including inside raw expressions and `orderBy`/column names, which
parameterisation does not cover. Command injection via shell calls. Template injection. LDAP and
header injection. **Stored XSS from third-party content** — untrusted HTML written to a public
disk is stored XSS; it belongs on a private disk served through a controller.

## A04 — Insecure design

Missing rate limits on anything expensive or authentication-adjacent. No idempotency on an
operation that charges money. A trust boundary crossed without revalidation. Business logic that
assumes a client-side check held.

## A05 — Security misconfiguration

Debug enabled, verbose errors reaching users, permissive CORS, a public storage disk holding
non-public content, default credentials, an admin route without middleware, a new env var with an
unsafe default.

## A06 — Vulnerable components

New dependencies: unmaintained, known-vulnerable, or wildly over-scoped for the use. A pinned
version moved to a range.

## A07 — Identification and authentication failures

Session fixation, tokens that never expire, missing re-authentication on sensitive actions,
password reset that leaks account existence, 2FA bypassable via a secondary path, OAuth state
parameter missing.

## A08 — Software and data integrity failures

**Unsafe deserialization** of anything user-influenced. Unsigned webhook payloads trusted. An
update or import path that accepts arbitrary structure. CI or deploy config that pulls an
unpinned artifact.

## A09 — Logging and monitoring failures

A security-relevant action with no audit trail. Logs containing credentials, tokens, PII, or full
request bodies. An error path that returns success. Silent failure on an authorization check.

## A10 — Server-side request forgery

A URL taken from user input and fetched. Webhook or callback destinations not allow-listed.
Redirects to a user-supplied host. Metadata endpoints reachable from the app.

## Also check

- **Path traversal** — user input reaching a filesystem path
- **Race conditions with a security consequence** — TOCTOU on a permission check, double-spend on
  a credit ledger, concurrent redemption of a single-use token
- **Resource exhaustion** — unbounded loops, unpaginated queries, uncapped uploads, regex
  vulnerable to catastrophic backtracking

## Mode D depth

In security-only mode, do not stop at the diff. For each finding, trace the **full path from
untrusted input to the vulnerable sink**, and say which callers reach it. Report reachability
honestly: a vulnerable function nothing calls is a lower finding than one on a public route, and
saying so is part of the finding.
