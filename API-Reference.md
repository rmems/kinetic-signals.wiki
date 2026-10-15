# API Reference

![Wiki hero](assets/hero-16x9.jpg)

Grounded in `main` @ `760995f` / `src/lib.rs` re-exports (v0.5.0).

## Crate root exports

```rust
// modules
entropy, hawkes, hurst, indicators, snapshot, stats, surprise, volatility, prelude
// private: numeric, real

// batch / streaming functions and types
compute_hurst, HurstResult
compute_hawkes, compute_hawkes_streaming, HawkesParams, HawkesResult
compute_surprise, compute_surprise_sequence, detect_anomaly,
    SurpriseParams, SurpriseResult, surprise_sequence_len
VolEstimator
compute_shannon_entropy, EntropyResult
EMA, SMA, ZScore
compute_signal_stats, SignalStats

// allocation-reusing output paths (see "Buffer reuse")
compute_surprise_sequence_into, compute_shannon_entropy_into

// deterministic snapshot / restore (see "Snapshot and restore")
VolEstimatorSnapshot, EMASnapshot, SMASnapshot, SnapshotError,
SNAPSHOT_SCHEMA_VERSION, RESTORE_OUTPUT_TOLERANCE, MAX_SNAPSHOT_CAPACITY
```

## Numeric conventions

| Area | Type |
|------|------|
| Most batch APIs | `f64` slices / params |
| `compute_hurst` / surprise family | Generic over private sealed `Real` (`f32` / `f64`) |
| `VolEstimator` | `f32` absolute log-returns in, RMS out |
| `ZScore::compute` | `f64` (associated function, not a method) |

## Snapshot and restore (#58)

Stateful streaming estimators (`VolEstimator`, `EMA`, `SMA`) expose
`snapshot()`, `restore(&snapshot)`, and `from_snapshot(&snapshot)`:

| Method | Shape |
|--------|-------|
| `VolEstimator::snapshot(&self) -> VolEstimatorSnapshot` | stores the physical ring (not oldest-first) so `f32` RMS order is preserved |
| `EMA::snapshot(&self) -> EMASnapshot` | exponential-state checkpoint |
| `SMA::snapshot(&self) -> SMASnapshot` | stores the Welford-derived window sum |
| `X::from_snapshot(&snap) -> Result<X, SnapshotError>` | constructor form of restore |
| `x.restore(&snap) -> Result<(), SnapshotError>` | in-place form; destination **never mutated on failure** |

Schema constants:

| Item | Value / role |
|------|--------------|
| `SNAPSHOT_SCHEMA_VERSION` | `1`; restore rejects any other version (`IncompatibleVersion`) |
| `RESTORE_OUTPUT_TOLERANCE` | `1e-6`; processing A→snapshot→restore→B matches continuous A+B within this bound |
| `MAX_SNAPSHOT_CAPACITY` | `1_000_000`; larger capacities are rejected |
| `SnapshotError` | `IncompatibleVersion`, `InvalidCapacity`, `InvalidLength`, `NonFinite`, `InconsistentState`, `AllocationFailed` |

`InvalidCapacity` display (#84): **"snapshot capacity is outside the supported
range"** (covers over-ceiling restores and zero volatility capacity; SMA
capacity `0` is a valid no-op and is not an error).

