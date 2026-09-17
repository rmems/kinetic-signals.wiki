# Hurst

![Wiki hero](assets/hero-16x9.jpg)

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
- Ill-conditioned inputs (`len < 32`, non-finite samples, constant or
  near-constant windows, underdetermined log-log fit) yield the documented
  sentinel `h = 0.5` with both persistence flags `false`.
- Shared golden vectors: `tests/fixtures/shared_vectors.json` → `vectors.hurst`.

Related: [Cross-Language Parity](Cross-Language-Parity).


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*
