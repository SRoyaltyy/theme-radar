# Factor attribution — signal 2026-11-25 → prediction day 2026-12-03

## Trade window (read this first)

| Role | Date | Meaning |
|------|------|---------|
| **Signal as-of** | **2026-11-25** | Features/scores formed from this snapshot (and deltas vs **2026-11-24**). Only data on/before this date. |
| **Prediction day** | **2026-12-03** | The trading day the forward return is for (exit snapshot). |
| **Entry price** | Price @ 2026-11-25 | Long: buy here; short: sell here. |
| **Exit price** | Price @ 2026-12-03 | Close proxy on prediction day. |
| **Return column** | `fwd_3d` | Long: exit/entry − 1; short = opposite. |

Graded **n=11743** names with valid entry and exit prices.

Provisional until multiple signal dates agree.

_Column guide: **IC** = Spearman(feature, long forward return); **IC↑** / **IC↓** = IC among names that went up / down._

## Score calibration (long fwd)
- Spearman IC(total_score, fwd_3d) = **-0.2452**

| Quintile | Mean long fwd | Hit up>1.5% | n |
|---|---|---|---|
| 1 | 23.61% | 72.1% | 2462 |
| 2 | 14.41% | 66.0% | 2581 |
| 3 | 10.86% | 34.8% | 2083 |
| 4 | 3.95% | 38.6% | 2298 |
| 5 | 5.72% | 46.7% | 2319 |

## Top |IC| features

| Feature | IC | IC↑ | IC↓ | Mean fwd when + | Mean fwd when − | n+/n− |
|---|---|---|---|---|---|---|
| Performance (Month) | -0.4057 | -0.5689 | +0.2080 | 1.84% | 15.98% | 3235/8342 |
| Performance (Week) | -0.3930 | -0.4836 | +0.0565 | 4.44% | 16.31% | 4172/7416 |
| Relative Strength Index (14) | -0.3517 | -0.3852 | +0.2765 | 11.96% | n/a | 11652/0 |
| upside_pct_lvl | +0.3478 | +0.5349 | -0.2998 | 9.63% | -0.30% | 4380/238 |
| d_Performance (Month) | -0.3373 | -0.3472 | -0.0811 | 9.04% | 14.89% | 5461/6024 |
| d_Volatility (Month) | +0.3116 | +0.4524 | -0.3425 | 14.02% | 7.91% | 8794/1630 |
| d_Beta | +0.2578 | +0.3270 | +0.0174 | 29.17% | 3.69% | 2861/3480 |
| d_Relative Strength Index (14) | -0.1935 | -0.1360 | +0.2152 | 11.11% | 13.62% | 7430/3939 |
| d_Performance (Quarter) | -0.1861 | -0.1800 | -0.0019 | 9.95% | 14.59% | 6481/4769 |
| d_Price | -0.1376 | -0.1293 | +0.0240 | 6.86% | 13.46% | 7335/3850 |
| Short Float | +0.1106 | +0.2486 | -0.1866 | 14.06% | n/a | 5573/0 |
| d_Performance (YTD) | -0.1032 | -0.0844 | -0.0432 | 6.86% | 13.29% | 7430/3936 |
| d_20-Day Simple Moving Average | +0.0958 | +0.2059 | -0.1860 | 12.00% | 11.20% | 8950/2704 |
| d_200-Day Simple Moving Average | -0.0935 | -0.0393 | -0.1001 | 8.55% | 12.72% | 7660/3959 |
| true_ret | -0.0838 | -0.0332 | -0.1100 | 6.86% | 13.46% | 7335/3850 |
| Relative Volume | +0.0719 | +0.0893 | -0.1191 | 11.94% | n/a | 11523/0 |
| Institutional Transactions | +0.0585 | +0.0940 | +0.0132 | 22.46% | 8.67% | 2574/2421 |
| d_Performance (Week) | -0.0567 | -0.0345 | -0.1485 | 12.49% | 11.30% | 7535/4014 |
| d_Market Cap | -0.0527 | -0.1052 | +0.1342 | 9.10% | 14.40% | 3700/1987 |
| d_Insider Transactions | +0.0390 | +0.0809 | +0.0182 | 20.62% | 3.76% | 150/162 |
| d_Short Ratio | -0.0279 | -0.0253 | -0.0066 | 5.01% | 14.73% | 2643/4285 |
| d_Forward P/E | +0.0272 | -0.0207 | +0.0814 | 2.60% | 3.61% | 1998/868 |
| d_50-Day Simple Moving Average | -0.0245 | +0.0540 | -0.1495 | 11.86% | 11.74% | 8118/3516 |
| d_Target Price | -0.0242 | -0.0363 | +0.0513 | 3.82% | 5.96% | 111/164 |
| d_EPS Surprise | +0.0238 | +0.0262 | +0.0131 | 7.16% | -1.51% | 6/8 |

## Combinations

| Pattern | n | Mean long fwd | Hit up |
|---|---|---|---|
| true_ret>3% & DOWNTREND | 927 | 32.74% | 68.4% |
| true_ret>3% & UPTREND | 169 | -0.04% | 46.2% |
| true_ret>3% & MIXED | 212 | 1.43% | 43.9% |

## Risk dominance probes

| State | n | Mean long fwd | Mean fwd if score top quintile |
|---|---|---|---|
| EXTENDED | 162 | -2.41% | -14.61% |
| WASHED | 2021 | 53.27% | 25.53% |
