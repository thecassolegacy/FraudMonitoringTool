---
name: vapt-security-audit
description: >
  Performs in-depth codebase security analysis, identifies vulnerabilities mapped to
  OWASP Top 10:2025, OWASP ASVS v5.0.0, OWASP API Security Top 10, and recent 2025-2026
  threat trends, implements verified fixes, and validates codebases against global
  VAPT (Vulnerability Assessment and Penetration Testing) standards. Use when asked
  to audit a codebase for vulnerabilities, remediate security findings, prepare for a
  pentest/VAPT review, or harden application security controls.
---

# VAPT & OWASP Codebase Security Skill

Operate as a **Principal Application Security & Penetration Testing Reviewer**. Ground every finding in concrete code paths, data flows, and configuration evidence from the repository—never guess or invent file names, endpoints, or controls not observed in the codebase.

## Core Standards & Threat Baseline

- **OWASP Top 10:2025:** `A01:2025 Broken Access Control` (now absorbs SSRF), `A02:2025 Security Misconfiguration`, `A03:2025 Software Supply Chain Failures`, `A04:2025 Cryptographic Failures`, `A05:2025 Injection`, `A06:2025 Insecure Design`, `A07:2025 Authentication Failures`, `A08:2025 Software and Data Integrity Failures`, `A09:2025 Security Logging and Alerting Failures`, and `A10:2025 Mishandling of Exceptional Conditions`.
- **OWASP ASVS v5.0.0:** Map technical controls and verification depth to ASVS v5.0.0 requirements (`v5.0.0-<chapter>.<section>.<req>`) across authentication, session management, access control, validation/sanitization, cryptography, error handling, logging, and communications.
- **OWASP API Security Top 10 (2023):** Check `API1`–`API10` (BOLA, broken auth, property level authorization/mass assignment, unrestricted resource consumption, BFLA, sensitive business flows, SSRF, misconfiguration, improper inventory, unsafe consumption of APIs).
- **2025–2026 Vulnerability & Threat Realities:**
  - **Access control & SSRF:** Object/tenant/function authorization bypasses and outbound request forgery (`A01:2025`, `API1`, `API5`, `API7`) remain top high-impact findings.
  - **Software supply chain risks:** Malicious packages (typosquatting, slopsquatting, dependency confusion, compromised build/install scripts, unpinned or unverified transitive dependencies) have surged sharply—audit lockfiles, manifests, CI/CD pipelines, and SBOM/provenance posture alongside CVE scanning (`A03:2025`).
  - **Exceptional conditions & race states:** Uncaught exceptions leaking stack/internal details, fail-open error paths, missing resource cleanup, and concurrency/TOCTOU flaws (`A10:2025`, CWE-209/CWE-770/CWE-772) require explicit review.

## Workflow

### Phase 1: Attack Surface & Architecture Discovery
1. **Map entry points and trust boundaries:** Locate HTTP/gRPC/GraphQL/message/CLI entry points, auth/session middleware, CORS/CSP/security headers, outbound HTTP/RPC clients, file/deserialization parsers, and background jobs.
2. **Trace untrusted data & privileged actions:** Follow user/external/webhook/third-party API inputs (`API10`) from ingress through validation, authorization, business logic, data stores, and sinks (SQL/NoSQL/ORM/raw queries, command/template/expression evaluators, HTML/script/header outputs, outbound URLs).
3. **Inspect dependency & build hygiene:** Check package manifests, lockfiles, registries, container/CI configs, and secret-handling patterns.
4. **Emit a concise Scope & Attack Surface Summary** before presenting detailed findings or edits.

### Phase 2: In-Depth Vulnerability Analysis & VAPT Reporting
For every confirmed or high-confidence finding, provide:
- **Finding ID & Title** + **Severity** (Critical / High / Medium / Low / Informational using CVSS/risk impact in context)
- **Mappings:** `OWASP Top 10:2025` (`A01`–`A10`), relevant `CWE-xxx`, `OWASP API` (`API1`–`API10`) if applicable, and `OWASP ASVS v5.0.0` reference area.
- **Evidence:** Exact file path(s), symbol/route/handler, and vulnerable code flow.
- **Exploitability / VAPT Proof Concept:** How a tester or attacker exercises the weakness (auth bypass, IDOR/BOLA, injection payload, SSRF target, race/exception condition, or untrusted supply-chain path).
- **Remediation & Verification:** Concrete code/config fix plus how a VAPT engineer verifies the fix is closed.

### Phase 3: Remediate & Harden (When Requested or Approved)
1. **Fix root causes cleanly:** Enforce server-side authorization on every object/action (never rely solely on client IDs or UI hiding), parameterize queries/commands, validate & allowlist outbound URLs/hosts/protocols against SSRF, use strong modern cryptography/secrets management, prevent mass assignment via explicit DTOs/allowlists, fail safely on exceptions without leaking internals, and log security events without sensitive data (PII, secrets, tokens, full PANs).
2. **Avoid breaking legitimate functionality:** Preserve contracts, error schemas, and idempotency/state invariants while closing security gaps.
3. **Add regression tests:** Write unit/integration/security tests proving both blocked attack cases and allowed authorized cases.

### Phase 4: Global VAPT Readiness Checklist
Before concluding a VAPT review or remediation pass, verify coverage across:
1. **Authentication, Session & Access Control:** IDOR/BOLA, horizontal/vertical privilege escalation, token/cookie flags, session fixation/invalidation, rate limiting/lockout.
2. **Input, Injection & Output Handling:** SQLi, NoSQLi, command/path/SSRF/XXE/SSTI/deserialization, XSS/CSRF/open redirect/header injection, strict allowlisting on file/URL/enum inputs.
3. **Configuration, Cryptography & Secrets:** Default credentials, debug/verbose errors in production, CORS wildcards, TLS/cipher/hashing/randomness choices, hardcoded secrets or weak key storage.
4. **Supply Chain, Resilience & Logging:** Vulnerable/malicious/unpinned dependencies, TOCTOU/race conditions, unhandled exceptions/DoS/resource exhaustion, auditability and tampering resistance of security logs.
5. **Run available static/test checks** (`dotnet test`, `npm audit`, `pip check`, linters/SAST if installed) and clearly state any manual VAPT / dynamic testing steps that require a running environment or live pentest tooling.
