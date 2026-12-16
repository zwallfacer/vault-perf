# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-16 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $4,963 | -1.92% | -20.81% | -18.95% | 6.81% | -0.93 | -0.91 | -3.06 | 33.7d | $-10.09 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,525 | -7.05% | -21.09% | -19.65% | 30.27% | -0.49 | -0.44 | -0.70 | 122.1d | $-497.85 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,462 | -17.92% | -76.90% | -57.15% | 19.35% | -4.26 | -3.43 | -3.97 | 85.1d | $-539.29 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,423 | -27.25% | -92.86% | -66.18% | 34.86% | -2.13 | -1.65 | -2.66 | 107.1d | $-920.75 |
| 5 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,993 | +36.17% | +111.82% | +159.72% | 14.86% | +2.64 | +3.03 | +7.52 | 118.1d | $+529.49 |
| 6 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,944 | -3.05% | -130.29% | -73.37% | 5.51% | -3.47 | -3.35 | -23.64 | 8.5d | $-61.40 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $1,933 | -31.27% | -86.44% | -64.53% | 55.60% | -0.98 | -0.89 | -1.55 | 132.0d | $-931.53 |
| 8 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $1,722 | -76.53% | -1392.40% | -100.00% | 81.53% | -3.12 | -3.01 | -17.08 | 20.1d | $-1,362.93 |
| 9 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,637 | -23.81% | -412.20% | -99.10% | 25.38% | -7.95 | -7.64 | -16.24 | 21.1d | $-356.26 |
| 10 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,347 | -10.32% | -44.01% | -37.15% | 14.49% | -2.01 | -1.87 | -3.04 | 85.6d | $-154.74 |
| 70 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
