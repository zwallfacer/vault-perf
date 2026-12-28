# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-28 12:28 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,276 | +4.27% | +33.79% | +39.22% | 6.81% | +1.71 | +1.58 | +4.96 | 46.1d | $+303.06 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` | $3,616 | -51.39% | -576.41% | -99.97% | 81.53% | +0.23 | +0.22 | -7.07 | 32.5d | $+497.89 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,578 | -5.58% | -15.13% | -14.41% | 30.27% | -0.33 | -0.30 | -0.50 | 134.5d | $-441.80 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,586 | -13.75% | -51.45% | -42.50% | 19.71% | -2.39 | -2.20 | -2.61 | 97.5d | $-414.18 |
| 5 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,460 | -26.15% | -79.82% | -60.36% | 34.86% | -1.89 | -1.49 | -2.29 | 119.6d | $-884.26 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,383 | -15.13% | -38.22% | -33.92% | 55.60% | -0.15 | -0.14 | -0.69 | 144.5d | $-478.16 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,010 | +37.33% | +104.39% | +142.81% | 14.86% | +2.60 | +2.95 | +7.02 | 130.5d | $+546.59 |
| 8 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` † | $1,986 | +121.63% | +7806.45% | +1524745721446760257159168.00% | 0.00% | — | — | — | 5.7d | $+1,090.14 |
| 9 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 5.7d | $+0.00 |
| 10 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,862 | -7.22% | -125.31% | -72.76% | 16.81% | -0.89 | -0.65 | -7.45 | 21.0d | $-145.05 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
