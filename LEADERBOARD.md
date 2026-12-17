# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-17 10:33 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,064 | +0.10% | +1.09% | +1.09% | 6.81% | +0.15 | +0.15 | +0.16 | 35.1d | $+92.27 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,556 | -6.16% | -18.22% | -17.15% | 30.27% | -0.40 | -0.36 | -0.60 | 123.5d | $-464.10 |
| 3 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $2,897 | -60.81% | -1034.29% | -100.00% | 81.53% | -0.79 | -0.76 | -12.69 | 21.5d | $-201.21 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,494 | -16.63% | -70.21% | -53.60% | 19.71% | -3.79 | -3.14 | -3.56 | 86.5d | $-500.64 |
| 5 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,456 | -26.24% | -88.27% | -64.08% | 34.86% | -2.01 | -1.57 | -2.53 | 108.5d | $-887.20 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,217 | -20.98% | -57.40% | -47.49% | 55.60% | -0.47 | -0.43 | -1.03 | 133.4d | $-642.57 |
| 7 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,036 | +1.43% | +52.56% | +68.53% | 5.51% | +1.49 | +1.48 | +9.54 | 9.9d | $+28.49 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,998 | +36.27% | +110.84% | +157.46% | 14.86% | +2.64 | +3.05 | +7.46 | 119.5d | $+531.08 |
| 9 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,659 | -22.86% | -371.18% | -98.52% | 27.03% | -7.34 | -6.75 | -13.73 | 22.5d | $-335.88 |
| 10 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` ⚠ | $1,556 | -56.65% | — | — | — | — | — | — | 115.5d | $-2,046.80 |
| 70 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
