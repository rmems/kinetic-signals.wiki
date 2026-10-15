# Getting Started

![Wiki hero](assets/hero-16x9.jpg)

## Install

`kinetic-signals 0.4.0` is published on crates.io; `0.5.0` is on `main` until
publication completes (verified 2026-09-16):

```toml
[dependencies]
# released version:
kinetic-signals = "0.4"
# or track main for the 0.5.0 APIs:
# kinetic-signals = { git = "https://github.com/rmems/kinetic-signals" }
```

Optional serde support (serializes the snapshot types):

```toml
kinetic-signals = { version = "0.5", features = ["serde"] }
serde_json = "1"
```

From a clone:

```bash
cd kinetic-signals
cargo build
cargo test --all-features
```

**MSRV:** Rust ≥ 1.98.1 (edition 2024; `rust-version = "1.98.1"` in `Cargo.toml`). Development and CI pin Rust **1.99.0** via `rust-toolchain.toml` (RM-2052 / #82); the MSRV job still runs `cargo +1.98.1 check`.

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

// Snapshot / restore — checkpoint and resume a rolling window
let snap = vol.snapshot();
let mut resumed = VolEstimator::from_snapshot(&snap).expect("valid snapshot");
resumed.push(0.015);

// Allocation-reusing sequence output (no per-call Vec)
let mut out = Vec::new();
compute_surprise_sequence_into(&[100.0, 101.0, 102.0], &params, &mut out);

// Indicators
let mut ema = EMA::new(10);
ema.update(1.0);
let mut sma = SMA::new(5);
sma.update(1.0);

// Stats / entropy
let stats = compute_signal_stats(&[1.0, 2.0, 3.0, 4.0]);
let ent = compute_shannon_entropy(&[1.0, 2.0, 3.0, 2.0, 1.0], 8);
let _ = (hr, stats, ent, ema, sma, ZScore::compute(2.0, 0.0, 1.0));
```

## Upgrading

- From **v0.4.x**: snapshot/restore, `*_into`, and `surprise_sequence_len` are
  additive for callers that stay within capacity ceilings. Intentional 0.5.0
  breaks: `VolEstimator::new` / `SMA::new` panic when
  `capacity > MAX_SNAPSHOT_CAPACITY` (`1_000_000`); entropy rejects
  `bins > MAX_ENTROPY_BINS` with the zeroed sentinel. See CHANGELOG Breaking.
- From a **pre-release** build: remove `features = ["sentry"]` and any
  `init_sentry()` calls; observability setup belongs in the consuming
  application.

## Next

- [API Reference](API-Reference)
- [Ecosystem Boundaries](Ecosystem-Boundaries)
- [Cross-Language Parity](Cross-Language-Parity)


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*

*Refreshed: October 15, 2026 · Wiki Keeper (Grok Bot) · Code reference: `760995f` (main)*
