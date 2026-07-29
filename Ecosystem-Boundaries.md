# Ecosystem Boundaries

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Canonical detail: [docs/boundary-matrix.md](https://github.com/Limen-Neural/kinetic-signals/blob/main/docs/boundary-matrix.md) (LIM-9 / GH #10).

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

## Does not own

| Area | Owner |
|------|--------|
| Spike-train ISI / PSTH / raster | [SpikeStream.jl](https://github.com/Limen-Neural/SpikeStream.jl) |
| SNN runtime / neuron models | neuromod |
| Financial adapters / PnL / Greeks | DendriteTrader.jl / metabolic-ledger |
| Hardware acquisition | silicon-bridge |
| Supervisory orchestration | brainstem-daemon |
| Domain anomaly **policies** | Application layer |

## Dependencies

| Kind | Crates |
|------|--------|
| Allowed runtime | none by default; `sentry` optional |
| Forbidden by design | neuromod (leaf crate), SpikeStream bindings, heavy ML, domain finance crates |

## Cross-repo handoff

| Consumer | Integration |
|----------|-------------|
| SpikeStream.jl | Kinetic features live **here**; SpikeStream owns spike-train features only. Shared fixtures: `tests/fixtures/shared_vectors.json` |
| neuromod | May re-export primitives; no hard dep on neuromod from this crate |
| DendriteTrader.jl | Domain adapter uses surprise/vol here; policy stays there |

## Thread-safety

All public types are `Send + Sync`. Stateful types (`VolEstimator`, indicators) need `&mut self` for updates.


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

