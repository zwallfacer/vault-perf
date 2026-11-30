# buoy.finance — top 11 vaults by TVL

_Generated 2026-11-30 14:28 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $5,223 | +5.35% | +18.32% | +19.53% | 7.55% | +0.79 | +0.78 | +2.43 | 106.6d | $+426.58 |
| 2 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,877 | -3.57% | -71.61% | -51.77% | 6.32% | -4.42 | -3.84 | -11.34 | 18.2d | $-93.81 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,133 | -17.36% | -59.41% | -47.93% | 30.27% | -1.95 | -1.57 | -1.96 | 106.6d | $-888.28 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,851 | -14.44% | -57.52% | -46.27% | 30.76% | -1.36 | -1.08 | -1.87 | 91.7d | $-494.34 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,765 | -7.80% | -40.87% | -34.65% | 9.66% | -4.94 | -3.82 | -4.23 | 69.6d | $-235.70 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,564 | +4.11% | +12.88% | +13.45% | 43.98% | +0.34 | +0.34 | +0.29 | 116.6d | $-49.70 |
| 7 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` | $2,082 | -41.70% | -154.31% | -86.42% | 76.93% | -0.13 | -0.13 | -2.01 | 98.6d | $-1,511.25 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,991 | +36.12% | +128.50% | +199.51% | 14.86% | +2.85 | +3.23 | +8.65 | 102.6d | $+528.89 |
| 9 | `0x98d28D00de53a9683e1C81f7Aba07a2A54E66096` † | $1,990 | +22.35% | +1714.82% | +526773434.52% | 40.88% | +5.63 | +5.74 | +41.95 | 4.8d | $+155.95 |
| 10 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,368 | -8.78% | -45.70% | -38.02% | 14.33% | -2.99 | -2.60 | -3.19 | 70.1d | $-131.70 |
| 58 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
