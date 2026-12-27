# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-27 22:18 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,225 | +3.31% | +26.55% | +29.84% | 6.81% | +1.37 | +1.28 | +3.90 | 45.5d | $+254.55 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` | $3,604 | -51.55% | -588.89% | -99.97% | 81.53% | +0.23 | +0.22 | -7.22 | 31.9d | $+486.00 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,561 | -6.06% | -16.52% | -15.67% | 30.27% | -0.37 | -0.34 | -0.55 | 134.0d | $-460.21 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,642 | -11.60% | -43.69% | -37.15% | 19.71% | -2.00 | -1.85 | -2.22 | 97.0d | $-349.89 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,548 | -9.10% | -23.08% | -21.49% | 55.60% | +0.05 | +0.05 | -0.42 | 143.9d | $-308.75 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,490 | -25.21% | -77.34% | -58.98% | 34.86% | -1.81 | -1.41 | -2.22 | 119.0d | $-852.93 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,010 | +37.09% | +104.19% | +142.58% | 14.86% | +2.59 | +2.98 | +7.01 | 129.9d | $+543.05 |
| 8 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` † | $1,986 | +121.63% | +8710.12% | +563757746092043098338099200.00% | 0.00% | — | — | — | 5.1d | $+1,090.14 |
| 9 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 5.1d | $+0.00 |
| 10 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` | $1,816 | -49.44% | -143.26% | -86.14% | 90.78% | +0.44 | +0.46 | -1.58 | 126.0d | $-1,788.57 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
