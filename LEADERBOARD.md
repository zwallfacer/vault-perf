# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-05 12:38 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $5,165 | +4.12% | +13.49% | +14.13% | 7.55% | +0.61 | +0.59 | +1.79 | 111.6d | $+365.72 |
| 2 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,956 | -2.02% | -31.81% | -27.48% | 6.32% | -1.63 | -1.52 | -5.04 | 23.1d | $-15.03 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,474 | -8.31% | -27.20% | -24.72% | 30.27% | -0.68 | -0.60 | -0.90 | 111.6d | $-545.56 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,438 | -18.43% | -90.24% | -63.12% | 18.63% | -5.74 | -4.14 | -4.84 | 74.5d | $-554.59 |
| 5 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,352 | -29.24% | -110.50% | -72.94% | 34.84% | -2.54 | -1.94 | -3.17 | 96.6d | $-987.13 |
| 6 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,995 | +36.19% | +122.83% | +185.29% | 14.86% | +2.79 | +3.15 | +8.27 | 107.5d | $+529.82 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $1,816 | -35.02% | -105.19% | -72.61% | 55.81% | -1.46 | -1.25 | -1.88 | 121.5d | $-1,028.42 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,702 | -20.16% | -696.48% | -99.96% | 21.82% | -19.57 | -13.31 | -31.92 | 10.6d | $-290.15 |
| 9 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,292 | -13.29% | -64.66% | -50.04% | 14.46% | -3.56 | -3.05 | -4.47 | 75.0d | $-199.40 |
| 10 | `0xBB36f71abfe80eD10c44e37C69ec8D3359DDD920` | $1,183 | -20.95% | -105.33% | -69.33% | 20.94% | -6.85 | -5.42 | -5.03 | 72.6d | $-314.13 |
| 59 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
