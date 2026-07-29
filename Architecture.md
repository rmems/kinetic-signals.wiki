# Architecture

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Design principles

- **Domain-agnostic** — no finance- or spike-specific types  
- **Zero required deps** — optional `sentry` only  
- **Streaming-friendly** — O(1) paths where possible (`compute_hawkes_streaming`, ring-buffer vol, indicators)  
- **Thread-safe surface** — public types asserted `Send + Sync` in `lib.rs`  
- **Generic numerics** — `Real` trait (internal) for `f32`/`f64` on Hurst / surprise  

## Module map

```text
kinetic-signals/
├── src/
│   ├── lib.rs           # re-exports, init_sentry, prelude, Send+Sync assert
│   ├── real.rs          # private Real trait
│   ├── hurst.rs
│   ├── hawkes.rs
│   ├── surprise.rs
│   ├── volatility.rs
│   ├── entropy.rs
│   ├── indicators.rs
│   └── stats.rs
├── tests/
│   ├── fixtures/shared_vectors.json
│   ├── cross_language_ranges.rs
│   └── *_fixture_vectors.rs
├── docs/
│   ├── boundary-matrix.md
│   └── sentry.md
└── .github/workflows/
```

## Batch vs streaming

| Style | Examples |
|-------|----------|
| Stateless batch | `compute_hurst`, `compute_hawkes`, `compute_signal_stats`, `compute_shannon_entropy` |
| Stateful / streaming | `VolEstimator`, `EMA`/`SMA`, `compute_hawkes_streaming`, `compute_surprise_sequence` |

## Related

- [Ecosystem Boundaries](Ecosystem-Boundaries)
- [API Reference](API-Reference)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

