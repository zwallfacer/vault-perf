# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-26 10:37 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,210 | +2.99% | +24.78% | +27.66% | 6.81% | +1.26 | +1.18 | +3.64 | 44.1d | $+238.31 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` | $3,619 | -51.35% | -615.23% | -99.98% | 81.53% | +0.24 | +0.23 | -7.55 | 30.5d | $+500.88 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,557 | -6.15% | -16.94% | -16.04% | 30.27% | -0.38 | -0.35 | -0.56 | 132.5d | $-463.48 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,615 | -12.69% | -48.50% | -40.47% | 19.71% | -2.22 | -2.06 | -2.46 | 95.5d | $-382.33 |
| 5 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,486 | -25.36% | -78.79% | -59.70% | 34.86% | -1.83 | -1.44 | -2.26 | 117.5d | $-858.05 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,455 | -12.44% | -31.89% | -28.86% | 55.60% | -0.06 | -0.06 | -0.57 | 142.4d | $-402.68 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,008 | +37.23% | +105.78% | +145.77% | 14.86% | +2.61 | +2.99 | +7.12 | 128.5d | $+545.04 |
| 8 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` † | $1,986 | +121.63% | +12297.82% | +8832215778773506826450883192465391616.00% | 0.00% | — | — | — | 3.6d | $+1,090.14 |
| 9 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 3.6d | $+0.00 |
| 10 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,798 | -10.46% | -201.69% | -88.12% | 16.81% | -1.63 | -1.25 | -12.00 | 18.9d | $-210.28 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
