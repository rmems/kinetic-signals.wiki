# Cross-Language Parity

![Wiki hero](assets/hero-16x9.jpg)

SpikeStream.jl owns **spike-train** features; kinetic-signals owns **continuous / kinetic** features. Parity is enforced with shared JSON goldens.

## Fixture

```text
tests/fixtures/shared_vectors.json
```

Keys include (non-exhaustive): `hurst`, `hawkes`, `hawkes_streaming*`, `surprise*`, `entropy`, `volatility`, `signal_stats*`.

## Tests

| File | Focus |
|------|--------|
| `tests/cross_language_ranges.rs` | Hurst / entropy / volatility + inventory |
| `tests/*_fixture_vectors.rs` | Domain fixture suites |
| `tests/common/` | Tolerances / assert helpers |

SpikeStream does **not** FFI this crate today — consume each API in its language, or bridge at the app layer. See SpikeStream wiki [Architecture](https://github.com/rmems/SpikeStream.jl/wiki/Architecture).

Non-finite sentinel behavior is Rust-side only: the shared goldens cover
finite fixture histories, and sentinel cases never change golden outputs.


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*
