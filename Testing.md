# Testing

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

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
| `tests/sentry_feature.rs` | Optional sentry |
| `tests/fixtures/shared_vectors.json` | Canonical vectors |

Dev-deps: `serial_test`, `temp-env`, `serde_json`.

Coverage: `cargo llvm-cov --all-features --workspace` (see CI coverage workflow).


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

