# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-19 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,204 | +2.88% | +28.71% | +32.71% | 6.81% | +1.43 | +1.46 | +4.21 | 36.7d | $+232.82 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,506 | -7.50% | -21.88% | -20.34% | 30.27% | -0.52 | -0.47 | -0.72 | 125.1d | $-514.64 |
| 3 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $3,095 | -58.43% | -924.75% | -100.00% | 81.53% | -0.43 | -0.43 | -11.34 | 23.1d | $-25.85 |
| 4 | `0xbCCE5f6E025B7e4e80cd756f0555e81E9643E249` ✂ | $2,724 | +7.92% | +221.62% | +743.86% | 6.05% | +6.64 | +23.88 | +36.63 | 13.0d | $+198.01 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,507 | -15.85% | -65.71% | -51.10% | 19.71% | -3.56 | -2.91 | -3.33 | 88.1d | $-477.32 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,484 | -25.15% | -83.36% | -61.72% | 34.86% | -1.88 | -1.46 | -2.39 | 110.1d | $-850.78 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,301 | -17.95% | -48.51% | -41.41% | 55.60% | -0.33 | -0.31 | -0.87 | 135.0d | $-557.25 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,997 | +36.65% | +110.50% | +156.38% | 14.86% | +2.64 | +3.00 | +7.44 | 121.1d | $+536.57 |
| 9 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,808 | -9.98% | -315.84% | -96.41% | 14.47% | -3.18 | -2.25 | -21.83 | 11.5d | $-200.62 |
| 10 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` ⚠ | $1,676 | -54.09% | — | — | — | — | — | — | 117.1d | $-1,954.95 |
| 70 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
