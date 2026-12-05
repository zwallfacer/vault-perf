# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-05 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $5,239 | +5.75% | +18.91% | +20.18% | 7.55% | +0.82 | +0.80 | +2.51 | 111.1d | $+446.54 |
| 2 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,949 | -2.15% | -34.69% | -29.58% | 6.32% | -1.76 | -1.63 | -5.49 | 22.7d | $-21.94 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,508 | -7.41% | -24.37% | -22.37% | 30.27% | -0.58 | -0.51 | -0.81 | 111.1d | $-511.48 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,492 | -17.34% | -85.44% | -60.87% | 17.54% | -5.84 | -4.21 | -4.87 | 74.1d | $-521.79 |
| 5 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,403 | -28.28% | -107.40% | -71.70% | 33.95% | -2.45 | -1.87 | -3.16 | 96.1d | $-955.03 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $1,993 | -30.75% | -92.72% | -66.98% | 52.90% | -1.24 | -1.07 | -1.75 | 121.0d | $-907.82 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,989 | +36.03% | +122.83% | +185.49% | 14.86% | +2.77 | +3.17 | +8.27 | 107.1d | $+527.46 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,750 | -18.15% | -657.32% | -99.93% | 19.85% | -17.28 | -12.52 | -33.12 | 10.1d | $-247.32 |
| 9 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,330 | -11.75% | -57.54% | -45.78% | 14.33% | -3.20 | -2.79 | -4.02 | 74.6d | $-176.30 |
| 10 | `0xBB36f71abfe80eD10c44e37C69ec8D3359DDD920` | $1,214 | -19.50% | -98.68% | -66.64% | 19.49% | -6.65 | -5.31 | -5.06 | 72.1d | $-292.33 |
| 58 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
