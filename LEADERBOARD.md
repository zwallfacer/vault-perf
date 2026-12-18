# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-18 10:03 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,146 | +1.70% | +17.26% | +18.66% | 6.81% | +0.92 | +0.93 | +2.53 | 36.0d | $+173.16 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,501 | -7.59% | -22.25% | -20.66% | 30.27% | -0.53 | -0.48 | -0.74 | 124.4d | $-518.01 |
| 3 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $3,178 | -57.25% | -931.25% | -100.00% | 81.53% | -0.35 | -0.35 | -11.42 | 22.4d | $+61.81 |
| 4 | `0xbCCE5f6E025B7e4e80cd756f0555e81E9643E249` ✂ | $2,489 | +0.36% | +10.68% | +11.25% | 2.24% | +1.01 | +1.56 | +4.76 | 12.4d | $+9.10 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,464 | -17.96% | -74.97% | -56.24% | 19.71% | -4.20 | -3.42 | -3.80 | 87.4d | $-540.47 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,447 | -26.57% | -88.58% | -64.28% | 34.86% | -2.03 | -1.60 | -2.54 | 109.5d | $-898.14 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,146 | -23.73% | -64.44% | -52.08% | 55.60% | -0.57 | -0.53 | -1.16 | 134.4d | $-719.73 |
| 8 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,046 | +1.94% | +64.73% | +89.87% | 5.51% | +1.78 | +1.94 | +11.75 | 10.9d | $+38.62 |
| 9 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,998 | +36.47% | +110.53% | +156.60% | 14.86% | +2.64 | +3.01 | +7.44 | 120.4d | $+533.94 |
| 10 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,615 | -24.84% | -386.48% | -98.82% | 27.03% | -7.79 | -7.13 | -14.30 | 23.5d | $-378.42 |
| 70 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
