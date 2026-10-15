# Volatility

![Wiki hero](assets/hero-16x9.jpg)

**Module:** `src/volatility.rs`
**API:** `VolEstimator`

Rolling **RMS** volatility of absolute log-returns using a fixed-size ring buffer (streaming, allocation after construction).

```rust
use kinetic_signals::VolEstimator;

let mut vol = VolEstimator::new(64); // window capacity
vol.push(0.01_f32);                  // absolute log-return samples
vol.push(0.02);
let rms = vol.rms();                 // clamped RMS
```

- Input type: **`f32`**
- Requires `&mut self` for `push`
- `VolEstimator::new(0)` **panics** (`capacity must be > 0`)
- Non-finite `push` inputs are **ignored**; empty `rms = 0`; output clamped to `[0, 1]`
- Fixture key: `volatility` in `shared_vectors.json`

## Snapshot / restore (0.5.0)

```rust
let snap = vol.snapshot();                       // VolEstimatorSnapshot
let mut resumed = VolEstimator::from_snapshot(&snap).expect("valid snapshot");
resumed.push(0.015);
let mut other = VolEstimator::new(64);
other.restore(&snap).expect("valid snapshot");
```

Snapshots store the physical ring (not oldest-first) so `f32` RMS order is
preserved. Restore validates schema version (`SNAPSHOT_SCHEMA_VERSION = 1`),
capacity in `1..=MAX_SNAPSHOT_CAPACITY`, sample counts, and finiteness, and
never mutates the destination on failure (`SnapshotError`).
`VolEstimator::new` / restore reject capacity above the ceiling (0.5.0 break).
`InvalidCapacity` means the declared capacity is outside the supported range
(#84). Schema-v1 persistence guarantees: [Architecture](Architecture). See
[API Reference](API-Reference).


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*

*Refreshed: October 15, 2026 · Wiki Keeper (Grok Bot) · Code reference: `760995f` (main)*
