# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-30 11:15 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $6,957 | +4.04% | +30.65% | +35.04% | 6.81% | +1.55 | +1.43 | +4.50 | 48.1d | $+287.49 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` | $3,740 | -49.73% | -526.25% | -99.93% | 81.53% | +0.32 | +0.29 | -6.46 | 34.5d | $+621.44 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $2,652 | -6.38% | -17.05% | -16.15% | 30.27% | -0.39 | -0.36 | -0.56 | 136.5d | $-469.45 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,610 | -13.04% | -47.84% | -40.11% | 19.71% | -2.23 | -2.07 | -2.43 | 99.5d | $-392.95 |
| 5 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,476 | -25.69% | -77.16% | -59.01% | 34.86% | -1.83 | -1.45 | -2.21 | 121.5d | $-868.87 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,412 | -14.32% | -35.68% | -31.96% | 55.60% | -0.12 | -0.11 | -0.64 | 146.5d | $-455.31 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,011 | +37.26% | +102.66% | +139.32% | 14.86% | +2.57 | +2.96 | +6.91 | 132.5d | $+545.56 |
| 8 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` ✂ | $1,986 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 7.5d | $+0.00 |
| 9 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 7.6d | $+0.00 |
| 10 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,856 | -6.82% | -108.35% | -67.44% | 16.81% | -0.76 | -0.57 | -6.44 | 23.0d | $-136.85 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
