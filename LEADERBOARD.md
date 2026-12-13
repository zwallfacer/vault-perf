# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-13 18:28 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,026 | -0.71% | -8.32% | -8.01% | 6.81% | -0.30 | -0.29 | -1.22 | 31.4d | $+50.81 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,621 | -4.47% | -13.61% | -13.00% | 30.27% | -0.25 | -0.22 | -0.45 | 119.8d | $-399.75 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,565 | -14.40% | -63.51% | -49.63% | 19.35% | -3.58 | -2.93 | -3.28 | 82.8d | $-433.87 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,481 | -25.51% | -88.83% | -64.14% | 34.86% | -1.99 | -1.56 | -2.55 | 104.8d | $-862.93 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,207 | -21.38% | -60.13% | -49.16% | 55.60% | -0.56 | -0.52 | -1.08 | 129.8d | $-653.62 |
| 6 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,051 | +2.18% | +126.75% | +250.40% | 3.28% | +4.53 | +5.39 | +38.62 | 6.3d | $+43.42 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,995 | +36.31% | +114.47% | +165.52% | 14.86% | +2.69 | +3.10 | +7.70 | 115.8d | $+531.61 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,846 | -14.20% | -275.62% | -94.88% | 22.99% | -5.45 | -5.48 | -11.99 | 18.8d | $-149.71 |
| 9 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $1,450 | -53.41% | -1095.96% | -100.00% | 71.42% | -0.89 | -0.86 | -15.35 | 17.8d | $-647.99 |
| 10 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,356 | -3.59% | -10.95% | -10.55% | 11.66% | -0.37 | -0.34 | -0.94 | 119.8d | $+244.78 |
| 69 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
