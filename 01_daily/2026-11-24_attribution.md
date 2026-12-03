# Factor attribution — signal 2026-11-24 → prediction day 2026-12-02

## Trade window (read this first)

| Role | Date | Meaning |
|------|------|---------|
| **Signal as-of** | **2026-11-24** | Features/scores formed from this snapshot (and deltas vs **2026-11-23**). Only data on/before this date. |
| **Prediction day** | **2026-12-02** | The trading day the forward return is for (exit snapshot). |
| **Entry price** | Price @ 2026-11-24 | Long: buy here; short: sell here. |
| **Exit price** | Price @ 2026-12-02 | Close proxy on prediction day. |
| **Return column** | `fwd_3d` | Long: exit/entry − 1; short = opposite. |

Graded **n=11742** names with valid entry and exit prices.

Provisional until multiple signal dates agree.

_Column guide: **IC** = Spearman(feature, long forward return); **IC↑** / **IC↓** = IC among names that went up / down._

## Score calibration (long fwd)
- Spearman IC(total_score, fwd_3d) = **-0.3146**

| Quintile | Mean long fwd | Hit up>1.5% | n |
|---|---|---|---|
| 1 | 22.89% | 85.3% | 2446 |
| 2 | 8.20% | 68.0% | 3285 |
| 3 | 6.78% | 40.6% | 1626 |
| 4 | 5.68% | 39.0% | 2165 |
| 5 | 6.44% | 52.9% | 2220 |

## Top |IC| features

| Feature | IC | IC↑ | IC↓ | Mean fwd when + | Mean fwd when − | n+/n− |
|---|---|---|---|---|---|---|
| Performance (Week) | -0.4394 | -0.4887 | +0.0122 | 4.78% | 12.64% | 3390/8202 |
| Performance (Month) | -0.4327 | -0.5449 | +0.1388 | 3.14% | 12.81% | 2938/8624 |
| Relative Strength Index (14) | -0.3946 | -0.3859 | +0.1551 | 10.29% | n/a | 11650/0 |
| upside_pct_lvl | +0.3750 | +0.5643 | -0.4002 | 11.11% | 0.59% | 4403/213 |
| d_Forward P/E | -0.3666 | -0.4259 | -0.0608 | 1.62% | 7.01% | 1704/1166 |
| true_ret | -0.3301 | -0.3545 | -0.1717 | 4.57% | 14.05% | 5134/6060 |
| d_Performance (YTD) | -0.3236 | -0.3259 | -0.1455 | 4.86% | 13.72% | 5199/6114 |
| d_200-Day Simple Moving Average | -0.3220 | -0.3251 | -0.1747 | 4.75% | 14.03% | 5453/6139 |
| d_Price | -0.3212 | -0.3011 | -0.1420 | 4.57% | 14.05% | 5134/6060 |
| d_Performance (Month) | -0.3108 | -0.3026 | -0.1777 | 8.60% | 11.74% | 4711/6750 |
| d_50-Day Simple Moving Average | -0.2942 | -0.3023 | -0.1944 | 6.75% | 13.33% | 5658/5951 |
| d_Performance (Quarter) | -0.2889 | -0.2938 | -0.1512 | 6.55% | 13.65% | 5484/5728 |
| d_Relative Strength Index (14) | -0.2660 | -0.2457 | -0.1233 | 4.90% | 14.14% | 5222/6118 |
| d_20-Day Simple Moving Average | -0.2551 | -0.2615 | -0.2091 | 6.79% | 13.69% | 6005/5598 |
| d_Market Cap | -0.2490 | -0.2515 | +0.1373 | 6.32% | 15.11% | 3139/2555 |
| d_Beta | -0.1691 | -0.1566 | -0.0161 | 8.08% | 11.82% | 5232/3507 |
| d_Performance (Week) | -0.1680 | -0.1967 | -0.2131 | 7.10% | 15.51% | 7353/4183 |
| d_Volatility (Month) | +0.1659 | +0.2465 | -0.2480 | 12.83% | 7.58% | 7324/2678 |
| Short Float | +0.1496 | +0.2657 | -0.1365 | 10.81% | n/a | 5583/0 |
| d_Target Price | -0.0715 | -0.0737 | +0.0509 | 5.09% | 7.75% | 158/301 |
| Relative Volume | +0.0708 | +0.0736 | -0.0502 | 10.18% | n/a | 11537/0 |
| d_Institutional Ownership | -0.0643 | -0.0354 | +0.0790 | 4.18% | 10.14% | 1315/625 |
| Institutional Transactions | +0.0431 | +0.0922 | -0.0258 | 13.05% | 9.68% | 2575/2419 |
| d_Average Volume | +0.0295 | +0.0623 | -0.0081 | 12.09% | 7.97% | 7211/3901 |
| d_Short Float | +0.0294 | +0.0364 | -0.0106 | 10.20% | 11.86% | 2601/2815 |

## Combinations

| Pattern | n | Mean long fwd | Hit up |
|---|---|---|---|
| true_ret>3% & DOWNTREND | 591 | 18.97% | 60.7% |
| true_ret>3% & UPTREND | 312 | -0.37% | 50.3% |
| true_ret>3% & MIXED | 231 | 0.95% | 53.2% |

## Risk dominance probes

| State | n | Mean long fwd | Mean fwd if score top quintile |
|---|---|---|---|
| EXTENDED | 151 | -0.79% | -3.50% |
| WASHED | 2061 | 38.36% | 27.51% |
