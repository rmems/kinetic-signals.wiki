# Glossary

![Wiki hero](assets/hero-16x9.jpg)

| Term | Meaning here |
|------|--------------|
| **kinetic-signals** | This Rust crate — domain-agnostic streaming features |
| **Hurst exponent** | Long-memory / persistence measure |
| **Hawkes process** | Self-exciting point-process intensity model |
| **Surprise** | Log-ratio transition z-score anomaly metric |
| **VolEstimator** | Ring-buffer RMS of absolute log-returns |
| **Real** | Internal sealed numeric trait (`f32`/`f64`) |
| **shared_vectors** | Cross-language golden JSON fixtures |
| **SpikeStream.jl** | Sibling Julia spike-train extractor (not kinetic) |
| **Snapshot** | Versioned estimator checkpoint (`VolEstimatorSnapshot`, `EMASnapshot`, `SMASnapshot`); schema version `SNAPSHOT_SCHEMA_VERSION = 1` |
| **Restore** | `restore` / `from_snapshot` rebuild of an estimator; validates version, capacity, counts, finiteness and never mutates the destination on failure (`SnapshotError`) |
| **`_into` reuse** | Allocation-reusing `*_into` output APIs (`compute_surprise_sequence_into`, `compute_shannon_entropy_into`) that resize/overwrite a caller-owned `Vec` |
| **Non-finite sentinel** | Documented finite result produced for NaN/±Inf or otherwise ill-conditioned inputs instead of an accidental `NaN` |
| **SemVer contract** | Pre-1.0 Cargo/SemVer policy: patch = compatible fixes only, minor = any otherwise-breaking change; additions usually non-breaking with four exceptions (see [API Reference](API-Reference)) |


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*
