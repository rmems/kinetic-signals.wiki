# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

Workflows under `.github/workflows/` (main @ `e76370c`).

| Workflow | Role |
|----------|------|
| `ci.yml` | fmt, clippy `--all-features`, build, test; MSRV job **1.98.1** |
| `coverage.yml` | cargo-llvm-cov + Codecov |
| `docker.yml` | Containerized build + test (buildx; no registry push) |

Triggers: push/PR to `main` (per workflow). Qodana was removed after the
Cloud membership expired; DeepSource **rust** and **secrets** analyzers are
enabled via `.deepsource.toml`.

Toolchain: Rust **1.98.1** (pinned `dtolnay/rust-toolchain`, MSRV job
lockstep with `rust-version = "1.98.1"` in `Cargo.toml`).

Local parity:

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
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


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*
