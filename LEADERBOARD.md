# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-25 11:05 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,248 | +3.74% | +31.73% | +36.55% | 6.81% | +1.58 | +1.47 | +4.66 | 43.1d | $+276.44 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $3,609 | -51.48% | -637.36% | -99.99% | 81.53% | +0.24 | +0.23 | -7.82 | 29.5d | $+490.86 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,557 | -6.16% | -17.10% | -16.18% | 30.27% | -0.38 | -0.35 | -0.57 | 131.5d | $-463.95 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,671 | -11.18% | -43.17% | -36.73% | 19.71% | -1.93 | -1.80 | -2.19 | 94.5d | $-337.06 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,523 | -10.77% | -27.79% | -25.48% | 55.60% | -0.01 | -0.01 | -0.50 | 141.5d | $-355.67 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,519 | -24.43% | -76.53% | -58.42% | 34.86% | -1.75 | -1.37 | -2.20 | 116.5d | $-826.97 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,006 | +37.03% | +106.03% | +146.45% | 14.86% | +2.60 | +3.00 | +7.13 | 127.5d | $+542.13 |
| 8 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` † | $1,986 | +121.63% | +16881.64% | +93689540964443372651674592882344275965419211194368.00% | 0.00% | — | — | — | 2.6d | $+1,090.14 |
| 9 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 2.6d | $+0.00 |
| 10 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,781 | -11.30% | -229.57% | -91.25% | 16.81% | -1.86 | -1.46 | -13.66 | 18.0d | $-226.94 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
