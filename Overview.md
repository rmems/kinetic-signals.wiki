# Overview

![Wiki hero](assets/hero-16x9.jpg)

Wiki map for **rmems/kinetic-signals**, grounded in package `main` @ `e76370c` (v0.5.0).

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
estimators, allocation-reusing `*_into` output paths, non-finite input
hardening, a documented pre-1.0 SemVer contract, and a registry-readiness CI
gate. The pre-release `sentry` feature and `init_sentry()` were removed
(observability belongs in consuming applications).


---

*Last updated: September 16, 2026*
*Updated by: KAI (Muse) wiki refresh*
*Package tip reference: `e76370c` (main, v0.5.0)*
