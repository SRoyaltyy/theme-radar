# Composite residual rank — **2026-12-04**

Generated: 2026-12-04T21:58:35.428584-05:00
Prior snapshot (for returns): **2026-12-03**

## Y snapshot (v1 — breadth only)

- **p_risk_on:** 0.0417 (from % names up)
- **pct_up:** 0.3667
- **median_ret:** -0.36%
- **conviction:** 0.9166
- **n:** 11798
- note: price_derived breadth only (v1)

## Method (deliberately simple)

- **residual** = stock return − median stock return (same pair window)
- **composites:** SPEC_DURATION, QUALITY_DEFENSIVE, CROWDING, SIZE_TILT
- **pressure** = conviction × prior effects of composites given p_risk_on
- Ranking is **cross-sectional residual bias**, not an absolute SPY call
- Hand priors only — replace with audit weights later

CSV: `data/composite/2026-12-04_composite_rank.csv`

## Top 20 by residual pressure (favor when risk-on / current Y)

| Ticker | Sector | pressure | SPEC | QUAL | CROWD | SIZE | resid | beta | short |
|--------|--------|----------|------|------|-------|------|-------|------|-------|
| COP | Energy | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +0.23% | low | low |
| ABT | Healthcare | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +2.06% | low | low |
| SO | Utilities | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +0.04% | low | low |
| HSBC | Financial | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | -0.57% | low | low |
| MRK | Healthcare | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +1.64% | low | low |
| MPC | Energy | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +0.53% | low | low |
| GSK | Healthcare | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +1.37% | low | low |
| VZ | Communication Serv | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +2.53% | low | low |
| BTI | Consumer Defensive | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +1.54% | low | low |
| TJX | Consumer Cyclical | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +1.26% | low | low |
| LIN | Basic Materials | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +0.50% | low | low |
| BP | Energy | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +0.67% | low | low |
| MFG | Financial | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | -1.12% | low | low |
| AZN | Healthcare | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +1.90% | low | low |
| IBM | Technology | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | -1.19% | low | low |
| WMT | Consumer Defensive | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +0.93% | low | low |
| T | Communication Serv | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +0.44% | low | low |
| ENB | Energy | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +0.87% | low | low |
| BMY | Healthcare | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +3.13% | low | low |
| SYK | Healthcare | +0.630 | 0.00 | 1.00 | 0.00 | 0.00 | +1.23% | low | low |

## Bottom 15 (lowest pressure)

| Ticker | Sector | pressure | SPEC | QUAL | resid | beta |
|--------|--------|----------|------|------|-------|------|
| PDYN | Technology | -1.504 | 0.95 | 0.00 | -8.43% | high |
| AIRS | Healthcare | -1.504 | 0.95 | 0.00 | -3.38% | high |
| PALI | Healthcare | -1.504 | 0.95 | 0.00 | +6.56% | high |
| CDXS | Healthcare | -1.454 | 0.95 | 0.00 | +3.28% | high |
| MVST | Consumer Cyclical | -1.454 | 0.95 | 0.00 | -1.92% | high |
| IVVD | Healthcare | -1.454 | 0.95 | 0.00 | +9.18% | high |
| NKTX | Healthcare | -1.454 | 0.95 | 0.00 | -1.07% | high |
| WKHS | Consumer Cyclical | -1.420 | 0.85 | 0.00 | -4.24% | high |
| FABC | Technology | -1.420 | 0.85 | 0.00 | -1.92% | high |
| ELPW | Industrials | -1.420 | 0.85 | 0.00 | +36.25% | high |
| MVIS | Technology | -1.420 | 0.85 | 0.00 | -3.25% | high |
| TDIC | Communication Serv | -1.420 | 0.85 | 0.00 | -3.55% | high |
| FGL | Industrials | -1.420 | 0.85 | 0.00 | +65.31% | high |
| GRML | Basic Materials | -1.420 | 0.85 | 0.00 | -9.41% | high |
| FTCI | Technology | -1.420 | 0.85 | 0.00 | +6.81% | high |

## Sector median pressure

| Sector | n | median pressure | median resid |
|--------|---|-----------------|--------------|
| Utilities | 102 | +0.101 | +0.22% |
| Energy | 252 | -0.130 | -0.07% |
| Financial | 7325 | -0.349 | +0.02% |
| Real Estate | 244 | -0.424 | +0.78% |
| Consumer Defensive | 239 | -0.424 | +0.57% |
| Consumer Cyclical | 520 | -0.445 | +0.18% |
| Industrials | 717 | -0.445 | -0.53% |
| Basic Materials | 299 | -0.508 | +0.24% |
| Communication Services | 252 | -0.588 | +0.16% |
| Technology | 798 | -0.605 | -1.76% |
| Healthcare | 1050 | -0.823 | +0.15% |

## Composite averages by size

| size | n | SPEC | QUAL | pressure |
|------|---|------|------|----------|
| large | 759 | 0.16 | 0.82 | +0.255 |
| mega | 166 | 0.15 | 0.83 | +0.395 |
| micro | 2285 | 0.54 | 0.28 | -0.812 |
| mid | 1095 | 0.35 | 0.53 | -0.266 |
| small | 1584 | 0.49 | 0.41 | -0.609 |
| unknown | 5909 | 0.32 | 0.25 | -0.318 |
