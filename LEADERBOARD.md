# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-15 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $4,952 | -2.10% | -23.48% | -21.13% | 6.81% | -1.05 | -1.04 | -3.45 | 32.7d | $-19.31 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,557 | -6.16% | -18.57% | -17.44% | 30.27% | -0.40 | -0.36 | -0.61 | 121.1d | $-463.94 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,502 | -16.61% | -72.12% | -54.55% | 19.35% | -3.94 | -3.18 | -3.73 | 84.1d | $-499.96 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,427 | -27.12% | -93.29% | -66.32% | 34.86% | -2.13 | -1.66 | -2.68 | 106.1d | $-916.49 |
| 5 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,027 | +0.92% | +44.46% | +55.67% | 3.28% | +1.63 | +2.08 | +13.55 | 7.5d | $+18.18 |
| 6 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,000 | +36.52% | +113.86% | +163.95% | 14.86% | +2.68 | +3.10 | +7.66 | 117.1d | $+534.61 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $1,939 | -31.02% | -86.40% | -64.45% | 55.60% | -0.97 | -0.88 | -1.55 | 131.0d | $-924.49 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,707 | -20.59% | -374.17% | -98.48% | 23.77% | -7.24 | -7.17 | -15.74 | 20.1d | $-286.97 |
| 9 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,334 | -11.30% | -48.76% | -40.40% | 14.49% | -2.27 | -2.11 | -3.36 | 84.6d | $-169.44 |
| 10 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,333 | -5.20% | -15.66% | -14.86% | 13.03% | -0.55 | -0.50 | -1.20 | 121.1d | $+222.22 |
| 70 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
