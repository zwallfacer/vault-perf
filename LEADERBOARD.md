# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-31 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $6,919 | +3.51% | +26.36% | +29.57% | 6.81% | +1.34 | +1.25 | +3.87 | 48.7d | $+252.52 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` | $3,790 | -49.01% | -510.17% | -99.91% | 81.53% | +0.35 | +0.32 | -6.26 | 35.1d | $+674.92 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,690 | -9.66% | -35.25% | -30.98% | 19.71% | -1.51 | -1.45 | -1.79 | 100.1d | $-291.71 |
| 4 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $2,658 | -6.18% | -16.46% | -15.62% | 30.27% | -0.37 | -0.34 | -0.54 | 137.1d | $-463.91 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,523 | -8.08% | -20.07% | -18.88% | 55.60% | +0.09 | +0.09 | -0.36 | 147.0d | $-280.17 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,498 | -24.63% | -73.63% | -57.06% | 34.86% | -1.72 | -1.36 | -2.11 | 122.1d | $-833.67 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,008 | +37.29% | +102.30% | +138.56% | 14.86% | +2.56 | +2.93 | +6.88 | 133.1d | $+545.98 |
| 8 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` ✂ | $1,986 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 8.1d | $+0.00 |
| 9 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | -28.37% | -1259.71% | -100.00% | 0.00% | — | — | — | 8.2d | $-554.02 |
| 10 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,829 | -8.11% | -125.80% | -73.07% | 16.81% | -0.98 | -0.75 | -7.48 | 23.5d | $-162.70 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
