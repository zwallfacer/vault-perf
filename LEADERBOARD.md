# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-16 14:52 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $4,964 | -1.92% | -20.44% | -18.64% | 6.81% | -0.93 | -0.91 | -3.00 | 34.2d | $-9.98 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,495 | -7.83% | -23.30% | -21.55% | 30.27% | -0.56 | -0.51 | -0.77 | 122.6d | $-527.22 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,434 | -18.93% | -80.66% | -59.10% | 19.35% | -4.52 | -3.66 | -4.17 | 85.6d | $-569.41 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,409 | -27.66% | -93.77% | -66.63% | 34.86% | -2.17 | -1.70 | -2.69 | 107.7d | $-934.57 |
| 5 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $2,204 | -70.85% | -1252.93% | -100.00% | 81.53% | -2.17 | -2.05 | -15.37 | 20.6d | $-943.00 |
| 6 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,993 | +36.31% | +111.71% | +159.36% | 14.86% | +2.65 | +3.05 | +7.52 | 118.6d | $+531.59 |
| 7 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,982 | -1.46% | -58.35% | -44.44% | 5.51% | -1.50 | -1.35 | -10.59 | 9.1d | $-29.48 |
| 8 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $1,921 | -31.65% | -87.12% | -64.92% | 55.60% | -1.00 | -0.91 | -1.57 | 132.6d | $-942.31 |
| 9 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,607 | -25.25% | -425.55% | -99.26% | 27.03% | -8.49 | -8.04 | -15.74 | 21.7d | $-387.32 |
| 10 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,350 | -10.05% | -42.59% | -36.17% | 14.49% | -1.96 | -1.82 | -2.94 | 86.1d | $-150.77 |
| 70 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
