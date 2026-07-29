# Entropy

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Module:** `src/entropy.rs`  
**API:** `compute_shannon_entropy`, `EntropyResult`

Shannon entropy over a histogram of a real-valued sample.

```rust
use kinetic_signals::compute_shannon_entropy;

let r = compute_shannon_entropy(&[1.0, 2.0, 3.0, 2.0, 1.0], 8);
// r entropy fields…
```

Fixture key: `entropy`.


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

