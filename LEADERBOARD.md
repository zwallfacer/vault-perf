# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-29 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $6,949 | +3.93% | +30.72% | +35.16% | 6.81% | +1.56 | +1.46 | +4.51 | 46.7d | $+280.12 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` | $3,669 | -50.68% | -559.55% | -99.96% | 81.53% | +0.27 | +0.25 | -6.86 | 33.1d | $+550.12 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $2,661 | -6.07% | -16.40% | -15.57% | 30.27% | -0.37 | -0.34 | -0.54 | 135.1d | $-460.79 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,617 | -12.82% | -47.71% | -39.99% | 19.71% | -2.21 | -2.04 | -2.42 | 98.1d | $-386.31 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,477 | -11.67% | -29.36% | -26.82% | 55.60% | -0.03 | -0.03 | -0.53 | 145.0d | $-380.89 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,472 | -25.85% | -78.56% | -59.70% | 34.86% | -1.85 | -1.46 | -2.25 | 120.1d | $-874.17 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,011 | +37.40% | +104.16% | +142.26% | 14.86% | +2.59 | +2.96 | +7.01 | 131.1d | $+547.53 |
| 8 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` † | $1,986 | +121.63% | +7149.61% | +20733634778264684724224.00% | 0.00% | — | — | — | 6.2d | $+1,090.14 |
| 9 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 6.2d | $+0.00 |
| 10 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,835 | -8.21% | -139.08% | -76.57% | 16.81% | -1.07 | -0.76 | -8.27 | 21.5d | $-164.95 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
