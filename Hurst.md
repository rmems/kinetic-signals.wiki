# Hurst

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Module:** `src/hurst.rs`  
**API:** `compute_hurst`, `HurstResult`

Estimates long-term memory / persistence in a real-valued series (R/S-style method).

```rust
use kinetic_signals::compute_hurst;

let result = compute_hurst(&[1.0_f64, 2.0, 3.0, 4.0, 5.0]);
// result.h, result.is_persistent, …
```

- Generic over `Real` (`f32` / `f64`).  
- Batch / offline over a slice (not a streaming estimator).  
- Shared golden vectors: `tests/fixtures/shared_vectors.json` → `vectors.hurst`.

Related: [Cross-Language Parity](Cross-Language-Parity).


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

