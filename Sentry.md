# Sentry

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

Optional feature — see also [docs/sentry.md](https://github.com/Limen-Neural/kinetic-signals/blob/main/docs/sentry.md).

## Enable

```toml
kinetic-signals = { git = "https://github.com/Limen-Neural/kinetic-signals", features = ["sentry"] }
```

```rust
// keep guard alive for process lifetime
let _guard = kinetic_signals::init_sentry();
```

- Initializes only if `SENTRY_DSN` is set and non-empty.  
- Release name from `sentry::release_name!()` / package version (`kinetic-signals@0.4.0`).  
- Guard drop flushes events (up to ~2s).  
- CI: `sentry-release.yml` on tags.


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

