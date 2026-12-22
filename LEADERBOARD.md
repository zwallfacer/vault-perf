# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-22 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,126 | +1.34% | +12.30% | +13.00% | 6.81% | +0.67 | +0.63 | +1.81 | 39.7d | $+154.60 |
| 2 | `0xbCCE5f6E025B7e4e80cd756f0555e81E9643E249` ✂ | $3,629 | -18.03% | -410.29% | -98.92% | 33.06% | -5.77 | -5.79 | -12.41 | 16.0d | $-892.30 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,477 | -8.28% | -23.59% | -21.82% | 30.27% | -0.59 | -0.54 | -0.78 | 128.1d | $-544.15 |
| 4 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $3,314 | -55.44% | -776.47% | -100.00% | 81.53% | -0.18 | -0.18 | -9.52 | 26.1d | $+196.32 |
| 5 | `0x7CF610c70b13beD733AA3CBCe129B7F0AD0d3FEb` † | $2,799 | +40.03% | +17739.27% | +6284277655226611758522450362743408265133240114345496037517854507008.00% | 2.74% | — | — | +6464.85 | 0.8d | $+798.63 |
| 6 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,477 | -17.40% | -69.74% | -53.52% | 19.71% | -3.76 | -3.10 | -3.54 | 91.1d | $-523.68 |
| 7 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,461 | -26.16% | -84.42% | -62.42% | 34.86% | -1.95 | -1.54 | -2.42 | 113.1d | $-884.55 |
| 8 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,226 | -21.02% | -55.58% | -46.42% | 55.60% | -0.44 | -0.41 | -1.00 | 138.0d | $-643.58 |
| 9 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,008 | +37.05% | +109.01% | +152.76% | 14.86% | +2.64 | +3.02 | +7.33 | 124.1d | $+542.41 |
| 10 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,942 | -2.86% | -71.83% | -51.75% | 14.47% | -0.44 | -0.29 | -4.96 | 14.5d | $-57.65 |
| 76 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
