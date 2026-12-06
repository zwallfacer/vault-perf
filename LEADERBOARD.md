# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-06 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $5,143 | +3.78% | +12.30% | +12.83% | 7.55% | +0.56 | +0.54 | +1.63 | 112.1d | $+348.50 |
| 2 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,887 | -3.40% | -52.49% | -41.38% | 6.32% | -2.81 | -2.58 | -8.31 | 23.7d | $-85.12 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,482 | -8.10% | -26.37% | -24.04% | 30.27% | -0.65 | -0.58 | -0.87 | 112.1d | $-537.31 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,461 | -18.01% | -87.55% | -61.91% | 19.35% | -5.97 | -4.33 | -4.52 | 75.1d | $-541.85 |
| 5 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,395 | -28.24% | -106.15% | -71.27% | 34.86% | -2.43 | -1.84 | -3.04 | 97.1d | $-953.82 |
| 6 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,995 | +36.26% | +122.50% | +184.41% | 14.86% | +2.78 | +3.13 | +8.24 | 108.1d | $+530.95 |
| 7 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,970 | -19.97% | -657.73% | -99.93% | 22.21% | -18.50 | -12.99 | -29.61 | 11.1d | $-284.14 |
| 8 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $1,934 | -31.94% | -95.51% | -68.35% | 55.81% | -1.30 | -1.12 | -1.71 | 122.0d | $-941.27 |
| 9 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,327 | -11.90% | -57.49% | -45.78% | 14.49% | -3.19 | -2.75 | -3.97 | 75.6d | $-178.50 |
| 10 | `0xBB36f71abfe80eD10c44e37C69ec8D3359DDD920` | $1,187 | -20.97% | -104.71% | -69.12% | 22.34% | -6.87 | -5.48 | -4.69 | 73.1d | $-314.47 |
| 60 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
