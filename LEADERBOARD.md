# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-03 03:08 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $5,133 | +3.52% | +11.78% | +12.27% | 7.55% | +0.53 | +0.53 | +1.56 | 109.2d | $+335.95 |
| 2 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $5,020 | -0.82% | -14.43% | -13.49% | 6.32% | -0.70 | -0.64 | -2.28 | 20.7d | $+45.49 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,134 | -17.32% | -57.91% | -47.05% | 30.27% | -1.92 | -1.55 | -1.91 | 109.2d | $-886.82 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,876 | -13.64% | -52.86% | -43.35% | 30.76% | -1.24 | -0.99 | -1.72 | 94.2d | $-467.53 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,771 | -7.59% | -38.38% | -32.91% | 9.66% | -4.70 | -3.57 | -3.97 | 72.2d | $-229.46 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,536 | +3.15% | +9.66% | +9.97% | 43.98% | +0.29 | +0.29 | +0.22 | 119.1d | $-73.39 |
| 7 | `0x98d28D00de53a9683e1C81f7Aba07a2A54E66096` † | $2,376 | +45.80% | +2295.15% | +16077834807.70% | 40.88% | +7.39 | +8.69 | +56.15 | 7.3d | $+537.67 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,991 | +36.21% | +125.70% | +192.35% | 14.86% | +2.82 | +3.22 | +8.46 | 105.1d | $+530.15 |
| 9 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` | $1,803 | -49.08% | -177.08% | -91.24% | 76.93% | -0.37 | -0.37 | -2.30 | 101.2d | $-1,775.68 |
| 10 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,363 | -8.97% | -45.05% | -37.62% | 14.33% | -2.71 | -2.45 | -3.14 | 72.6d | $-134.49 |
| 58 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
