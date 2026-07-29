# Signal Statistics

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Module:** `src/stats.rs`  
**API:** `compute_signal_stats`, `SignalStats`

Batch high-order moments over an `f64` slice (two-pass style).

| Field | Meaning |
|-------|---------|
| `mean` | Arithmetic mean |
| `variance` | Population variance |
| `skewness` | Sample skewness |
| `kurtosis` | Excess kurtosis |

```rust
use kinetic_signals::compute_signal_stats;

let s = compute_signal_stats(&[1.0, 2.0, 3.0, 4.0]);
```

Fixture keys: `signal_stats`, `signal_stats_skewed`.


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

