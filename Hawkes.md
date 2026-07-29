# Hawkes

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Module:** `src/hawkes.rs`  
**API:** `compute_hawkes`, `compute_hawkes_streaming`, `HawkesParams`, `HawkesResult`

Self-exciting point-process intensity estimation.

## Parameters (`HawkesParams`)

| Field | Role | Typical default |
|-------|------|-----------------|
| `mu` | Baseline intensity | 0.1 |
| `alpha` | Excitation amplitude | 0.5 |
| `beta` | Exponential decay rate | 1.0 |

Use `HawkesParams::default()` for the library defaults.

## Batch

```rust
use kinetic_signals::{compute_hawkes, HawkesParams};

let events = vec![0.0, 0.01, 0.02, 0.1, 0.5]; // event times
let r = compute_hawkes(&events, &HawkesParams::default());
// r.intensity, …
```

## Streaming (O(1) per event)

```rust
use kinetic_signals::{compute_hawkes_streaming, HawkesParams};

let params = HawkesParams::default();
// maintain (last_t, decay_sum) across events
// let (intensity, new_decay_sum) = compute_hawkes_streaming(t, last_t, decay_sum, &params);
```

Fixture keys: `hawkes`, `hawkes_streaming`, `hawkes_streaming_*` in `shared_vectors.json`.


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

