# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-29 11:40 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $7,019 | +4.97% | +38.52% | +45.64% | 6.81% | +1.94 | +1.78 | +5.66 | 47.1d | $+349.95 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` | $3,656 | -50.84% | -553.86% | -99.96% | 81.53% | +0.26 | +0.25 | -6.79 | 33.5d | $+538.25 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $2,664 | -5.96% | -16.06% | -15.26% | 30.27% | -0.36 | -0.33 | -0.53 | 135.5d | $-457.74 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,591 | -13.59% | -50.37% | -41.81% | 19.71% | -2.36 | -2.19 | -2.56 | 98.5d | $-409.58 |
| 5 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,466 | -25.98% | -78.66% | -59.78% | 34.86% | -1.86 | -1.47 | -2.26 | 120.5d | $-878.44 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,412 | -14.21% | -35.65% | -31.93% | 55.60% | -0.12 | -0.11 | -0.64 | 145.5d | $-452.32 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,012 | +37.42% | +103.87% | +141.66% | 14.86% | +2.59 | +2.96 | +6.99 | 131.5d | $+547.88 |
| 8 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` † | $1,986 | +121.63% | +6671.78% | +909623737578440753152.00% | 0.00% | — | — | — | 6.7d | $+1,090.14 |
| 9 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 6.7d | $+0.00 |
| 10 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,831 | -8.69% | -144.27% | -77.89% | 16.81% | -1.16 | -0.88 | -8.58 | 22.0d | $-174.63 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
