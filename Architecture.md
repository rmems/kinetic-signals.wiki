# Architecture

![Wiki hero](assets/hero-16x9.jpg)

## Design principles

- **Domain-agnostic** — no finance- or spike-specific types
- **Zero required deps** — optional `serde` feature only (snapshot serialization)
- **Streaming-friendly** — O(1) paths where possible (`compute_hawkes_streaming`, ring-buffer vol, indicators)
- **Thread-safe surface** — public types asserted `Send + Sync` in `lib.rs`
- **Generic numerics** — sealed private `Real` trait (`f32`/`f64`) for Hurst / surprise
- **Numeric honesty** — non-finite inputs produce documented finite sentinels, never accidental `NaN` (see [API Reference](API-Reference))

## Module map

```text
kinetic-signals/
├── src/
│   ├── lib.rs           # re-exports, prelude, Send+Sync assert
│   ├── real.rs          # private Real trait (f32/f64)
│   ├── numeric.rs       # finite_or_zero, stable_mean helpers
│   ├── hurst.rs
│   ├── hawkes.rs
│   ├── surprise.rs      # compute_*_into reuse core
│   ├── volatility.rs    # VolEstimator + snapshots
│   ├── entropy.rs       # compute_*_into reuse core
│   ├── indicators.rs    # EMA / SMA + snapshots
│   ├── stats.rs
│   └── snapshot.rs      # SnapshotError, schema-v1 contract, restore validation
├── tests/
│   ├── fixtures/shared_vectors.json
│   ├── fixtures/snapshot_v1_frozen.json
│   ├── fixtures/snapshot_replay.json
│   ├── cross_language_ranges.rs
│   ├── snapshot.rs
│   ├── snapshot_v1_frozen.rs
│   ├── output_reuse.rs
│   ├── numeric_hardening.rs
│   └── *_fixture_vectors.rs
├── docs/
│   ├── boundary-matrix.md
│   └── release-evidence-0.5.0.md
├── scripts/
│   └── verify_package.sh
└── .github/workflows/
```

```mermaid
flowchart LR
    S[finite samples / event times] --> B[Stateless batch<br/>compute_hurst · compute_hawkes<br/>compute_signal_stats · compute_shannon_entropy]
    S --> E[Streaming estimators<br/>VolEstimator · EMA · SMA<br/>compute_hawkes_streaming]
    B --> INTO[*_into cores<br/>caller-owned Vec reuse]
    INTO --> W[allocating wrappers<br/>compute_surprise_sequence · compute_shannon_entropy]
    E -->|snapshot()| SN[*Snapshot<br/>schema v1]
    SN -->|validate then restore / from_snapshot| E
    SN -.optional serde feature.-> SER[serialized checkpoint]
```

## Batch vs streaming

| Style | Examples |
|-------|----------|
| Stateless batch | `compute_hurst`, `compute_hawkes`, `compute_signal_stats`, `compute_shannon_entropy` |
| Stateful / streaming | `VolEstimator`, `EMA`/`SMA`, `compute_hawkes_streaming`, `compute_surprise_sequence` |

## Schema-v1 persistence (#79, #83)

`src/snapshot.rs` documents the 0.5.x checkpoint contract (`SNAPSHOT_SCHEMA_VERSION = 1`):

- All **0.5.x** patch releases keep reading valid v1 checkpoints and the
  continuation guarantee. A breaking snapshot edit bumps
  `SNAPSHOT_SCHEMA_VERSION` and requires a breaking crate release (add /
  remove / rename / retype a field, change state ordering/meaning, or change
  validation so valid v1 state is rejected or continues outside the
  guarantee). Rejecting state already invalid under v1 does not need a bump.
  No v2 or automatic migration is defined.
- Optional `serde` derives are **format-agnostic** — not a canonical JSON or
  permanent codec byte promise. Applications own codec choice and should keep
  producer crate version, estimator type, and codec metadata separately.
  Schema-v1 writers must emit only the defined fields.
- **Decode ≠ validate.** Codec failures (missing fields, wrong types) are
  codec errors, not `SnapshotError`. After a successful decode, restore still
  validates: wrong version → `IncompatibleVersion`; unsupported capacity →
  `InvalidCapacity`; bad lengths → `InvalidLength`; non-finite state →
  `NonFinite`; contradictory fields → `InconsistentState`. Failed restore
  never mutates the destination. `AllocationFailed` can appear while
  reserving a validated buffer.
- **Untrusted input:** decoding `samples` / `window` can allocate **before**
  validation. `MAX_SNAPSHOT_CAPACITY` bounds constructors and restore, not
  deserialization — bound transport/file reads separately.
- **Continuation:** for valid API-produced state, identical continuation
  inputs, and a codec round-trip that preserves numerical values, post-restore
  outputs match uninterrupted processing within absolute
  `RESTORE_OUTPUT_TOLERANCE` (`1e-6`). Portable persistence does not promise
  bit-identical results across crate/compiler/target or codec changes.

Capacity ranges shared by construction and restore: `VolEstimator`
`1..=MAX_SNAPSHOT_CAPACITY`; `SMA` `0..=MAX_SNAPSHOT_CAPACITY` (zero is a
no-op). `SnapshotError::InvalidCapacity` display text is **"snapshot capacity
is outside the supported range"** (#84) — not "greater than zero" (SMA
capacity 0 is valid; over-ceiling restores also use this variant).

## Data flow (0.5.0)

Streaming estimators accept finite samples via `push`/`update` (non-finite
inputs are ignored) and expose two checkpointing surfaces:

1. **Snapshot / restore** — `snapshot()` captures a versioned
   `*Snapshot` struct; `restore(&snap)` or `from_snapshot(&snap)` rebuilds
   the estimator deterministically (validate-then-mutate: never mutates the
   destination on failure). Suitable for checkpointing long-running loops.
2. **Buffer reuse** — `compute_surprise_sequence_into` /
   `compute_shannon_entropy_into` write into caller-owned `Vec`s so hot loops
   allocate once and resize only when the window changes.

The allocating wrappers (`compute_surprise_sequence`,
`compute_shannon_entropy`) delegate to the same `*_into` core, so both paths
produce identical results.

## Related

- [Ecosystem Boundaries](Ecosystem-Boundaries)
- [API Reference](API-Reference)
- [CI and Quality](CI-and-Quality)

---

*Refreshed: October 15, 2026 · Wiki Keeper (Grok Bot) · Code reference: `760995f` (main)*
