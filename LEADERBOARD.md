# buoy.finance — top 11 vaults by TVL

_Generated 2027-01-02 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $6,970 | +4.26% | +30.73% | +35.11% | 6.81% | +1.57 | +1.44 | +4.51 | 50.7d | $+302.68 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` | $3,782 | -49.31% | -485.64% | -99.88% | 81.53% | +0.33 | +0.30 | -5.96 | 37.1d | $+652.18 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $2,631 | -7.15% | -18.75% | -17.68% | 30.27% | -0.46 | -0.42 | -0.62 | 139.1d | $-491.26 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,529 | -15.58% | -55.72% | -45.43% | 19.71% | -2.55 | -2.38 | -2.83 | 102.1d | $-469.16 |
| 5 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,430 | -27.04% | -79.54% | -60.44% | 34.86% | -1.93 | -1.55 | -2.28 | 124.1d | $-914.00 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,418 | -13.93% | -34.12% | -30.75% | 55.60% | -0.09 | -0.09 | -0.61 | 149.0d | $-444.48 |
| 7 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,057 | +3.09% | +44.15% | +54.46% | 16.81% | +0.93 | +0.69 | +2.63 | 25.5d | $+60.86 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,012 | +37.47% | +101.26% | +136.33% | 14.86% | +2.55 | +2.90 | +6.81 | 135.1d | $+548.57 |
| 9 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` ✂ | $1,986 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 10.1d | $+0.00 |
| 10 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | -28.37% | -1013.19% | -100.00% | 0.00% | — | — | — | 10.2d | $-554.02 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
