# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-21 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,220 | +3.20% | +30.26% | +34.70% | 6.81% | +1.53 | +1.57 | +4.44 | 38.7d | $+249.11 |
| 2 | `0xbCCE5f6E025B7e4e80cd756f0555e81E9643E249` ✂ | $4,063 | -4.21% | -102.20% | -64.80% | 20.57% | -1.82 | -2.52 | -4.97 | 15.0d | $-301.28 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,497 | -7.75% | -22.26% | -20.68% | 30.27% | -0.54 | -0.50 | -0.74 | 127.1d | $-524.21 |
| 4 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $3,224 | -56.65% | -825.01% | -100.00% | 81.53% | -0.28 | -0.27 | -10.12 | 25.1d | $+106.64 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,513 | -16.25% | -65.86% | -51.26% | 19.71% | -3.55 | -2.97 | -3.34 | 90.1d | $-489.22 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,481 | -25.53% | -83.14% | -61.71% | 34.86% | -1.90 | -1.49 | -2.38 | 112.1d | $-863.69 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,311 | -17.83% | -47.48% | -40.72% | 55.60% | -0.32 | -0.30 | -0.85 | 137.0d | $-553.88 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,004 | +36.91% | +109.48% | +153.91% | 14.86% | +2.64 | +3.00 | +7.37 | 123.1d | $+540.38 |
| 9 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,885 | -6.65% | -179.32% | -84.36% | 14.47% | -1.72 | -1.16 | -12.39 | 13.5d | $-133.73 |
| 10 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` | $1,495 | -58.26% | -178.56% | -93.13% | 90.78% | +0.15 | +0.15 | -1.97 | 119.1d | $-2,104.26 |
| 72 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
