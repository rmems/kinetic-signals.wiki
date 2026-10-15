# kinetic-signals

[![DeepWiki](https://deepwiki.com/badge.svg)](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/kinetic-signals?branch=main)

![Wiki hero](assets/hero-16x9.jpg)

**Streaming feature extraction for high-velocity stochastic signals.**

**Version:** 0.5.0 | **Edition:** 2024 | **MSRV:** 1.98.1 | **Dev/CI toolchain:** 1.99.0 | **License:** MIT OR Apache-2.0

Domain-agnostic Rust crate for streaming statistics, long-memory estimates, point-process intensity, and anomaly metrics. Zero required runtime dependencies; optional `serde` feature serializes snapshots.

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
| Snapshot / restore | Versioned checkpoints for `VolEstimator`, `EMA`, `SMA` |
| Buffer reuse | `*_into` APIs write into caller-owned `Vec`s |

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
| `compute_surprise_sequence_into` / `compute_shannon_entropy_into` / `surprise_sequence_len` | Allocation-reusing output paths |
| `VolEstimator::snapshot` / `EMA::snapshot` / `SMA::snapshot`, `from_snapshot`, `restore` | Deterministic snapshot / restore |
| `SnapshotError`, `SNAPSHOT_SCHEMA_VERSION`, `RESTORE_OUTPUT_TOLERANCE`, `MAX_SNAPSHOT_CAPACITY` | Snapshot schema + error types |
| `MAX_ENTROPY_BINS` | Supported histogram `bins` ceiling for entropy |
| `prelude` | Re-export convenience module |

## Start Here

| Page | Description |
|------|-------------|
| [Overview](Overview) | Wiki map |
| [Getting Started](Getting-Started) | Install and examples |
| [Architecture](Architecture) | Design and modules |
| [Ecosystem Boundaries](Ecosystem-Boundaries) | Owns vs siblings |
| [API Reference](API-Reference) | Public symbols + stability policy |
| [Hurst](Hurst) | Long memory |
| [Hawkes](Hawkes) | Point-process intensity |
| [Surprise](Surprise) | Anomaly z-scores |
| [Volatility](Volatility) | RMS estimator + snapshots |
| [Entropy](Entropy) | Shannon entropy |
| [Indicators](Indicators) | EMA / SMA / ZScore + snapshots |
| [Signal Statistics](Signal-Statistics) | Moments |
| [Cross-Language Parity](Cross-Language-Parity) | SpikeStream fixtures |
| [Testing](Testing) | Suite and fixtures |
| [CI and Quality](CI-and-Quality) | Workflows |
| [Ecosystem](Ecosystem) | Related repos |
| [Glossary](Glossary) | Terms |

## Quick start

`kinetic-signals 0.4.0` is published on crates.io; 0.5.0 lives on `main` until
publication:

```toml
[dependencies]
# released version:
kinetic-signals = "0.4"
# or track main (0.5.0 features: snapshots, _into paths):
# kinetic-signals = { git = "https://github.com/rmems/kinetic-signals" }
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

- In-repo: [docs/boundary-matrix.md](https://github.com/rmems/kinetic-signals/blob/main/docs/boundary-matrix.md)
- Crate docs: [docs.rs/kinetic-signals](https://docs.rs/kinetic-signals)

## License

Dual-licensed under MIT or Apache-2.0 at your option.


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*

*Refreshed: October 15, 2026 · Wiki Keeper (Grok Bot) · Code reference: `760995f` (main)*
