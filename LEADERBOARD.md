# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-15 23:49 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $4,956 | -2.07% | -22.53% | -20.36% | 6.81% | -1.03 | -1.02 | -3.31 | 33.6d | $-17.97 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,526 | -7.03% | -21.02% | -19.58% | 30.27% | -0.49 | -0.44 | -0.69 | 122.0d | $-496.79 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,457 | -18.02% | -77.38% | -57.40% | 19.35% | -4.32 | -3.49 | -4.00 | 85.0d | $-542.35 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,424 | -27.26% | -92.96% | -66.22% | 34.86% | -2.14 | -1.67 | -2.67 | 107.0d | $-921.32 |
| 5 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,998 | +36.64% | +113.32% | +162.62% | 14.86% | +2.69 | +3.07 | +7.63 | 118.0d | $+536.40 |
| 6 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,957 | -2.57% | -110.61% | -67.39% | 5.05% | -3.05 | -2.83 | -21.90 | 8.5d | $-51.86 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $1,947 | -30.78% | -85.12% | -63.84% | 55.60% | -0.96 | -0.87 | -1.53 | 132.0d | $-917.76 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,646 | -23.39% | -405.85% | -99.02% | 24.97% | -7.98 | -7.62 | -16.25 | 21.0d | $-347.19 |
| 9 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,352 | -9.77% | -41.72% | -35.54% | 14.49% | -1.91 | -1.77 | -2.88 | 85.5d | $-146.62 |
| 10 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,336 | -5.03% | -15.05% | -14.31% | 14.13% | -0.53 | -0.48 | -1.07 | 122.0d | $+224.54 |
| 70 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
