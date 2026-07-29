# Indicators

![Wiki hero](assets/hero-16x9.jpg)

*Generated with Grok Build: Grok 4.5 · xAI Imagine (`/imagine`)*

**Module:** `src/indicators.rs`  
**API:** `EMA`, `SMA`, `ZScore`

Lightweight streaming smoothers / normalizers.

| Type | Behavior |
|------|----------|
| `EMA` | Exponential moving average; α = 2 / (period + 1) |
| `SMA` | Fixed-capacity simple moving average (ring window) |
| `ZScore` | Normalize (value − mean) / std |

```rust
use kinetic_signals::{EMA, SMA, ZScore};

let mut ema = EMA::new(10);
ema.update(1.0);
let mut sma = SMA::new(5);
sma.update(1.0);
let z = ZScore::new(0.0, 1.0);
let _ = z.score(2.0);
```

All types are `Send + Sync`; mutation needs exclusive `&mut self` where applicable.


---

*Last updated: July 29, 2026*
*Updated by: Grok Build: Grok 4.5*
*Package tip reference: `b00a35a` (main, v0.4.0)*
*Cubic wiki outline: [page-intro](https://www.cubic.dev/wiki/Limen-Neural/kinetic-signals?page=page-intro)*

