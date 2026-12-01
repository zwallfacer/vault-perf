# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-01 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $5,180 | +4.53% | +15.45% | +16.31% | 7.55% | +0.68 | +0.65 | +2.05 | 107.1d | $+386.04 |
| 2 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,884 | -3.46% | -67.65% | -49.76% | 6.32% | -4.14 | -3.51 | -10.71 | 18.7d | $-87.92 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,134 | -17.28% | -58.92% | -47.63% | 30.27% | -1.93 | -1.54 | -1.95 | 107.1d | $-885.50 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,894 | -13.09% | -51.89% | -42.66% | 30.76% | -1.20 | -0.95 | -1.69 | 92.1d | $-449.29 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,772 | -7.54% | -39.26% | -33.51% | 9.66% | -4.74 | -3.65 | -4.06 | 70.1d | $-227.90 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,642 | +7.47% | +23.29% | +25.18% | 43.98% | +0.50 | +0.51 | +0.53 | 117.0d | $+32.83 |
| 7 | `0x98d28D00de53a9683e1C81f7Aba07a2A54E66096` † | $2,308 | +41.85% | +2940.36% | +4649331324196.18% | 40.88% | +7.96 | +7.70 | +71.93 | 5.2d | $+473.30 |
| 8 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` | $2,238 | -37.78% | -139.19% | -82.59% | 76.93% | -0.00 | -0.00 | -1.81 | 99.1d | $-1,370.86 |
| 9 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,988 | +36.04% | +127.66% | +197.49% | 14.86% | +2.83 | +3.23 | +8.59 | 103.1d | $+527.72 |
| 10 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,398 | -6.85% | -35.45% | -30.73% | 14.33% | -2.13 | -1.97 | -2.47 | 70.6d | $-102.80 |
| 58 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
