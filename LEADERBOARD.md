# buoy.finance — top 11 vaults by TVL

_Generated 2027-01-01 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $6,952 | +3.99% | +29.31% | +33.30% | 6.81% | +1.49 | +1.38 | +4.30 | 49.7d | $+284.18 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` | $3,815 | -48.83% | -494.27% | -99.89% | 81.53% | +0.35 | +0.33 | -6.06 | 36.1d | $+687.87 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $2,659 | -6.15% | -16.26% | -15.45% | 30.27% | -0.37 | -0.34 | -0.54 | 138.1d | $-463.10 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,624 | -12.38% | -44.71% | -37.95% | 19.71% | -2.04 | -1.94 | -2.27 | 101.1d | $-373.13 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,572 | -8.46% | -20.85% | -19.57% | 55.60% | +0.08 | +0.08 | -0.37 | 148.0d | $-290.62 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,466 | -25.96% | -76.98% | -58.99% | 34.86% | -1.84 | -1.47 | -2.21 | 123.1d | $-877.95 |
| 7 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,027 | +1.59% | +23.59% | +26.38% | 16.81% | +0.72 | +0.55 | +1.40 | 24.5d | $+30.87 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,012 | +37.46% | +101.98% | +137.79% | 14.86% | +2.56 | +2.93 | +6.86 | 134.1d | $+548.38 |
| 9 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` ✂ | $1,986 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 9.1d | $+0.00 |
| 10 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | -28.37% | -1123.09% | -100.00% | 0.00% | — | — | — | 9.2d | $-554.02 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
