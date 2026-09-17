# Ecosystem Boundaries

![Wiki hero](assets/hero-16x9.jpg)

Canonical detail: [docs/boundary-matrix.md](https://github.com/rmems/kinetic-signals/blob/main/docs/boundary-matrix.md).

## Owns

| Area | What |
|------|------|
| Hurst exponent | Long-memory / persistence |
| Hawkes process | Self-exciting intensity |
| Surprise | Log-ratio z-score anomalies |
| Volatility | Rolling RMS |
| Shannon entropy | Complexity |
| Indicators | EMA, SMA, Z-score |
| Signal stats | High-order moments |
| Estimator checkpoints | Snapshot / restore for `VolEstimator`, `EMA`, `SMA` |

## Does not own

| Area | Owner |
|------|-------|
| Spike-train ISI / PSTH / raster | [SpikeStream.jl](https://github.com/rmems/SpikeStream.jl) |
| SNN runtime / neuron models | neuromod |
| Financial adapters / PnL / Greeks | DendriteTrader.jl / metabolic-ledger |
| Hardware acquisition | [silicon-bridge](https://github.com/rmems/silicon-bridge) |
| Supervisory orchestration | brainstem-daemon |
| Domain anomaly **policies** | Application layer |
| Observability / telemetry clients | Application layer (crate is signal extraction only) |

## Dependencies

| Kind | Crates |
|------|--------|
| Allowed runtime | none by default; `serde` optional (snapshot serialization) |
| Forbidden by design | neuromod (leaf crate), SpikeStream bindings, heavy ML, domain finance crates |

## Cross-repo handoff

| Consumer | Integration |
|----------|-------------|
| SpikeStream.jl | Kinetic features live **here**; SpikeStream owns spike-train features only. Shared fixtures: `tests/fixtures/shared_vectors.json` |
| neuromod | May re-export primitives; no hard dep on neuromod from this crate |
| DendriteTrader.jl | Domain adapter uses surprise/vol here; policy stays there |

## Thread-safety

All public types are `Send + Sync` (compile-time asserted in `src/lib.rs`).
Stateful types (`VolEstimator`, indicators) need `&mut self` for updates.


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*
