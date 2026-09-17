# Entropy

![Wiki hero](assets/hero-16x9.jpg)

**Module:** `src/entropy.rs`
**API:** `compute_shannon_entropy`, `EntropyResult`, `compute_shannon_entropy_into`

Shannon entropy over a histogram of a real-valued sample.

```rust
use kinetic_signals::compute_shannon_entropy;

let r = compute_shannon_entropy(&[1.0, 2.0, 3.0, 2.0, 1.0], 8);
// r.shannon, r.bin_count, …
```

**Buffer reuse (0.5.0):** `compute_shannon_entropy_into(data, bins, &mut hist)`
writes the bin histogram into a caller-owned `Vec<usize>`, resizing and
overwriting rather than allocating. Output length is `bins` on a
non-degenerate input; the buffer is **cleared** on degenerate inputs
(`len < 2`, `bins == 0`, any non-finite sample, overflowed range).

Fixture key: `entropy`.


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*
