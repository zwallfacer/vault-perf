# buoy.finance — top 11 vaults by TVL

_Generated 2026-11-29 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $5,314 | +7.15% | +24.83% | +27.10% | 7.55% | +1.04 | +1.02 | +3.29 | 105.1d | $+515.60 |
| 2 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,877 | -3.61% | -79.16% | -55.35% | 6.32% | -4.61 | -3.90 | -12.53 | 16.7d | $-95.74 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,117 | -17.77% | -61.74% | -49.33% | 30.27% | -2.02 | -1.63 | -2.04 | 105.1d | $-904.05 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,865 | -14.20% | -57.51% | -46.22% | 30.76% | -1.34 | -1.07 | -1.87 | 90.1d | $-486.03 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,771 | -7.66% | -41.10% | -34.79% | 9.66% | -4.91 | -3.82 | -4.25 | 68.1d | $-231.77 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,534 | +2.58% | +8.18% | +8.41% | 43.98% | +0.26 | +0.26 | +0.19 | 115.0d | $-87.54 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,992 | +36.05% | +130.20% | +204.00% | 14.86% | +2.86 | +3.25 | +8.76 | 101.1d | $+527.76 |
| 8 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` | $1,649 | -54.22% | -203.86% | -94.70% | 76.93% | -0.72 | -0.70 | -2.65 | 97.1d | $-1,959.80 |
| 9 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,356 | -9.76% | -51.95% | -42.11% | 14.33% | -3.41 | -3.02 | -3.63 | 68.6d | $-146.37 |
| 10 | `0xBB36f71abfe80eD10c44e37C69ec8D3359DDD920` | $1,303 | -13.20% | -72.89% | -54.24% | 14.76% | -6.18 | -5.19 | -4.94 | 66.1d | $-197.96 |
| 57 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
