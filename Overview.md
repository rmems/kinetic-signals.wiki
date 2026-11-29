# Overview

![Wiki hero](assets/hero-16x9.jpg)

Wiki map for **rmems/kinetic-signals**, grounded in package `main` @ `760995f` (v0.5.0).

## One-line mission

Streaming, domain-agnostic feature extraction for stochastic signals — statistics, long memory, point-process intensity, and surprise — with zero required deps.

## Page map

| Page | Purpose |
|------|---------|
| [Home](Home) | Intro + API table |
| [Getting Started](Getting-Started) | Install |
| [Architecture](Architecture) | Modules + design |
| [Ecosystem Boundaries](Ecosystem-Boundaries) | Ownership boundaries |
| [API Reference](API-Reference) | Symbols + SemVer policy |
| Feature pages | Hurst, Hawkes, Surprise, Volatility, Entropy, Indicators, Stats |
| [Cross-Language Parity](Cross-Language-Parity) | shared_vectors |
| [Testing](Testing) / [CI and Quality](CI-and-Quality) | Quality |
| [Ecosystem](Ecosystem) / [Glossary](Glossary) | Context |

**What changed in 0.5.0:** deterministic snapshot/restore for streaming
estimators (schema-v1 persistence contract in `src/snapshot.rs`),
allocation-reusing `*_into` output paths, non-finite input hardening,
capacity ceilings (`MAX_SNAPSHOT_CAPACITY`), a documented pre-1.0 SemVer
contract, and a registry-readiness CI gate. Dev/CI toolchain is 1.99.0 while
the current manifest declares MSRV 1.85 (#90). The pre-release `sentry` feature and `init_sentry()`
were removed (observability belongs in consuming applications).


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*

*Refreshed: October 15, 2026 · Wiki Keeper (Grok Bot) · Code reference: `760995f` (main)*