Restore validates schema version, window sizes, sample counts, and finiteness.
Non-finite `push`/`update` inputs are ignored by the live estimators and
therefore never appear in snapshots. Codec decode failures are separate from
`SnapshotError` — see the schema-v1 contract on [Architecture](Architecture)
(#79, #83).

Optional `serde` feature derives `Serialize` / `Deserialize` on the snapshot
types (pair with a format crate such as `serde_json` in the consuming
application).

```rust
use kinetic_signals::VolEstimator;

let mut vol = VolEstimator::new(64);
vol.push(0.01);
let snap = vol.snapshot();
let mut resumed = VolEstimator::from_snapshot(&snap).expect("valid snapshot");
resumed.push(0.015);
```

## Buffer reuse (`*_into` paths) (#59)

Hot telemetry loops can keep a caller-owned `Vec` and pass it to the `*_into`
APIs instead of allocating a new output per window. The allocating wrappers
delegate to the `*_into` core, so results are identical.

| Path | Allocating wrapper | Reuse API | Output length |
|------|--------------------|-----------|---------------|
| Surprise sequence | `compute_surprise_sequence` | `compute_surprise_sequence_into` | `surprise_sequence_len(n)` = `n.saturating_sub(1)` |
| Shannon entropy histogram | `compute_shannon_entropy` | `compute_shannon_entropy_into` | `bins` on a non-degenerate input; `0` otherwise |

**Overwrite / resize contract:** each `_into` call **resizes** the buffer to
the current window's output length (entropy **clears** on degenerate inputs),
then **overwrites** every slot. Capacity is never shrunk. A buffer whose
`capacity()` is already large enough performs **no output allocation** in
steady state.

**Aliasing:** the input slice and output `Vec` use different element types
(`f64`/`f32` vs `SurpriseResult`, or `f64` vs `usize`), so they cannot alias
in safe Rust. Inputs are read-only; only the caller buffer is written.

```rust
use kinetic_signals::{SurpriseParams, compute_surprise_sequence_into, surprise_sequence_len};

let params = SurpriseParams::default();
let window = [100.0, 100.5, 101.0, 100.8];
let mut out = Vec::with_capacity(surprise_sequence_len(window.len()));
compute_surprise_sequence_into(&window, &params, &mut out);
assert_eq!(out.len(), 3);
```

## Non-finite input hardening (#60)

Public numerical APIs expect finite inputs. Non-finite values (`NaN`, `±Inf`)
and other ill-conditioned cases produce a **documented finite sentinel**
rather than an accidental `NaN`:

| API | Invalid / ill-conditioned input | Behavior |
|-----|---------------------------------|----------|
| `compute_hurst` | `len < 32`, any non-finite sample, constant / near-constant windows, underdetermined log-log fit | `h = 0.5`, persistence flags `false` |
| `compute_hawkes` | empty history, any non-finite time or parameter, negative params, overflowed excitation sum | `event_count = 0`, `intensity = μ` (or `0` if `μ` non-finite), `avg_excitation = 0` |
| `compute_hawkes` | negative inter-event gap | empty-history sentinel |
| `compute_hawkes_streaming` | backwards tick | tick ignored; decay history kept |
| `compute_hawkes_streaming` | non-finite time, `decay_sum`, or parameters | non-finite fields replaced by `0`; finite decay history preserved |
| `compute_surprise` / `compute_surprise_sequence` | non-finite or non-positive sample, non-finite params, `dt < 0` | zeroed result; sequence length still `n - 1` |
| `detect_anomaly` | non-finite surprise or threshold | `false` |
| `compute_shannon_entropy` | `len < 2`, `bins == 0`, any non-finite sample, overflowed range | zeroed result (`bin_count = 0`) |
| `compute_signal_stats` | empty slice, non-finite sample, overflowing second moment | all zeros, `count = 0` |
| `VolEstimator::push` / `rms` | non-finite push; empty window | push ignored; empty `rms = 0`; output clamped to `[0, 1]` |
| `EMA::update` / `SMA::update` | non-finite sample | state unchanged; current value returned (`0` if uninitialized) |
| `VolEstimator::new` | `capacity == 0` | **panic** (`capacity must be > 0`) |
| `ZScore::compute` | non-finite argument, `std_dev ≤ 1e-12`, overflowing quotient | `0.0` |

Shared-vector goldens are unchanged: sentinels apply only to invalid or
degenerate inputs, not to the finite fixture histories.

## Pre-1.0 SemVer contract (#50)

The crate is pre-1.0 (`0.x.y`) and follows the Cargo/SemVer convention for
that stage:

- **Patch (`0.x.Y`)** — backwards-compatible fixes only: bug fixes, doc
  improvements, performance work, new tests. No public API changes.
- **Minor (`0.X.0`)** — anything that would be a breaking change post-1.0:
  removing or renaming a public item, changing a function signature,
  tightening a precondition, or changing a trait bound on a public generic
  function. Adding a *new* public function or struct is usually **not**
  breaking and may also ship in a minor bump.
- **Once 1.0.0 ships**, standard SemVer applies.

Four additions need the same compatibility review as a breaking change rather
than an automatic minor bump: an inherent method or a trait impl (can shadow a
downstream trait method or make method resolution ambiguous); a field on an
existing public struct (none of this crate's public structs are
`#[non_exhaustive]`, so a new field breaks downstream full struct literals);
any new item added to a module re-exported by `prelude` (glob re-exports can
collide with a downstream glob import of the same name); and an inherent
method that could shadow.

**What counts as public API:** every item reachable from the crate root
(`kinetic_signals::*`), from a `pub mod` (e.g. `kinetic_signals::hawkes::*`),
or via `prelude`; the Cargo feature names in `[features]` (optional `serde`
gates `Serialize`/`Deserialize` on snapshot types; the default build stays
zero-dependency); and every *existing* trait implementation on a public type
(e.g. `Default` for `HawkesParams`). `compute_hurst`/`compute_surprise` are
generic over a sealed, crate-private `Real` trait implemented only for
`f32`/`f64` — it is not part of the public API. All concrete types are
`Send + Sync` (compile-time asserted in `src/lib.rs`); removing that guarantee
for an existing type would be a breaking change.

## Features

| Feature | Default | Effect |
|---------|---------|--------|
| *(none)* | yes | Zero runtime deps |
| `serde` | off | `Serialize`/`Deserialize` on snapshot types (bring your own format crate) |

## Performance notes (README / rustdoc)

| Op | Ballpark (Ryzen 9 9950X) |
|----|--------------------------|
| Surprise | ~100 ns |
| Hawkes (10 events) | ~5 μs |
| Hurst (100 samples) | ~50 μs |

Release profile: `opt-level = 3`, LTO, single codegen unit.

## See also

- [Hurst](Hurst), [Hawkes](Hawkes), [Surprise](Surprise), [Volatility](Volatility)
- [Cross-Language Parity](Cross-Language-Parity)


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*

*Refreshed: October 15, 2026 · Wiki Keeper (Grok Bot) · Code reference: `760995f` (main)*
