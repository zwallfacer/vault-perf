# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-17 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,029 | -0.61% | -6.38% | -6.20% | 6.81% | -0.21 | -0.21 | -0.94 | 34.7d | $+56.32 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,544 | -6.52% | -19.33% | -18.12% | 30.27% | -0.44 | -0.39 | -0.64 | 123.1d | $-477.50 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,461 | -17.95% | -76.13% | -56.79% | 19.71% | -4.24 | -3.43 | -3.86 | 86.1d | $-540.21 |
| 4 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $2,429 | -67.13% | -1163.37% | -100.00% | 81.53% | -1.56 | -1.47 | -14.27 | 21.1d | $-668.23 |
| 5 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,419 | -27.37% | -92.42% | -66.03% | 34.86% | -2.13 | -1.66 | -2.65 | 108.1d | $-924.86 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,080 | -26.00% | -71.33% | -56.22% | 55.60% | -0.71 | -0.64 | -1.28 | 133.0d | $-783.45 |
| 7 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,015 | +0.35% | +13.54% | +14.47% | 5.51% | +0.50 | +0.56 | +2.46 | 9.5d | $+6.87 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,994 | +36.18% | +110.93% | +157.75% | 14.86% | +2.63 | +3.04 | +7.46 | 119.1d | $+529.75 |
| 9 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,655 | -23.16% | -382.82% | -98.72% | 27.03% | -7.47 | -6.85 | -14.16 | 22.1d | $-342.32 |
| 10 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,389 | -7.34% | -30.95% | -27.49% | 14.49% | -1.33 | -1.24 | -2.14 | 86.6d | $-110.10 |
| 70 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
