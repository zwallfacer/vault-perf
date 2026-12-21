# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-21 11:12 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,181 | +2.38% | +22.27% | +24.62% | 6.81% | +1.16 | +1.17 | +3.27 | 39.1d | $+207.62 |
| 2 | `0xbCCE5f6E025B7e4e80cd756f0555e81E9643E249` ✂ | $4,184 | -6.15% | -145.15% | -77.64% | 21.76% | -2.59 | -3.24 | -6.67 | 15.5d | $-384.20 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,506 | -7.51% | -21.49% | -20.02% | 30.27% | -0.52 | -0.47 | -0.71 | 127.5d | $-514.93 |
| 4 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $3,277 | -55.84% | -799.77% | -100.00% | 81.53% | -0.22 | -0.21 | -9.81 | 25.5d | $+166.25 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,483 | -17.24% | -69.53% | -53.38% | 19.71% | -3.76 | -3.12 | -3.53 | 90.5d | $-518.82 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,466 | -25.99% | -84.31% | -62.33% | 34.86% | -1.94 | -1.52 | -2.42 | 112.5d | $-878.94 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,271 | -19.33% | -51.32% | -43.47% | 55.60% | -0.38 | -0.35 | -0.92 | 137.5d | $-596.12 |
| 8 | `0x7CF610c70b13beD733AA3CBCe129B7F0AD0d3FEb` † | $2,095 | +5.75% | +8438.66% | +42948492838104376250191642865424138240.00% | 0.00% | — | — | — | 0.2d | $+114.81 |
| 9 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,003 | +36.88% | +109.02% | +152.96% | 14.86% | +2.64 | +3.00 | +7.34 | 123.5d | $+540.00 |
| 10 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,830 | -8.71% | -227.74% | -90.77% | 14.47% | -2.39 | -1.75 | -15.74 | 14.0d | $-175.10 |
| 73 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
