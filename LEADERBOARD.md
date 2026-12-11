# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-11 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,944 | -2.28% | -28.99% | -25.41% | 6.81% | -1.25 | -1.24 | -4.26 | 28.7d | $-28.14 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,605 | -4.89% | -15.25% | -14.47% | 30.27% | -0.29 | -0.26 | -0.50 | 117.1d | $-415.84 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,546 | -15.07% | -68.68% | -52.50% | 19.35% | -3.85 | -3.09 | -3.55 | 80.1d | $-453.67 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,477 | -25.55% | -91.32% | -65.16% | 34.86% | -2.02 | -1.56 | -2.62 | 102.1d | $-864.08 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,132 | -23.72% | -68.16% | -54.07% | 55.60% | -0.68 | -0.64 | -1.23 | 127.0d | $-719.57 |
| 6 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,997 | +36.39% | +117.49% | +172.38% | 14.86% | +2.72 | +3.10 | +7.91 | 113.1d | $+532.81 |
| 7 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,977 | -0.97% | -100.00% | -63.39% | 2.38% | -3.79 | -3.47 | -41.93 | 3.5d | $-19.35 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,892 | -11.82% | -268.34% | -94.25% | 22.99% | -4.94 | -5.20 | -11.67 | 16.1d | $-98.52 |
| 9 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,471 | +4.46% | +13.90% | +14.57% | 7.55% | +0.63 | +0.61 | +1.84 | 117.1d | $+358.10 |
| 10 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,331 | -11.16% | -50.56% | -41.49% | 14.49% | -2.36 | -2.15 | -3.49 | 80.6d | $-167.36 |
| 68 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
