# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-07 14:13 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,861 | -3.87% | -56.09% | -43.56% | 6.32% | -2.98 | -2.61 | -8.88 | 25.2d | $-108.98 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,551 | -6.32% | -20.29% | -18.91% | 30.27% | -0.46 | -0.41 | -0.67 | 113.6d | $-469.82 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,535 | -15.46% | -73.64% | -55.06% | 19.35% | -4.79 | -3.56 | -3.81 | 76.6d | $-465.42 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,499 | -25.00% | -92.49% | -65.50% | 34.86% | -2.02 | -1.55 | -2.65 | 98.6d | $-845.80 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,110 | -24.93% | -73.63% | -57.13% | 55.60% | -0.83 | -0.75 | -1.32 | 123.6d | $-753.49 |
| 6 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,996 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 0.1d | $+0.00 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,995 | +36.34% | +121.01% | +180.73% | 14.86% | +2.77 | +3.14 | +8.14 | 109.6d | $+532.00 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,844 | -14.31% | -413.56% | -98.85% | 22.99% | -8.96 | -7.95 | -17.99 | 12.6d | $-152.07 |
| 9 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,463 | +3.94% | +12.64% | +13.20% | 7.55% | +0.57 | +0.56 | +1.68 | 113.6d | $+350.73 |
| 10 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,317 | -12.12% | -57.39% | -45.76% | 14.49% | -2.96 | -2.65 | -3.96 | 77.1d | $-181.84 |
| 61 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
