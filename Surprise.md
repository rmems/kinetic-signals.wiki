# Surprise

![Wiki hero](assets/hero-16x9.jpg)

**Module:** `src/surprise.rs`
**API:** `compute_surprise`, `compute_surprise_sequence`, `detect_anomaly`, `SurpriseParams`, `SurpriseResult`, `surprise_sequence_len`, `compute_surprise_sequence_into`

Anomalous **transition** detection via normalized log-ratio z-scores between consecutive positive samples.

## Parameters (`SurpriseParams`)

| Field | Role | Default (`f64`) |
|-------|------|-----------------|
| `mu` | Expected drift | 0.0 |
| `sigma` | Per-unit-time volatility | 0.1 |
| `dt` | Time step | 0.001 |
| `threshold` | Anomaly \|z\| limit | 3.0 |

## Usage

```rust
use kinetic_signals::{compute_surprise, detect_anomaly, SurpriseParams};

let params = SurpriseParams::default();
let s = compute_surprise(150.0, 100.0, &params);
if detect_anomaly(&s, &params) {
    // s.z_score, surprise magnitude, …
}
```

Sequence helper: `compute_surprise_sequence` for multi-step series (incl. drift / non-default fixtures).

**Buffer reuse (0.5.0):** `compute_surprise_sequence_into(values, &params, &mut buf)`
writes into a caller-owned `Vec<SurpriseResult>`, resizing and overwriting
rather than allocating. Output length is `surprise_sequence_len(n)` =
`n.saturating_sub(1)`.

**Non-finite hardening:** non-finite or non-positive samples, non-finite
params, or `dt < 0` yield a zeroed result (`surprise = z_score = log_return = 0`);
`sigma ≤ 0` with valid positive samples keeps `log_return` but zeroes
`z_score`/`surprise`; `detect_anomaly` returns `false` on non-finite input.

Generic over `Real` (`f32`/`f64`). Fixture keys: `surprise`, `surprise_sequence*`.


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*
