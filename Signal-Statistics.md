# Signal Statistics

![Wiki hero](assets/hero-16x9.jpg)

**Module:** `src/stats.rs`
**API:** `compute_signal_stats`, `SignalStats`

Batch high-order moments over an `f64` slice (two-pass style).

| Field | Meaning |
|-------|---------|
| `mean` | Arithmetic mean |
| `variance` | Population variance (m₂ / n, not Bessel-corrected) |
| `skewness` | Sample skewness (m₃ / σ³); `0.0` when variance is near zero |
| `kurtosis` | Excess kurtosis (m₄ / σ⁴ − 3); `0.0` for Gaussian or degenerate series |
| `count` | Number of samples used |

```rust
use kinetic_signals::compute_signal_stats;

let s = compute_signal_stats(&[1.0, 2.0, 3.0, 4.0]);
```

Empty slices, non-finite samples, or an overflowing second moment yield all
zeros with `count = 0`.

Fixture keys: `signal_stats`, `signal_stats_skewed`.


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*
