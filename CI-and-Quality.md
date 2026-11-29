# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

Workflows under `.github/workflows/`. The [CI workflow](https://github.com/rmems/kinetic-signals/blob/21dcbc1f05cd13fd8a70407a3865657bcf01dd1b/.github/workflows/ci.yml) shows the main and MSRV jobs.

| Workflow | Role |
|----------|------|
| `ci.yml` | fmt, clippy `--all-features`, build, test on **1.99.0**; MSRV check and test on the version declared by `Cargo.toml` |
| `coverage.yml` | cargo-llvm-cov + Codecov (1.99.0) |
| `docker.yml` | Containerized build + test (Dockerfile `rust:1.99.0-slim`; no registry push) |
| `linear-release.yml` | Reports a release to Linear via `linear/linear-release-action` (#86). Runs on a published release, a `v*` tag push, or manual dispatch; a tag push syncs commits since the previous stable `vX.Y.Z` tag, a manual run is a dry run, and only a published release marks the Linear release complete. Needs the `LINEAR_ACCESS_KEY` secret. |

Triggers: push/PR to `main` for `ci`, `coverage`, and `docker` (per workflow); `linear-release` runs on release events only. Qodana was removed after the
Cloud membership expired; DeepSource **rust** and **secrets** analyzers are
enabled via `.deepsource.toml`.

The development and minimum supported toolchains serve different jobs.

- **Development / CI:** Rust **1.99.0** (`rust-toolchain.toml` `channel`,
  Dockerfile, fmt/clippy/test/coverage jobs via `dtolnay/rust-toolchain`).
- **MSRV** is `rust-version = "1.85"` in `Cargo.toml`. The `msrv` job
  installs the manifest version and selects it with `cargo +1.85`.

## docs.rs build

`[package.metadata.docs.rs]` builds with `all-features = true` and
`rustdoc-args = ["--cfg", "docsrs"]`, so the optional `serde` impls show up
on docs.rs. `src/lib.rs` sets `#![warn(missing_docs)]` and
`#![cfg_attr(docsrs, feature(doc_cfg))]`, and its crate docs now carry a
Quick start and a feature-flag table (#86).

## Package allowlist

`Cargo.toml` uses an explicit `include` allowlist (not `exclude`) as the
crates.io surface: `Cargo.toml`, `CHANGELOG.md`, `README.md`, both license
files, `/src`, and `/examples`. Dev-only paths stay out by omission
(`docs/`, `tests/`, `scripts/`, `Dockerfile`, `.github/`,
`rust-toolchain.toml`, agent/CI config). `scripts/verify_package.sh` audits
the packaged `.crate`. The `output_reuse` bench stays unpackaged.

Local parity:

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
cargo +1.85 check --all-targets --all-features
cargo +1.85 test --all-features
```

Docker (build + test, no push):

```bash
docker build -t kinetic-signals .
docker build --target builder -t kinetic-signals:builder .
docker run --rm kinetic-signals:builder cargo test --all-features
```

Note: the pre-release `sentry` feature and its `sentry-release.yml` workflow
were removed from the published crate (#55). Observability integrations are
owned by consuming applications.

0.5.0 qualification evidence lives in `docs/release-evidence-0.5.0.md` (#84). 0.5.0 was published to crates.io on 2026-10-16; #88 dated the CHANGELOG entry and changed `RELEASING.md` so the GitHub Release is created from the matching dated changelog entry.

---

*Refreshed: October 15, 2026 · Wiki Keeper (Grok Bot) · Code reference: `3eb02dd` (main)*
