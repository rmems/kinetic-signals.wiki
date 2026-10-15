# Hawkes

![Wiki hero](assets/hero-16x9.jpg)

**Module:** `src/hawkes.rs`
**API:** `compute_hawkes`, `compute_hawkes_streaming`, `HawkesParams`, `HawkesResult`

Self-exciting point-process intensity estimation.

## Parameters (`HawkesParams`)

| Field | Role | Default |
|-------|------|---------|
| `mu` | Baseline intensity | 0.1 |
| `alpha` | Excitation amplitude | 0.5 |
| `beta` | Exponential decay rate | 1.0 |
| `dt` | Reference time step | 0.001 |

`beta >= 0` is the accepted contract. `beta == 0` (including `-0.0`) is the
non-decaying limit: the decay factor is exactly `1.0`, so excitation
accumulates without decaying, even across very large finite gaps. Batch and
streaming share one decay-factor helper, so they agree on this case
(covered by `tests/hawkes_zero_decay.rs`).

## Batch

```rust
use kinetic_signals::{compute_hawkes, HawkesParams};

let events = vec![0.0, 0.01, 0.02, 0.1, 0.5]; // event times
let r = compute_hawkes(&events, &HawkesParams::default());
// r.event_count, r.intensity, r.avg_excitation, …
```

## Streaming (O(1) per event)

```rust
use kinetic_signals::{compute_hawkes_streaming, HawkesParams};

let params = HawkesParams::default();
// maintain (last_t, decay_sum) across events:
let (intensity, new_decay_sum) =
    compute_hawkes_streaming(_prev_intensity, t, last_t, &params, decay_sum);
```

Backwards ticks (`new_event_time < last_event_time`) are ignored (decay
history kept); non-finite time, `decay_sum`, or params yield `(μ, decay_sum)`
with non-finite fields replaced by `0`.

Fixture keys: `hawkes`, `hawkes_streaming`, `hawkes_streaming_*` in `shared_vectors.json`.


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*

*Refreshed: October 14, 2026 · Wiki Keeper (Grok Bot) · Code reference: `9ccdb29` (main)*
