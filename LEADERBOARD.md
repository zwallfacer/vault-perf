# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-12 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,947 | -2.21% | -27.25% | -24.09% | 6.81% | -1.20 | -1.16 | -4.00 | 29.7d | $-25.04 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,591 | -5.26% | -16.27% | -15.39% | 30.27% | -0.33 | -0.29 | -0.54 | 118.1d | $-429.94 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,545 | -15.18% | -68.37% | -52.36% | 19.35% | -3.86 | -3.11 | -3.53 | 81.1d | $-457.22 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,470 | -25.85% | -91.53% | -65.32% | 34.86% | -2.04 | -1.58 | -2.63 | 103.1d | $-874.35 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,097 | -25.40% | -72.40% | -56.62% | 55.60% | -0.76 | -0.70 | -1.30 | 128.0d | $-766.54 |
| 6 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,038 | +2.16% | +173.87% | +458.56% | 3.28% | +4.89 | +4.56 | +52.98 | 4.5d | $+43.15 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,994 | +36.15% | +115.70% | +168.48% | 14.86% | +2.69 | +3.08 | +7.79 | 114.1d | $+529.29 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,826 | -15.14% | -323.48% | -97.00% | 22.99% | -6.07 | -6.21 | -14.07 | 17.1d | $-169.83 |
| 9 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $1,468 | -52.50% | -1192.99% | -100.00% | 71.42% | -0.82 | -0.77 | -16.70 | 16.1d | $-619.44 |
| 10 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,465 | +4.03% | +12.45% | +12.99% | 7.55% | +0.57 | +0.56 | +1.65 | 118.1d | $+352.06 |
| 68 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
