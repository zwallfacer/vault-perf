# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-28 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,275 | +4.21% | +33.70% | +39.11% | 6.81% | +1.68 | +1.56 | +4.95 | 45.7d | $+300.22 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` | $3,604 | -51.54% | -586.80% | -99.97% | 81.53% | +0.22 | +0.21 | -7.20 | 32.1d | $+486.13 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,550 | -6.35% | -17.30% | -16.37% | 30.27% | -0.40 | -0.37 | -0.57 | 134.1d | $-471.31 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,621 | -12.45% | -46.83% | -39.36% | 19.71% | -2.16 | -2.01 | -2.38 | 97.1d | $-375.39 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,481 | -11.35% | -28.77% | -26.31% | 55.60% | -0.02 | -0.02 | -0.52 | 144.0d | $-371.99 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,478 | -25.54% | -78.27% | -59.49% | 34.86% | -1.83 | -1.45 | -2.24 | 119.1d | $-863.83 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,010 | +37.23% | +104.49% | +143.09% | 14.86% | +2.59 | +2.97 | +7.03 | 130.1d | $+545.09 |
| 8 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` † | $1,986 | +121.63% | +8522.18% | +164830778023592299839094784.00% | 0.00% | — | — | — | 5.2d | $+1,090.14 |
| 9 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 5.2d | $+0.00 |
| 10 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,821 | -9.48% | -168.50% | -82.97% | 16.81% | -1.35 | -1.04 | -10.02 | 20.5d | $-190.54 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
