# Factor attribution — signal 2026-11-27 → prediction day 2026-12-03

## Trade window (read this first)

| Role | Date | Meaning |
|------|------|---------|
| **Signal as-of** | **2026-11-27** | Features/scores formed from this snapshot (and deltas vs **2026-11-25**). Only data on/before this date. |
| **Prediction day** | **2026-12-03** | The trading day the forward return is for (exit snapshot). |
| **Entry price** | Price @ 2026-11-27 | Long: buy here; short: sell here. |
| **Exit price** | Price @ 2026-12-03 | Close proxy on prediction day. |
| **Return column** | `fwd_2d` | Long: exit/entry − 1; short = opposite. |

Graded **n=11744** names with valid entry and exit prices.

Provisional until multiple signal dates agree.

_Column guide: **IC** = Spearman(feature, long forward return); **IC↑** / **IC↓** = IC among names that went up / down._

## Score calibration (long fwd)
- Spearman IC(total_score, fwd_2d) = **0.1098**

| Quintile | Mean long fwd | Hit up>1.5% | n |
|---|---|---|---|
| 1 | 11.74% | 34.3% | 2360 |
| 2 | 16.03% | 31.9% | 2612 |
| 3 | 3.95% | 36.7% | 2459 |
| 4 | 9.23% | 44.5% | 2151 |
| 5 | 5.62% | 52.9% | 2162 |

## Top |IC| features

| Feature | IC | IC↑ | IC↓ | Mean fwd when + | Mean fwd when − | n+/n− |
|---|---|---|---|---|---|---|
| d_20-Day Simple Moving Average | +0.3803 | +0.5122 | -0.2343 | 8.74% | 11.72% | 9392/2274 |
| d_Performance (Quarter) | +0.3768 | +0.4468 | -0.1272 | 8.76% | 14.37% | 9244/2025 |
| d_50-Day Simple Moving Average | +0.3682 | +0.4659 | -0.1808 | 8.69% | 11.82% | 9282/2370 |
| true_ret | +0.3572 | +0.4546 | -0.1522 | 7.34% | 6.05% | 9030/2273 |
| Performance (Month) | -0.3466 | -0.5291 | +0.2219 | 0.56% | 13.49% | 3496/8063 |
| d_Performance (YTD) | +0.3411 | +0.2945 | -0.0909 | 7.88% | 2.15% | 9087/2332 |
| d_200-Day Simple Moving Average | +0.3365 | +0.3611 | -0.1339 | 8.67% | 2.47% | 9232/2396 |
| d_Performance (Week) | +0.3189 | +0.4569 | -0.2456 | 10.41% | 5.28% | 9699/1876 |
| upside_pct_lvl | +0.3014 | +0.5055 | -0.2807 | 7.72% | -0.87% | 4354/266 |
| d_Forward P/E | +0.3008 | +0.3310 | -0.0256 | 1.13% | 0.02% | 2441/426 |
| d_Price | +0.2920 | +0.1003 | -0.0458 | 7.34% | 6.05% | 9030/2273 |
| Relative Strength Index (14) | -0.2497 | -0.3480 | +0.2988 | 9.50% | n/a | 11652/0 |
| d_Relative Strength Index (14) | +0.2398 | -0.0564 | -0.0405 | 9.58% | 9.08% | 9053/2349 |
| d_Performance (Month) | +0.1359 | +0.1702 | -0.0835 | 6.56% | 17.78% | 8312/3158 |
| Performance (Week) | -0.1003 | -0.1319 | -0.0693 | 3.69% | 25.96% | 8562/3050 |
| d_Beta | +0.0930 | +0.0615 | +0.0610 | 33.01% | 4.13% | 1600/4434 |
| d_Volatility (Month) | +0.0911 | +0.1384 | -0.0550 | 14.59% | 7.20% | 5019/4702 |
| Short Float | +0.0708 | +0.2489 | -0.2029 | 10.86% | n/a | 5579/0 |
| d_Market Cap | +0.0676 | -0.0098 | +0.0626 | 8.03% | 5.88% | 4439/1299 |
| Institutional Transactions | +0.0570 | +0.0892 | -0.0007 | 17.22% | 6.56% | 2574/2421 |
| d_Analyst Recom | +0.0366 | +0.0074 | +0.0177 | 2.91% | 0.45% | 168/115 |
| d_Gross Margin | +0.0365 | +0.0295 | +0.0350 | 30.30% | -0.64% | 11/16 |
| d_Insider Transactions | +0.0332 | +0.0616 | -0.0069 | 18.70% | 1.16% | 219/160 |
| d_Relative Volume | -0.0322 | -0.0020 | -0.0052 | 8.65% | 9.67% | 1548/9839 |
| d_Short Ratio | -0.0298 | -0.0643 | +0.0564 | 3.53% | 7.44% | 2275/4789 |

## Combinations

| Pattern | n | Mean long fwd | Hit up |
|---|---|---|---|
| true_ret>3% & DOWNTREND | 1989 | 28.67% | 72.5% |
| true_ret>3% & UPTREND | 260 | 4.63% | 55.0% |
| true_ret>3% & MIXED | 245 | 2.83% | 54.7% |

## Risk dominance probes

| State | n | Mean long fwd | Mean fwd if score top quintile |
|---|---|---|---|
| EXTENDED | 165 | 17.38% | 0.45% |
| WASHED | 1766 | 51.10% | 15.91% |
