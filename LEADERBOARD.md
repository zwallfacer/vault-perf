# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-27 10:43 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,226 | +3.29% | +26.68% | +30.02% | 6.81% | +1.36 | +1.27 | +3.92 | 45.1d | $+253.61 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` | $3,598 | -51.63% | -598.87% | -99.98% | 81.53% | +0.22 | +0.21 | -7.35 | 31.5d | $+479.92 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,546 | -6.45% | -17.63% | -16.66% | 30.27% | -0.41 | -0.38 | -0.58 | 133.5d | $-474.83 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,648 | -11.75% | -44.46% | -37.68% | 19.71% | -2.03 | -1.88 | -2.26 | 96.5d | $-354.27 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,504 | -10.85% | -27.60% | -25.33% | 55.60% | -0.01 | -0.01 | -0.50 | 143.4d | $-357.81 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,494 | -25.13% | -77.41% | -59.00% | 34.86% | -1.80 | -1.41 | -2.22 | 118.5d | $-850.32 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,007 | +37.07% | +104.52% | +143.27% | 14.86% | +2.59 | +2.98 | +7.03 | 129.5d | $+542.73 |
| 8 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` † | $1,986 | +121.63% | +9621.38% | +219066120258869793768515567616.00% | 0.00% | — | — | — | 4.6d | $+1,090.14 |
| 9 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 4.6d | $+0.00 |
| 10 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` | $1,809 | -49.32% | -143.46% | -86.15% | 90.78% | +0.44 | +0.46 | -1.58 | 125.5d | $-1,784.20 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
