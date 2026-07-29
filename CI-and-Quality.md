# CI and Quality

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Workflows under `.github/workflows/` (main @ `b00a35a`).

| Workflow | Role |
|----------|------|
| `ci.yml` | fmt, clippy `--all-features`, build, test; MSRV job **1.85.0** |
| `coverage.yml` | cargo-llvm-cov + Codecov |
| `docker.yml` | Containerized build + test |
| `sentry-release.yml` | Sentry release on tag push |

Triggers: push/PR to `main` (per workflow).

Local parity:

```bash
cargo fmt --check
cargo clippy --all-targets --all-features -- -D warnings
cargo test --all-features
```

Docker:

```bash
docker build -t kinetic-signals .
docker run --rm kinetic-signals
```


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

