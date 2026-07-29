# Volatility

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Module:** `src/volatility.rs`  
**API:** `VolEstimator`

Rolling **RMS** volatility of absolute log-returns using a fixed-size ring buffer (streaming, allocation after construction).

```rust
use kinetic_signals::VolEstimator;

let mut vol = VolEstimator::new(64); // window capacity
vol.push(0.01_f32);                  // absolute log-return samples
vol.push(0.02);
let rms = vol.rms();                 // clamped RMS
```

- Input type: **`f32`**  
- Requires `&mut self` for `push`  
- Fixture key: `volatility` in `shared_vectors.json`


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

