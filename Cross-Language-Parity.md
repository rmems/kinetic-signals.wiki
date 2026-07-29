# Cross-Language Parity

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

SpikeStream.jl owns **spike-train** features; kinetic-signals owns **continuous / kinetic** features. Parity is enforced with shared JSON goldens (LIM-31 / LIM-201).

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

SpikeStream does **not** FFI this crate today — consume each API in its language, or bridge at the app layer. See SpikeStream wiki [Architecture](https://github.com/Limen-Neural/SpikeStream.jl/wiki/Architecture).


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

