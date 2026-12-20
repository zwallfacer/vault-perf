# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-20 09:44 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,207 | +2.93% | +28.15% | +31.98% | 6.81% | +1.44 | +1.45 | +4.13 | 38.0d | $+235.33 |
| 2 | `0xbCCE5f6E025B7e4e80cd756f0555e81E9643E249` ✂ | $4,597 | +7.49% | +189.80% | +523.54% | 6.05% | +5.79 | +18.92 | +31.37 | 14.4d | $+199.20 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,492 | -7.87% | -22.72% | -21.07% | 30.27% | -0.56 | -0.51 | -0.75 | 126.4d | $-528.71 |
| 4 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $3,244 | -56.42% | -843.05% | -100.00% | 81.53% | -0.27 | -0.26 | -10.34 | 24.4d | $+123.73 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,531 | -15.63% | -63.78% | -50.02% | 19.71% | -3.43 | -2.85 | -3.24 | 89.4d | $-470.50 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,498 | -25.03% | -81.98% | -61.07% | 34.86% | -1.86 | -1.45 | -2.35 | 111.5d | $-847.04 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,364 | -15.97% | -42.73% | -37.22% | 55.60% | -0.25 | -0.23 | -0.77 | 136.4d | $-501.67 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,005 | +36.81% | +109.76% | +154.61% | 14.86% | +2.64 | +3.02 | +7.39 | 122.4d | $+538.97 |
| 9 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,853 | -7.63% | -215.80% | -89.40% | 14.47% | -2.15 | -1.49 | -14.92 | 12.9d | $-153.34 |
| 10 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` | $1,706 | -52.55% | -161.93% | -89.95% | 90.78% | +0.30 | +0.31 | -1.78 | 118.4d | $-1,899.82 |
| 71 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
