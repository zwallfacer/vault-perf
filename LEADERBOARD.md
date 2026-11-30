# buoy.finance — top 11 vaults by TVL

_Generated 2026-11-30 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $5,270 | +6.41% | +22.07% | +23.85% | 7.55% | +0.94 | +0.92 | +2.93 | 106.1d | $+479.25 |
| 2 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,900 | -3.17% | -65.46% | -48.58% | 6.32% | -3.85 | -3.21 | -10.36 | 17.7d | $-73.18 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,114 | -17.82% | -61.32% | -49.10% | 30.27% | -2.02 | -1.63 | -2.03 | 106.1d | $-905.87 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,869 | -13.96% | -55.93% | -45.25% | 30.76% | -1.31 | -1.04 | -1.82 | 91.1d | $-478.17 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,784 | -7.14% | -37.75% | -32.40% | 9.66% | -4.48 | -3.45 | -3.91 | 69.1d | $-216.11 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,678 | +8.25% | +25.95% | +28.32% | 43.98% | +0.54 | +0.54 | +0.59 | 116.0d | $+52.13 |
| 7 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` | $2,164 | -39.63% | -147.47% | -84.71% | 76.93% | -0.06 | -0.06 | -1.92 | 98.1d | $-1,436.93 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,994 | +35.86% | +128.25% | +199.22% | 14.86% | +2.83 | +3.24 | +8.63 | 102.1d | $+524.99 |
| 9 | `0x98d28D00de53a9683e1C81f7Aba07a2A54E66096` † | $1,707 | +4.40% | +383.16% | +4150.46% | 40.88% | +2.25 | +2.89 | +9.37 | 4.2d | $-135.93 |
| 10 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,388 | -8.03% | -42.14% | -35.55% | 14.33% | -2.68 | -2.36 | -2.94 | 69.6d | $-120.47 |
| 58 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
