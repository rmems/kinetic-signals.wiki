# kinetic-signals

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Streaming feature extraction for high-velocity stochastic signals.**

**Version:** 0.4.0 | **Edition:** 2024 | **MSRV:** 1.85 | **License:** MIT OR Apache-2.0

Domain-agnostic Rust crate for streaming statistics, long-memory estimates, point-process intensity, and anomaly metrics. Zero required runtime dependencies; optional `sentry` feature.

**Not** a spike-train analyzer, financial domain adapter, or SNN runtime — those live in consumer crates.

## Features

| Module | Capability |
|--------|------------|
| Hurst | Long-memory / persistence (R/S) |
| Hawkes | Self-exciting intensity (batch + streaming) |
| Surprise | Log-ratio z-score anomaly detection |
| Volatility | Rolling RMS via `VolEstimator` |
| Entropy | Shannon entropy |
| Indicators | EMA, SMA, Z-score |
| Stats | Mean, variance, skewness, excess kurtosis |

## Public API (crate root)

| Symbol | Role |
|--------|------|
| `compute_hurst` | Hurst exponent |
| `compute_hawkes` / `compute_hawkes_streaming` | Hawkes intensity |
| `compute_surprise` / `compute_surprise_sequence` / `detect_anomaly` | Surprise |
| `VolEstimator` | Rolling RMS volatility |
| `compute_shannon_entropy` | Entropy |
| `EMA` / `SMA` / `ZScore` | Indicators |
| `compute_signal_stats` | Batch moments |
| `init_sentry` | Optional (`features = ["sentry"]`) |
| `prelude` | Re-export convenience module |

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Wiki map + Cubic outline |
| [Getting Started](Getting-Started) | Install and examples |
| [Architecture](Architecture) | Design and modules |
| [Ecosystem Boundaries](Ecosystem-Boundaries) | Owns vs siblings (LIM-9) |
| [API Reference](API-Reference) | Public symbols |
| [Hurst](Hurst) | Long memory |
| [Hawkes](Hawkes) | Point-process intensity |
| [Surprise](Surprise) | Anomaly z-scores |
| [Volatility](Volatility) | RMS estimator |
| [Entropy](Entropy) | Shannon entropy |
| [Indicators](Indicators) | EMA / SMA / ZScore |
| [Signal Statistics](Signal-Statistics) | Moments |
| [Cross-Language Parity](Cross-Language-Parity) | SpikeStream fixtures |
| [Testing](Testing) | Suite and fixtures |
| [CI and Quality](CI-and-Quality) | Workflows |
| [Sentry](Sentry) | Optional monitoring |
| [Ecosystem](Ecosystem) | Related repos |
| [Glossary](Glossary) | Terms |

## Quick start

```toml
[dependencies]
kinetic-signals = { git = "https://github.com/Limen-Neural/kinetic-signals" }
```

```rust
use kinetic_signals::{
    compute_hurst, compute_hawkes, compute_surprise, detect_anomaly,
    hawkes::HawkesParams, surprise::SurpriseParams, VolEstimator,
};

let h = compute_hurst(&[1.0, 2.0, 3.0, 4.0, 5.0]);
let hawkes = compute_hawkes(&[0.0, 0.01, 0.02, 0.1, 0.5], &HawkesParams::default());
let s = compute_surprise(150.0, 100.0, &SurpriseParams::default());
let _ = (h, hawkes, s, detect_anomaly(&s, &SurpriseParams::default()));

let mut vol = VolEstimator::new(64);
vol.push(0.01);
let _ = vol.rms();
```

## Docs

- In-repo: [docs/boundary-matrix.md](https://github.com/Limen-Neural/kinetic-signals/blob/main/docs/boundary-matrix.md)
- Cubic AI wiki: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)

## License

Dual-licensed under MIT or Apache-2.0 at your option.


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

