# Indicators

![Wiki hero](assets/hero-16x9.jpg)

**Module:** `src/indicators.rs`
**API:** `EMA`, `SMA`, `ZScore`

Lightweight streaming smoothers / normalizers.

| Type | Behavior |
|------|----------|
| `EMA` | Exponential moving average; α = 2 / (period + 1) |
| `SMA` | Fixed-capacity simple moving average (ring window) |
| `ZScore` | `ZScore::compute(value, mean, std_dev)` — (value − mean) / std, or `0.0` if `std_dev ≤ 1e-12`, any argument non-finite, or the quotient overflows |

```rust
use kinetic_signals::{EMA, SMA, ZScore};

let mut ema = EMA::new(10);
ema.update(1.0);                    // returns f64
let mut sma = SMA::new(5);
sma.update(1.0);                    // returns f64
let z = ZScore::compute(2.0, 0.0, 1.0);  // 2.0
```

- `EMA::update` / `SMA::update` ignore non-finite samples (state unchanged;
  return current value, `0` if uninitialized)
- `SMA::new(0)` succeeds; `update` becomes a no-op returning `0.0`
- `SMA::new` panics when `capacity > MAX_SNAPSHOT_CAPACITY` (`1_000_000`);
  snapshot restore enforces the same `0..=MAX_SNAPSHOT_CAPACITY` range
- EMA restore rejects smoothing factors outside `(0, 2]`
- All types are `Send + Sync`; mutation needs exclusive `&mut self` where applicable

## Snapshot / restore (0.5.0)

```rust
let snap = ema.snapshot();               // EMASnapshot
let mut resumed = EMA::from_snapshot(&snap).expect("valid snapshot");
ema.restore(&snap).expect("valid snapshot");
```

`SMA::snapshot()` stores the Welford-derived window sum. Same restore
validation contract as `VolEstimator` (schema version, capacity in
`0..=MAX_SNAPSHOT_CAPACITY`, finiteness, no mutation on failure).
`InvalidCapacity` display covers over-ceiling restores; capacity `0` is valid
(#84). See [API Reference](API-Reference) and [Architecture](Architecture).


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*

*Refreshed: October 14, 2026 · Wiki Keeper (Grok Bot) · Code reference: `9ccdb29` (main)*

*Refreshed: October 15, 2026 · Wiki Keeper (Grok Bot) · Code reference: `760995f` (main)*
