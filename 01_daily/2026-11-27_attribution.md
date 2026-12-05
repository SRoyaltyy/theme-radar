# Factor attribution — signal 2026-11-27 → prediction day 2026-12-04

## Trade window (read this first)

| Role | Date | Meaning |
|------|------|---------|
| **Signal as-of** | **2026-11-27** | Features/scores formed from this snapshot (and deltas vs **2026-11-25**). Only data on/before this date. |
| **Prediction day** | **2026-12-04** | The trading day the forward return is for (exit snapshot). |
| **Entry price** | Price @ 2026-11-27 | Long: buy here; short: sell here. |
| **Exit price** | Price @ 2026-12-04 | Close proxy on prediction day. |
| **Return column** | `fwd_3d` | Long: exit/entry − 1; short = opposite. |

Graded **n=11743** names with valid entry and exit prices.

Provisional until multiple signal dates agree.

_Column guide: **IC** = Spearman(feature, long forward return); **IC↑** / **IC↓** = IC among names that went up / down._

## Score calibration (long fwd)
- Spearman IC(total_score, fwd_3d) = **0.0980**

| Quintile | Mean long fwd | Hit up>1.5% | n |
|---|---|---|---|
| 1 | 11.80% | 26.9% | 2359 |
| 2 | 15.02% | 24.8% | 2612 |
| 3 | 2.38% | 29.8% | 2459 |
| 4 | 8.47% | 37.4% | 2151 |
| 5 | 5.80% | 46.1% | 2162 |

## Top |IC| features

| Feature | IC | IC↑ | IC↓ | Mean fwd when + | Mean fwd when − | n+/n− |
|---|---|---|---|---|---|---|
| d_Performance (Quarter) | +0.2658 | +0.3730 | -0.1808 | 8.43% | 12.26% | 9243/2025 |
| d_Performance (YTD) | +0.2595 | +0.2278 | -0.0958 | 7.97% | 1.53% | 9087/2332 |
| true_ret | +0.2466 | +0.3675 | -0.1824 | 7.11% | 4.56% | 9030/2273 |
| d_50-Day Simple Moving Average | +0.2460 | +0.3756 | -0.2175 | 8.42% | 9.74% | 9281/2370 |
| d_20-Day Simple Moving Average | +0.2421 | +0.4115 | -0.2784 | 8.39% | 9.87% | 9391/2274 |
| d_200-Day Simple Moving Average | +0.2381 | +0.2871 | -0.1541 | 8.46% | 1.96% | 9231/2396 |
| d_Price | +0.2308 | +0.0304 | -0.0270 | 7.11% | 4.56% | 9030/2273 |
| d_Forward P/E | +0.2274 | +0.2678 | -0.0174 | 0.60% | 0.15% | 2441/426 |
| d_Performance (Week) | +0.2232 | +0.3836 | -0.2704 | 9.40% | 6.39% | 9698/1876 |
| Performance (Month) | -0.1801 | -0.4069 | +0.2823 | 0.96% | 12.37% | 3496/8062 |
| d_Relative Strength Index (14) | +0.1628 | -0.1084 | -0.0248 | 9.18% | 7.50% | 9053/2349 |
| upside_pct_lvl | +0.1618 | +0.4794 | -0.3222 | 7.14% | -0.46% | 4354/266 |
| Relative Strength Index (14) | -0.1004 | -0.2602 | +0.3064 | 8.85% | n/a | 11651/0 |
| d_Performance (Month) | +0.0884 | +0.1280 | -0.1059 | 6.15% | 16.47% | 8312/3157 |
| d_Market Cap | +0.0661 | -0.0437 | +0.0899 | 7.52% | 4.70% | 4439/1299 |
| Institutional Transactions | +0.0622 | +0.1106 | -0.0171 | 15.56% | 5.84% | 2573/2421 |
| d_Beta | +0.0471 | +0.0038 | +0.0694 | 27.80% | 3.64% | 1599/4434 |
| Short Float | +0.0443 | +0.2153 | -0.1941 | 9.69% | n/a | 5578/0 |
| d_Gross Margin | +0.0400 | +0.0234 | +0.0023 | 20.15% | -1.24% | 11/16 |
| d_Analyst Recom | +0.0309 | +0.0024 | +0.0010 | 1.58% | -0.36% | 168/115 |
| d_Volatility (Month) | +0.0286 | +0.0579 | -0.0637 | 14.64% | 5.27% | 5019/4701 |
| d_Relative Volume | -0.0236 | +0.0307 | -0.0381 | 8.82% | 8.91% | 1547/9839 |
| d_Short Ratio | -0.0230 | -0.0405 | +0.0273 | 4.03% | 6.05% | 2274/4789 |
| d_Sales Year Over Year TTM | -0.0154 | -0.0165 | -0.0025 | -0.90% | 5.27% | 9/5 |
| d_Short Float | -0.0140 | -0.0495 | +0.0092 | -1.78% | -1.53% | 21/26 |

## Combinations

| Pattern | n | Mean long fwd | Hit up |
|---|---|---|---|
| true_ret>3% & DOWNTREND | 1989 | 29.17% | 61.0% |
| true_ret>3% & UPTREND | 260 | 5.23% | 53.8% |
| true_ret>3% & MIXED | 245 | 1.19% | 49.8% |

## Risk dominance probes

| State | n | Mean long fwd | Mean fwd if score top quintile |
|---|---|---|---|
| EXTENDED | 165 | 14.91% | -3.44% |
| WASHED | 1765 | 49.36% | 25.58% |
