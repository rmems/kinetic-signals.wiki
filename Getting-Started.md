# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

## Install

```toml
[dependencies]
kinetic-signals = { git = "https://github.com/Limen-Neural/kinetic-signals" }
# optional:
# kinetic-signals = { git = "https://github.com/Limen-Neural/kinetic-signals", features = ["sentry"] }
```

From a clone:

```bash
cd kinetic-signals
cargo build
cargo test --all-features
```

**MSRV:** Rust ≥ 1.85 (edition 2024).

## Minimal examples

```rust
use kinetic_signals::{
    compute_hurst, compute_hawkes, compute_surprise, detect_anomaly,
    compute_shannon_entropy, compute_signal_stats,
    hawkes::HawkesParams, surprise::SurpriseParams,
    VolEstimator, EMA, SMA, ZScore,
};

// Hurst
let h = compute_hurst(&[1.0_f64, 2.0, 3.0, 4.0, 5.0]);
println!("H = {:.3}, persistent = {}", h.h, h.is_persistent);

// Hawkes batch
let events = vec![0.0, 0.01, 0.02, 0.1, 0.5];
let hr = compute_hawkes(&events, &HawkesParams::default());

// Surprise
let params = SurpriseParams::default();
let surprise = compute_surprise(150.0, 100.0, &params);
if detect_anomaly(&surprise, &params) {
    println!("anomaly z = {:.2}", surprise.z_score);
}

// Volatility (f32 absolute log-returns)
let mut vol = VolEstimator::new(64);
vol.push(0.01);
vol.push(0.02);
let _ = vol.rms();

// Indicators
let mut ema = EMA::new(10);
ema.update(1.0);
let mut sma = SMA::new(5);
sma.update(1.0);

// Stats / entropy
let stats = compute_signal_stats(&[1.0, 2.0, 3.0, 4.0]);
let ent = compute_shannon_entropy(&[1.0, 2.0, 3.0, 2.0, 1.0], 8);
let _ = (hr, stats, ent, ema, sma, ZScore::new(0.0, 1.0));
```

## Demo

```bash
cargo run --example demo
```

## Next

- [API Reference](API-Reference)
- [Ecosystem Boundaries](Ecosystem-Boundaries)
- [Cross-Language Parity](Cross-Language-Parity)


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

