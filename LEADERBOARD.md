# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-04 04:49 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $5,190 | +4.70% | +15.56% | +16.42% | 7.55% | +0.69 | +0.67 | +2.06 | 110.2d | $+394.31 |
| 2 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,896 | -3.24% | -54.24% | -42.38% | 6.32% | -2.78 | -2.55 | -8.59 | 21.8d | $-77.00 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,293 | -13.06% | -43.24% | -37.08% | 30.27% | -1.31 | -1.08 | -1.43 | 110.2d | $-725.39 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,745 | -17.72% | -67.89% | -52.63% | 30.76% | -1.68 | -1.35 | -2.21 | 95.3d | $-603.34 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,635 | -12.23% | -60.98% | -47.82% | 12.58% | -5.45 | -4.00 | -4.85 | 73.2d | $-368.77 |
| 6 | `0x98d28D00de53a9683e1C81f7Aba07a2A54E66096` † | $2,290 | -39.64% | -1732.09% | -100.00% | 61.49% | -1.82 | -1.34 | -28.17 | 8.4d | $-902.89 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,220 | -10.15% | -30.81% | -27.74% | 43.98% | -0.37 | -0.36 | -0.70 | 120.2d | $-400.72 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,995 | +36.00% | +123.71% | +187.68% | 14.86% | +2.78 | +3.20 | +8.32 | 106.2d | $+527.06 |
| 9 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,912 | -10.20% | -403.06% | -98.58% | 17.49% | -14.13 | -10.59 | -23.05 | 9.2d | $-77.53 |
| 10 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` | $1,459 | -59.25% | -211.52% | -95.94% | 76.93% | -0.71 | -0.70 | -2.75 | 102.2d | $-2,139.83 |
| 58 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
