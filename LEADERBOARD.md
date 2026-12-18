# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-18 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,123 | +1.23% | +12.62% | +13.37% | 6.81% | +0.70 | +0.70 | +1.85 | 35.7d | $+149.36 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,520 | -7.12% | -20.94% | -19.52% | 30.27% | -0.49 | -0.44 | -0.69 | 124.1d | $-500.21 |
| 3 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $3,194 | -57.06% | -943.99% | -100.00% | 81.53% | -0.33 | -0.32 | -11.58 | 22.1d | $+75.99 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,486 | -17.04% | -71.42% | -54.29% | 19.71% | -3.94 | -3.20 | -3.62 | 87.1d | $-512.75 |
| 5 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,463 | -26.05% | -87.16% | -63.57% | 34.86% | -1.98 | -1.56 | -2.50 | 109.1d | $-880.97 |
| 6 | `0xbCCE5f6E025B7e4e80cd756f0555e81E9643E249` ✂ | $2,444 | -2.24% | -67.99% | -49.73% | 2.24% | -9.56 | -8.28 | -30.30 | 12.0d | $-56.08 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,188 | -21.90% | -59.63% | -48.98% | 55.60% | -0.50 | -0.46 | -1.07 | 134.0d | $-668.26 |
| 8 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,053 | +2.30% | +79.60% | +119.67% | 5.51% | +2.08 | +2.30 | +14.44 | 10.5d | $+45.89 |
| 9 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,995 | +36.28% | +110.30% | +156.28% | 14.86% | +2.63 | +3.02 | +7.42 | 120.1d | $+531.17 |
| 10 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,641 | -23.60% | -373.14% | -98.58% | 27.03% | -7.41 | -6.87 | -13.80 | 23.1d | $-351.71 |
| 70 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
