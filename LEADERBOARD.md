# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-31 11:35 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $6,909 | +3.33% | +24.75% | +27.57% | 6.81% | +1.28 | +1.19 | +3.63 | 49.1d | $+240.18 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` | $3,797 | -49.09% | -504.68% | -99.90% | 81.53% | +0.35 | +0.31 | -6.19 | 35.5d | $+668.82 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,699 | -10.05% | -36.48% | -31.92% | 19.71% | -1.59 | -1.52 | -1.85 | 100.5d | $-303.18 |
| 4 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $2,658 | -6.16% | -16.36% | -15.53% | 30.27% | -0.37 | -0.34 | -0.54 | 137.5d | $-463.39 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,657 | -5.75% | -14.22% | -13.62% | 55.60% | +0.17 | +0.16 | -0.26 | 147.5d | $-214.51 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,497 | -24.99% | -74.43% | -57.53% | 34.86% | -1.75 | -1.39 | -2.13 | 122.5d | $-845.50 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,006 | +37.16% | +101.60% | +137.24% | 14.86% | +2.55 | +2.92 | +6.84 | 133.5d | $+544.03 |
| 8 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` ✂ | $1,986 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 8.5d | $+0.00 |
| 9 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | -28.37% | -1195.59% | -100.00% | 0.00% | — | — | — | 8.7d | $-554.02 |
| 10 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,842 | -7.63% | -116.18% | -70.14% | 16.81% | -0.89 | -0.68 | -6.91 | 24.0d | $-153.12 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
