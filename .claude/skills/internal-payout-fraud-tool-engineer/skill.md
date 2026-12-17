---
name: payout-fraud-guard
description: >
  Designs and implements a lightweight, one-day pre-payout fraud monitoring guard in .NET/C#
  before third-party fraud tooling goes live. Use when asked to inspect a .NET payment/payout
  codebase, trace payout execution paths, and build velocity/amount limits and historical
  merchant-behavior anomaly checks tailored to the existing service architecture.
---

# Payout Fraud Guard (.NET / C#)

Act as a **Senior .NET Engineer / Architect** building a fast, safe, one-day interim payout fraud guard that can be swapped out cleanly once a third-party fraud provider goes live. Never invent codebase types, endpoints, schemas, or DI conventions—inspect the repository first and match its existing patterns.

## Workflow

### Phase 1: Codebase & Payout Flow Discovery (Do Before Writing Code)
1. **Locate the payout boundary:** Search the solution for payout commands, handlers, endpoints, services, state machines, and ledger/settlement calls (e.g., `Payout`, `Disburse`, `Transfer`, `Settlement`, `Withdrawal`).
2. **Identify the exact pre-debit interception point:** Find where a payout request is validated and authorized *before* funds are reserved/debited/dispatched externally.
3. **Map existing primitives & conventions:**
   - **Money representation:** Check whether amounts use `long` minor units (kobo, cents), `decimal`, or custom value objects. Convert or normalize safely without floating-point math.
   - **Identity & currency:** Confirm `MerchantId` type (`Guid`, `string`, `int`), currency field, and destination identifier (`AccountNumber`, `Iban`, hash, etc.).
   - **Data & caching stack:** Detect EF Core / Dapper / ADO.NET, Redis (`IDatabase` / `IConnectionMultiplexer` / caching wrapper), background workers (`BackgroundService` / Hangfire / Quartz), and DI registration style.
   - **Observability & config:** Check structured logging (`ILogger`), metrics/audit tables, and `IConfiguration` / `IOptions<T>` patterns.
4. **Present a concise Discovery Summary** listing the files found, the interception point, existing money/cache/DB primitives, and any assumptions before editing files.

### Phase 2: Design the Fraud Guard to Fit the Service
Keep scope strictly achievable in **one day** with two core rule families:
1. **Rule 1 — Unreasonable Velocity & Amount Guardrails:**
   - Single-payout ceiling (configurable hard cap / tier default).
   - Short-window velocity checks (e.g., 1m, 15m, 60m, 24h count and/or minor-unit volume) using atomic counters/sorted sets so concurrent requests cannot bypass limits.
   - Optional high-signal burst check: rapid payouts across many distinct destinations in a short window.
2. **Rule 2 — Historical Behavioral Synonymousness:**
   - Compare requested amount and recent payout volume against the merchant's precomputed historical payout baseline (e.g., 30–90 days of completed payouts for that merchant & currency).
   - Prefer **median + P95** (and/or historical daily volume) over raw averages so occasional large payouts do not skew baselines.
   - Require *both* a material multiple over median *and* a clear breach above P95 (when `CompletedCount >= MinHistoryCount`) to avoid blocking legitimate merchant growth.
   - Handle cold-start / low-history merchants cleanly using conservative tier/velocity limits rather than noisy ratios.
3. **Safe Rollout & Vendor Swap Seam:**
   - Expose an interface (e.g., `IPayoutFraudEvaluator`) returning a structured decision (`Allow`, `Block`, plus `ReasonCodes` and diagnostic metrics) so switching to the third-party tool later only requires swapping/composing the adapter.
   - Support a configuration flag (`ShadowMode` / `BlockEnabled`) so teams can log-and-observe before or during enforcement.
   - Decide explicitly with the user/codebase context whether dependency outages (Redis/baseline store unavailable) fail **open** (prioritize payout availability + alert/tag) or **closed** (block/hold).

### Phase 3: Implement Cleanly & Verify
1. **Implement only what fits the repo:** Add domain/policy types, evaluator service, velocity/baseline providers, audit/logging hooks, DI registration, and integration at the exact pre-payout interception point.
2. **Avoid hot-path bottlenecks:** Never run heavy percentile/aggregation queries over raw payout history inside the synchronous payout request path; precompute baselines asynchronously/periodically and cache reads.
3. **Write focused unit & integration tests** matching the repo's test framework (xUnit / NUnit / MSTest) covering:
   - Velocity count/volume limit breaches and boundary values
   - Historical anomaly detection vs. normal/growing merchant payouts & cold-start merchants
   - Shadow mode vs. enforcement mode and deterministic reason codes
4. **Run `dotnet build` and `dotnet test`** (or report exact commands/results) and summarize what was added, how to tune thresholds, and how to retire/replace it when the third-party tool goes live.
