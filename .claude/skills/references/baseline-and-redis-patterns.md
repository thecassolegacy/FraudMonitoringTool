# Reference Patterns for .NET Payout Fraud Guard

## Atomic Redis Velocity Tracking
- Key per merchant, currency, and window (or a sorted set `ZSET` scored by Unix timestamp/ticks with `PayoutId` members and TTL cleanup).
- Evaluate + record atomically (via Lua script or conditional pipeline) so two concurrent requests do not both slip under a count/volume cap.
- Decide clearly whether counters track *initiated/reserved* payouts or *accepted/completed* payouts, and keep keys scoped by `(MerchantId, Currency)`.

## Precomputing Merchant Baselines
- Aggregate *completed/settled* payouts per `(MerchantId, Currency)` over a rolling lookback window (e.g., 30–90 days) via a scheduled job or SQL/warehouse rollup.
- Store: `CompletedCount`, `MedianMinor`, `P95Minor`, `MaxMinor`, `AvgDailyVolumeMinor`, `LastUpdatedUtc`.
- Cache baseline lookups in memory/Redis with a short TTL and invalidate or refresh on schedule.

## Cutover to Third-Party Fraud Tool
- Keep `IPayoutFraudEvaluator` (or `IPayoutFraudService`) narrow and transport-agnostic.
- When the third-party tool is ready:
  1. Run a dual-evaluation / shadow comparison if needed.
  2. Implement `ThirdPartyPayoutFraudService : IPayoutFraudService` mapping vendor risk scores/actions to the same decision & reason-code contract.
  3. Decommission internal velocity/baseline jobs once traffic is verified.
