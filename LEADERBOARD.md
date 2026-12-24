# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-24 10:55 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,204 | +2.89% | +25.12% | +28.10% | 6.81% | +1.27 | +1.19 | +3.69 | 42.1d | $+233.45 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $3,581 | -51.84% | -664.45% | -99.99% | 81.53% | +0.22 | +0.21 | -8.15 | 28.5d | $+464.42 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,559 | -6.09% | -17.04% | -16.12% | 30.27% | -0.38 | -0.35 | -0.56 | 130.5d | $-461.29 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,593 | -13.59% | -53.07% | -43.47% | 19.71% | -2.50 | -2.28 | -2.69 | 93.5d | $-409.50 |
| 5 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,498 | -25.04% | -79.13% | -59.78% | 34.86% | -1.82 | -1.42 | -2.27 | 115.5d | $-847.35 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,430 | -13.80% | -35.87% | -32.02% | 55.60% | -0.12 | -0.11 | -0.65 | 140.5d | $-440.86 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,004 | +36.97% | +106.69% | +147.91% | 14.86% | +2.61 | +2.99 | +7.18 | 126.5d | $+541.24 |
| 8 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` † | $1,986 | +121.63% | +27357.34% | +54946466686249396658241363080344290617248750274756269616185594879338837532737536.00% | 0.00% | — | — | — | 1.6d | $+1,090.14 |
| 9 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 1.6d | $+0.00 |
| 10 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,828 | -8.84% | -190.44% | -86.38% | 14.47% | -1.36 | -0.96 | -13.16 | 17.0d | $-177.76 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
