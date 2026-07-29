# API Reference

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Grounded in `main` @ `b00a35a` / `src/lib.rs` re-exports.

## Crate root exports

```rust
// modules
entropy, hawkes, hurst, indicators, stats, surprise, volatility, prelude

// functions / types
compute_hurst, HurstResult
compute_hawkes, compute_hawkes_streaming, HawkesParams, HawkesResult
compute_surprise, compute_surprise_sequence, detect_anomaly,
    SurpriseParams, SurpriseResult
VolEstimator
compute_shannon_entropy, EntropyResult
EMA, SMA, ZScore
compute_signal_stats, SignalStats

// optional
#[cfg(feature = "sentry")]
init_sentry() -> Option<sentry::ClientInitGuard>
```

## Numeric conventions

| Area | Type |
|------|------|
| Most batch APIs | `f64` slices / params |
| `compute_hurst` / surprise family | Generic over `Real` (`f32` / `f64`) |
| `VolEstimator` | `f32` absolute log-returns in, RMS out |

## Performance notes (README / rustdoc)

| Op | Ballpark (Ryzen 9 9950X) |
|----|---------------------------|
| Surprise | ~100 ns |
| Hawkes (10 events) | ~5 μs |
| Hurst (100 samples) | ~50 μs |

Release profile: `opt-level = 3`, LTO, single codegen unit.

## Features

| Feature | Default | Effect |
|---------|---------|--------|
| *(none)* | yes | Zero runtime deps |
| `sentry` | off | `init_sentry` + sentry crate |

## See also

- [Hurst](Hurst), [Hawkes](Hawkes), [Surprise](Surprise), [Volatility](Volatility)
- [Cross-Language Parity](Cross-Language-Parity)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

