# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-04 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $5,182 | +4.64% | +15.38% | +16.22% | 7.55% | +0.68 | +0.66 | +2.04 | 110.1d | $+391.22 |
| 2 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,979 | -1.60% | -26.99% | -23.82% | 6.32% | -1.40 | -1.30 | -4.27 | 21.7d | $+5.97 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,278 | -13.48% | -44.69% | -38.12% | 30.27% | -1.36 | -1.13 | -1.48 | 110.1d | $-741.24 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,787 | -16.27% | -62.45% | -49.42% | 30.76% | -1.52 | -1.21 | -2.03 | 95.1d | $-555.20 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,654 | -11.52% | -57.54% | -45.73% | 12.58% | -5.24 | -3.87 | -4.57 | 73.1d | $-347.29 |
| 6 | `0x98d28D00de53a9683e1C81f7Aba07a2A54E66096` † | $2,583 | -29.59% | -1317.90% | -100.00% | 61.49% | -0.58 | -0.44 | -21.43 | 8.2d | $-531.61 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,283 | -7.09% | -21.56% | -20.04% | 43.98% | -0.21 | -0.21 | -0.49 | 120.0d | $-325.46 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,996 | +36.02% | +123.96% | +188.26% | 14.86% | +2.79 | +3.20 | +8.34 | 106.1d | $+527.31 |
| 9 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,855 | -13.28% | -533.93% | -99.67% | 17.49% | -21.09 | -13.72 | -30.53 | 9.1d | $-143.32 |
| 10 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` | $1,483 | -57.85% | -206.82% | -95.44% | 76.93% | -0.65 | -0.63 | -2.69 | 102.1d | $-2,089.53 |
| 58 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
