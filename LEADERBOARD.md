# buoy.finance — top 11 vaults by TVL

_Generated 2027-01-01 11:51 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $6,911 | +3.34% | +24.30% | +27.01% | 6.81% | +1.26 | +1.16 | +3.57 | 50.1d | $+240.66 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` | $3,825 | -48.68% | -486.64% | -99.87% | 81.53% | +0.36 | +0.32 | -5.97 | 36.5d | $+699.10 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $2,656 | -6.23% | -16.42% | -15.59% | 30.27% | -0.38 | -0.35 | -0.54 | 138.5d | $-465.32 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,636 | -12.11% | -43.53% | -37.12% | 19.71% | -1.99 | -1.89 | -2.21 | 101.5d | $-364.93 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,624 | -6.56% | -16.12% | -15.36% | 55.60% | +0.14 | +0.13 | -0.29 | 148.5d | $-237.36 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,484 | -25.43% | -75.13% | -57.98% | 34.86% | -1.79 | -1.42 | -2.16 | 123.6d | $-860.29 |
| 7 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,033 | +1.78% | +26.03% | +29.43% | 16.81% | +0.75 | +0.57 | +1.55 | 25.0d | $+34.77 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,010 | +37.38% | +101.44% | +136.76% | 14.86% | +2.56 | +2.92 | +6.83 | 134.5d | $+547.32 |
| 9 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` ✂ | $1,986 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 9.5d | $+0.00 |
| 10 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | -28.37% | -1070.59% | -100.00% | 0.00% | — | — | — | 9.7d | $-554.02 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
