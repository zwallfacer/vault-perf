# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-01 21:57 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $5,160 | +4.26% | +14.41% | +15.15% | 7.55% | +0.64 | +0.62 | +1.91 | 108.0d | $+372.56 |
| 2 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,903 | -3.09% | -57.81% | -44.41% | 6.32% | -3.67 | -2.97 | -9.15 | 19.5d | $-69.49 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,112 | -17.89% | -60.49% | -48.65% | 30.27% | -2.02 | -1.62 | -2.00 | 107.9d | $-908.50 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,923 | -12.36% | -48.51% | -40.41% | 30.76% | -1.11 | -0.87 | -1.58 | 93.0d | $-424.73 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,789 | -6.97% | -35.88% | -31.06% | 9.66% | -4.31 | -3.32 | -3.71 | 70.9d | $-211.06 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,714 | +10.03% | +31.05% | +34.44% | 43.98% | +0.62 | +0.63 | +0.71 | 117.9d | $+95.95 |
| 7 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` | $2,319 | -35.57% | -129.90% | -79.92% | 76.93% | +0.07 | +0.07 | -1.69 | 100.0d | $-1,291.63 |
| 8 | `0x98d28D00de53a9683e1C81f7Aba07a2A54E66096` † | $2,317 | +42.41% | +2550.62% | +171548353185.38% | 40.88% | +8.05 | +7.77 | +62.40 | 6.1d | $+482.31 |
| 9 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,993 | +36.01% | +126.48% | +194.53% | 14.86% | +2.83 | +3.22 | +8.51 | 103.9d | $+527.23 |
| 10 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,404 | -6.43% | -32.86% | -28.80% | 14.33% | -1.99 | -1.81 | -2.29 | 71.4d | $-96.47 |
| 58 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
