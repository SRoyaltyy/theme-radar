# Factor attribution — signal 2026-12-03 → prediction day 2026-12-04

## Trade window (read this first)

| Role | Date | Meaning |
|------|------|---------|
| **Signal as-of** | **2026-12-03** | Features/scores formed from this snapshot (and deltas vs **2026-12-02**). Only data on/before this date. |
| **Prediction day** | **2026-12-04** | The trading day the forward return is for (exit snapshot). |
| **Entry price** | Price @ 2026-12-03 | Long: buy here; short: sell here. |
| **Exit price** | Price @ 2026-12-04 | Close proxy on prediction day. |
| **Return column** | `fwd_1d` | Long: exit/entry − 1; short = opposite. |

Graded **n=11776** names with valid entry and exit prices.

Provisional until multiple signal dates agree.

_Column guide: **IC** = Spearman(feature, long forward return); **IC↑** / **IC↓** = IC among names that went up / down._

## Score calibration (long fwd)
- Spearman IC(total_score, fwd_1d) = **-0.0332**

| Quintile | Mean long fwd | Hit up>1.5% | n |
|---|---|---|---|
| 1 | -0.08% | 13.4% | 2361 |
| 2 | 2.28% | 10.0% | 2383 |
| 3 | -0.48% | 6.0% | 2456 |
| 4 | -0.75% | 7.1% | 2289 |
| 5 | 0.09% | 18.4% | 2287 |

## Top |IC| features

| Feature | IC | IC↑ | IC↓ | Mean fwd when + | Mean fwd when − | n+/n− |
|---|---|---|---|---|---|---|
| Performance (Week) | -0.3495 | +0.0717 | -0.4102 | -0.04% | 0.78% | 7841/3815 |
| upside_pct_lvl | -0.3487 | +0.2744 | -0.5734 | 0.14% | 0.33% | 4361/259 |
| Performance (Month) | +0.2502 | -0.0768 | +0.3632 | -0.27% | 0.44% | 3381/8222 |
| d_50-Day Simple Moving Average | -0.1565 | -0.0179 | -0.2136 | 0.81% | -0.45% | 6215/5411 |
| d_Performance (Week) | -0.1462 | -0.1208 | -0.1490 | -0.06% | 0.41% | 4406/7203 |
| d_Volatility (Month) | +0.1397 | -0.1463 | +0.2251 | 0.57% | 0.21% | 2889/7220 |
| d_20-Day Simple Moving Average | -0.1346 | +0.0108 | -0.1940 | 0.27% | 0.15% | 6829/4829 |
| d_Performance (Month) | +0.1218 | +0.0485 | +0.1075 | 0.44% | 0.04% | 5847/5672 |
| d_Price | -0.1126 | -0.0000 | -0.1456 | 0.15% | 0.01% | 5652/5513 |
| d_200-Day Simple Moving Average | -0.1063 | -0.0102 | -0.1575 | 0.43% | 0.02% | 5962/5646 |
| d_Performance (YTD) | -0.1000 | -0.0073 | -0.1403 | 0.50% | 0.03% | 5760/5611 |
| d_Forward P/E | -0.0978 | +0.0127 | -0.1950 | -0.63% | -0.08% | 1388/1480 |
| true_ret | -0.0932 | -0.0267 | -0.1338 | 0.15% | 0.01% | 5652/5513 |
| d_Relative Strength Index (14) | -0.0905 | -0.0221 | -0.1282 | 0.48% | 0.02% | 5770/5628 |
| d_Market Cap | -0.0830 | +0.0464 | -0.1459 | 0.12% | -0.18% | 2709/3023 |
| Short Float | -0.0802 | +0.1650 | -0.2119 | -0.05% | n/a | 5580/0 |
| Relative Strength Index (14) | +0.0618 | +0.1007 | +0.1818 | 0.23% | n/a | 11674/0 |
| d_Institutional Ownership | +0.0555 | -0.0161 | +0.0610 | 1.31% | -1.20% | 1141/1205 |
| d_Relative Volume | -0.0442 | +0.0059 | -0.0703 | -0.19% | 0.72% | 5774/5598 |
| d_Target Price | +0.0433 | -0.0107 | +0.0645 | -0.19% | -1.31% | 153/185 |
| d_Beta | +0.0424 | -0.0589 | +0.0849 | -3.22% | 6.88% | 229/403 |
| d_Insider Transactions | -0.0358 | -0.0249 | -0.0374 | -1.95% | -0.96% | 245/200 |
| d_Average Volume | -0.0321 | +0.0356 | -0.0885 | 0.72% | -0.20% | 6074/5006 |
| d_Short Ratio | +0.0157 | -0.0444 | +0.0619 | 0.30% | 1.48% | 3007/3680 |
| d_Total Debt/Equity | +0.0156 | +0.0298 | +0.0289 | 0.17% | -1.11% | 16/10 |

## Combinations

| Pattern | n | Mean long fwd | Hit up |
|---|---|---|---|
| true_ret>3% & DOWNTREND | 733 | 5.61% | 13.0% |
| true_ret>3% & UPTREND | 257 | 0.20% | 34.6% |
| true_ret>3% & MIXED | 221 | -2.50% | 19.5% |

## Risk dominance probes

| State | n | Mean long fwd | Mean fwd if score top quintile |
|---|---|---|---|
| EXTENDED | 376 | 21.64% | 15.43% |
| EXTREME | 54 | -10.72% | -16.33% |
| WASHED | 1144 | -0.19% | 2.79% |
