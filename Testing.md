# Testing

![Wiki hero](assets/hero-16x9.jpg)

```bash
cargo test --all-features
cargo clippy --all-targets --all-features -- -D warnings
cargo fmt --check
```

## Layout

| Path | Role |
|------|------|
| Unit tests in `src/*` | Module-level |
| `tests/cross_language_ranges.rs` | Shared vector ranges |
| `tests/*_fixture_vectors.rs` | Hawkes / surprise / stats goldens |
| `tests/snapshot.rs` | Snapshot/restore round-trips + failure cases |
| `tests/output_reuse.rs` | `*_into` reuse contract |
| `tests/numeric_hardening.rs` | Non-finite input sentinels |
| `tests/readme_usage.rs` | README examples stay green |
| `tests/hawkes_zero_decay.rs` | `beta == 0` non-decaying contract |
| `tests/hawkes_generated.rs` | Deterministic batch/streaming prefix equivalence |
| `tests/snapshot_v1_frozen.rs` + `fixtures/snapshot_v1_frozen.json` | Frozen schema-v1 payloads; continuation compatibility |
| `tests/fixtures/snapshot_replay.json` | Snapshot/restore replay fixture |
| `tests/fixtures/shared_vectors.json` | Canonical vectors |

Dev-deps: `serde_json`.

Coverage: `cargo llvm-cov --all-features --workspace` (see CI coverage workflow).

## Benchmarks

`benches/output_reuse.rs` (`cargo bench`) times allocating
`compute_surprise_sequence` against caller-buffer
`compute_surprise_sequence_into`. Allocation counts for the same path are
asserted in `tests/output_reuse.rs` with a test allocator.

## Packaged-crate consumer gate (RM-1880)

`scripts/verify_package.sh [EVIDENCE_DIR]` verifies that the packaged
`.crate` artifact (not the checkout) builds and runs for isolated
default-feature and `serde`-feature consumers, and that snapshot continuation
(serialize → deserialize → validate → restore → continue) matches an
uninterrupted estimator for `VolEstimator`, `EMA`, and `SMA`. It refuses a
dirty working tree and writes evidence under `target/package-evidence` by
default. CI also runs `cargo-semver-checks` against the `v0.4.0` baseline.

## Registry-readiness gate (#49)

Before any crates.io publication, the release commit must pass the release
checklist from `CHANGELOG.md`:

```bash
cargo fmt --check
cargo test --all-features
cargo clippy --all-targets --all-features -- -D warnings
cargo build --no-default-features
cargo package --list
cargo publish --dry-run
```

`cargo package` + `cargo publish --dry-run` gate publishability (packaged
crate contents, metadata, and the docs build); never use `--allow-dirty`,
`--no-verify`, or committed registry credentials to bypass a failed gate.
After upload: verify the crate page on crates.io, verify the published
version renders on docs.rs, push the exact `vX.Y.Z` tag, then create the
GitHub Release from the changelog entry. The README install snippet flips
to the registry version only after the registry version is live.


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*

*Refreshed: October 14, 2026 · Wiki Keeper (Grok Bot) · Code reference: `9ccdb29` (main)*

*Refreshed: October 15, 2026 · Wiki Keeper (Grok Bot) · Code reference: `760995f` (main)*
