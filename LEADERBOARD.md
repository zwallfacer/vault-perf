# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-07 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,972 | -1.73% | -25.67% | -22.81% | 6.32% | -1.34 | -1.19 | -4.06 | 24.7d | $-0.74 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,556 | -6.14% | -19.82% | -18.50% | 30.27% | -0.44 | -0.39 | -0.66 | 113.1d | $-463.21 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,530 | -15.81% | -75.88% | -56.22% | 19.35% | -4.94 | -3.66 | -3.92 | 76.1d | $-476.11 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,497 | -25.39% | -94.46% | -66.37% | 34.86% | -2.06 | -1.60 | -2.71 | 98.1d | $-858.83 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,162 | -24.55% | -72.83% | -56.64% | 55.81% | -0.80 | -0.73 | -1.31 | 123.0d | $-732.87 |
| 6 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,996 | +36.37% | +121.73% | +182.43% | 14.86% | +2.77 | +3.11 | +8.19 | 109.1d | $+532.50 |
| 7 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,787 | -16.86% | -509.35% | -99.62% | 22.99% | -11.56 | -9.93 | -22.15 | 12.1d | $-206.83 |
| 8 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,465 | +4.11% | +13.27% | +13.89% | 7.55% | +0.60 | +0.58 | +1.76 | 113.1d | $+353.23 |
| 9 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,347 | -10.44% | -49.80% | -40.90% | 14.49% | -2.59 | -2.36 | -3.44 | 76.6d | $-156.67 |
| 10 | `0xBB36f71abfe80eD10c44e37C69ec8D3359DDD920` | $1,226 | -18.39% | -90.56% | -63.24% | 22.34% | -5.42 | -4.61 | -4.05 | 74.1d | $-275.72 |
| 60 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
