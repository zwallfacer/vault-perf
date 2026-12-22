# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-22 10:47 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,070 | +0.25% | +2.25% | +2.27% | 6.81% | +0.21 | +0.20 | +0.33 | 40.1d | $+99.46 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,496 | -7.76% | -22.04% | -20.50% | 30.27% | -0.54 | -0.49 | -0.73 | 128.5d | $-524.53 |
| 3 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $3,333 | -55.20% | -761.13% | -100.00% | 81.53% | -0.17 | -0.16 | -9.34 | 26.5d | $+214.51 |
| 4 | `0xbCCE5f6E025B7e4e80cd756f0555e81E9643E249` ✂ | $3,211 | -24.59% | -545.50% | -99.81% | 47.30% | -7.42 | -6.98 | -11.53 | 16.5d | $-1,172.51 |
| 5 | `0x7CF610c70b13beD733AA3CBCe129B7F0AD0d3FEb` † | $2,629 | +34.03% | +10085.51% | +5000102380019424955597074205602828255232.00% | 8.66% | — | — | +1164.45 | 1.2d | $+678.96 |
| 6 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,501 | -16.66% | -66.48% | -51.68% | 19.71% | -3.56 | -2.95 | -3.37 | 91.5d | $-501.51 |
| 7 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,462 | -26.15% | -84.08% | -62.27% | 34.86% | -1.95 | -1.54 | -2.41 | 113.5d | $-884.13 |
| 8 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,240 | -20.63% | -54.38% | -45.61% | 55.60% | -0.43 | -0.40 | -0.98 | 138.5d | $-632.58 |
| 9 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,006 | +36.94% | +108.34% | +151.44% | 14.86% | +2.63 | +3.01 | +7.29 | 124.5d | $+540.90 |
| 10 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,992 | -0.34% | -8.28% | -7.96% | 14.47% | +0.33 | +0.22 | -0.57 | 14.9d | $-7.03 |
| 76 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
