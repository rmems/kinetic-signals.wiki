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

**Bins ceiling:** `bins` must be in `1..=MAX_ENTROPY_BINS`
(`MAX_ENTROPY_BINS = MAX_SNAPSHOT_CAPACITY = 1_000_000`, re-exported from the
crate root). A larger request is rejected before any allocation with the
zeroed sentinel (`bin_count == 0`), and `compute_shannon_entropy_into` clears
the caller buffer (capacity retained). The requested resolution is never
silently reduced.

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

*Refreshed: October 14, 2026 · Wiki Keeper (Grok Bot) · Code reference: `9ccdb29` (main)*
