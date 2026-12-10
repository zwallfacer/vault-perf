# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-10 18:56 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,937 | -2.42% | -31.05% | -26.97% | 6.81% | -1.35 | -1.29 | -4.56 | 28.4d | $-35.25 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,616 | -4.63% | -14.45% | -13.75% | 30.27% | -0.27 | -0.24 | -0.48 | 116.8d | $-405.76 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,549 | -15.01% | -68.66% | -52.48% | 19.35% | -3.89 | -3.14 | -3.55 | 79.8d | $-452.10 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,494 | -25.14% | -90.11% | -64.58% | 34.86% | -1.99 | -1.55 | -2.58 | 101.8d | $-850.66 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,178 | -22.54% | -64.88% | -52.06% | 55.60% | -0.64 | -0.59 | -1.17 | 126.8d | $-686.20 |
| 6 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,000 | +0.15% | +17.18% | +18.72% | 1.87% | +1.08 | +1.18 | +9.17 | 3.3d | $+3.09 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,997 | +36.39% | +117.76% | +172.99% | 14.86% | +2.73 | +3.13 | +7.92 | 112.8d | $+532.80 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,883 | -12.42% | -286.41% | -95.30% | 22.99% | -5.41 | -5.83 | -12.46 | 15.8d | $-111.37 |
| 9 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,472 | +4.60% | +14.38% | +15.09% | 7.55% | +0.65 | +0.63 | +1.91 | 116.8d | $+360.13 |
| 10 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $1,398 | -55.37% | -1364.82% | -100.00% | 64.71% | -1.50 | -1.51 | -21.09 | 14.8d | $-708.96 |
| 68 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
