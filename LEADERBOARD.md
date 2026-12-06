# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-06 12:38 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,939 | -2.40% | -36.30% | -30.75% | 6.32% | -1.96 | -1.76 | -5.75 | 24.1d | $-34.48 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,562 | -5.96% | -19.33% | -18.07% | 30.27% | -0.42 | -0.38 | -0.64 | 112.6d | $-456.40 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,528 | -15.53% | -75.01% | -55.74% | 19.35% | -4.75 | -3.63 | -3.88 | 75.5d | $-467.46 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,492 | -25.08% | -93.81% | -66.04% | 34.86% | -2.03 | -1.58 | -2.69 | 97.6d | $-848.56 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,180 | -22.33% | -66.53% | -52.90% | 55.81% | -0.69 | -0.63 | -1.19 | 122.5d | $-670.29 |
| 6 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,994 | +36.27% | +121.96% | +183.10% | 14.86% | +2.78 | +3.13 | +8.21 | 108.5d | $+530.97 |
| 7 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,775 | -17.25% | -544.44% | -99.75% | 22.21% | -13.59 | -10.61 | -24.51 | 11.6d | $-217.58 |
| 8 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,461 | +3.78% | +12.24% | +12.77% | 7.55% | +0.56 | +0.54 | +1.62 | 112.6d | $+348.49 |
| 9 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,356 | -9.44% | -45.31% | -37.87% | 14.49% | -2.31 | -2.12 | -3.13 | 76.0d | $-141.61 |
| 10 | `0xBB36f71abfe80eD10c44e37C69ec8D3359DDD920` | $1,229 | -18.08% | -89.69% | -62.82% | 22.34% | -5.34 | -4.55 | -4.02 | 73.6d | $-271.16 |
| 60 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
