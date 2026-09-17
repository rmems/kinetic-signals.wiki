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
| `tests/fixtures/shared_vectors.json` | Canonical vectors |

Dev-deps: `serde_json`.

Coverage: `cargo llvm-cov --all-features --workspace` (see CI coverage workflow).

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
