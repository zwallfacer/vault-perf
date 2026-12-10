# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-10 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $5,046 | -0.32% | -4.28% | -4.20% | 6.81% | -0.10 | -0.10 | -0.63 | 27.7d | $+70.58 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,679 | -2.93% | -9.20% | -8.92% | 30.27% | -0.11 | -0.10 | -0.30 | 116.1d | $-341.37 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,610 | -13.03% | -60.17% | -47.52% | 19.35% | -3.50 | -2.88 | -3.11 | 79.1d | $-392.79 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,523 | -24.34% | -87.88% | -63.47% | 34.86% | -1.91 | -1.49 | -2.52 | 101.1d | $-823.99 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,343 | -16.98% | -49.17% | -41.66% | 55.60% | -0.40 | -0.38 | -0.88 | 126.0d | $-530.09 |
| 6 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,018 | +1.11% | +159.25% | +387.33% | 0.07% | +11.87 | — | +2279.40 | 2.5d | $+22.10 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,994 | +36.18% | +117.84% | +173.41% | 14.86% | +2.72 | +3.11 | +7.93 | 112.1d | $+529.64 |
| 8 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $1,940 | -38.60% | -1002.04% | -100.00% | 64.24% | -0.23 | -0.24 | -15.60 | 14.1d | $-186.93 |
| 9 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,879 | -12.51% | -302.71% | -96.06% | 22.99% | -5.45 | -5.88 | -13.16 | 15.1d | $-113.25 |
| 10 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,447 | +2.79% | +8.79% | +9.05% | 7.55% | +0.42 | +0.41 | +1.16 | 116.1d | $+334.68 |
| 68 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
