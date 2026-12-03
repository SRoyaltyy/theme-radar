# Composite residual rank — **2026-12-03**

Generated: 2026-12-03T16:40:24.767083-05:00
Prior snapshot (for returns): **2026-12-02**

## Y snapshot (v1 — breadth only)

- **p_risk_on:** 0.3234 (from % names up)
- **pct_up:** 0.4794
- **median_ret:** 0.00%
- **conviction:** 0.3532
- **n:** 11793
- note: price_derived breadth only (v1)

## Method (deliberately simple)

- **residual** = stock return − median stock return (same pair window)
- **composites:** SPEC_DURATION, QUALITY_DEFENSIVE, CROWDING, SIZE_TILT
- **pressure** = conviction × prior effects of composites given p_risk_on
- Ranking is **cross-sectional residual bias**, not an absolute SPY call
- Hand priors only — replace with audit weights later

CSV: `data/composite/2026-12-03_composite_rank.csv`

## Top 20 by residual pressure (favor when risk-on / current Y)

| Ticker | Sector | pressure | SPEC | QUAL | CROWD | SIZE | resid | beta | short |
|--------|--------|----------|------|------|-------|------|-------|------|-------|
| SO | Utilities | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | +0.24% | low | low |
| GD | Industrials | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | +0.72% | low | low |
| SMFG | Financial | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | -0.84% | low | low |
| SAN | Financial | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | -1.94% | low | low |
| RY | Financial | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | -0.51% | low | low |
| BMY | Healthcare | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | +0.08% | low | low |
| V | Financial | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | -0.69% | low | low |
| JNJ | Healthcare | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | -1.21% | low | low |
| MO | Consumer Defensive | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | -0.30% | low | low |
| GSK | Healthcare | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | +1.50% | low | low |
| BP | Energy | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | -1.94% | low | low |
| BABA | Consumer Cyclical | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | -1.12% | low | low |
| ABT | Healthcare | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | -3.78% | low | low |
| VZ | Communication Serv | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | -0.84% | low | low |
| MUFG | Financial | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | -0.15% | low | low |
| ENB | Energy | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | -0.51% | low | low |
| TTE | Energy | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | -1.94% | low | low |
| NEM | Basic Materials | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | +2.40% | low | low |
| NEE | Utilities | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | +0.00% | low | low |
| COP | Energy | +0.094 | 0.00 | 1.00 | 0.00 | 0.00 | -2.25% | low | low |

## Bottom 15 (lowest pressure)

| Ticker | Sector | pressure | SPEC | QUAL | resid | beta |
|--------|--------|----------|------|------|-------|------|
| SLNH | Financial | -0.223 | 0.95 | 0.00 | -6.98% | high |
| ATOM | Technology | -0.223 | 0.95 | 0.00 | +4.40% | high |
| WATT | Technology | -0.223 | 0.95 | 0.00 | -3.73% | high |
| SPCE | Industrials | -0.223 | 0.95 | 0.00 | +7.14% | high |
| BTBT | Financial | -0.223 | 0.95 | 0.00 | -4.41% | high |
| AIRS | Healthcare | -0.223 | 0.95 | 0.00 | +22.99% | high |
| PALI | Healthcare | -0.223 | 0.95 | 0.00 | -3.01% | high |
| VUZI | Technology | -0.223 | 0.95 | 0.00 | +11.72% | high |
| PDYN | Technology | -0.223 | 0.95 | 0.00 | -0.56% | high |
| TNXP | Healthcare | -0.223 | 0.95 | 0.00 | -6.23% | high |
| USGO | Basic Materials | -0.223 | 0.95 | 0.00 | -0.22% | high |
| TARA | Healthcare | -0.216 | 0.95 | 0.00 | -1.78% | high |
| NKTX | Healthcare | -0.216 | 0.95 | 0.00 | +3.70% | high |
| GSIT | Technology | -0.216 | 0.95 | 0.00 | +7.43% | high |
| MVST | Consumer Cyclical | -0.216 | 0.95 | 0.00 | +33.33% | high |

## Sector median pressure

| Sector | n | median pressure | median resid |
|--------|---|-----------------|--------------|
| Utilities | 102 | +0.015 | +0.39% |
| Energy | 252 | -0.019 | -1.21% |
| Financial | 7321 | -0.052 | +0.00% |
| Consumer Defensive | 239 | -0.061 | +0.00% |
| Real Estate | 244 | -0.063 | +0.00% |
| Consumer Cyclical | 520 | -0.066 | +0.04% |
| Industrials | 717 | -0.066 | +0.63% |
| Basic Materials | 298 | -0.075 | +1.37% |
| Communication Services | 252 | -0.087 | -1.03% |
| Technology | 798 | -0.097 | +0.53% |
| Healthcare | 1050 | -0.125 | -0.26% |

## Composite averages by size

| size | n | SPEC | QUAL | pressure |
|------|---|------|------|----------|
| large | 761 | 0.16 | 0.81 | +0.037 |
| mega | 166 | 0.15 | 0.83 | +0.058 |
| micro | 2268 | 0.54 | 0.28 | -0.122 |
| mid | 1099 | 0.35 | 0.52 | -0.041 |
| small | 1588 | 0.50 | 0.40 | -0.092 |
| unknown | 5911 | 0.33 | 0.25 | -0.049 |
