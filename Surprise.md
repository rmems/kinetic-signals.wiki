# Surprise

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Module:** `src/surprise.rs`  
**API:** `compute_surprise`, `compute_surprise_sequence`, `detect_anomaly`, `SurpriseParams`, `SurpriseResult`

Anomalous **transition** detection via normalized log-ratio z-scores between consecutive positive samples.

## Parameters (`SurpriseParams`)

| Field | Role | Default (`f64`) |
|-------|------|-----------------|
| `mu` | Expected drift | 0.0 |
| `sigma` | Per-unit-time volatility | 0.1 |
| `dt` | Time step | 0.001 |
| `threshold` | Anomaly |z| limit | 3.0 |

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

Generic over `Real` (`f32`/`f64`). Fixture keys: `surprise`, `surprise_sequence*`.


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

