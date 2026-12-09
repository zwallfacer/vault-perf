# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-09 17:22 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $5,050 | -0.08% | -1.13% | -1.13% | 6.81% | +0.06 | +0.06 | -0.17 | 27.3d | $+82.69 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,675 | -2.95% | -9.32% | -9.02% | 30.27% | -0.11 | -0.10 | -0.31 | 115.8d | $-342.45 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,638 | -12.11% | -56.14% | -45.03% | 19.35% | -3.18 | -2.67 | -2.90 | 78.7d | $-365.11 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,540 | -23.93% | -86.68% | -62.87% | 34.86% | -1.88 | -1.45 | -2.49 | 100.8d | $-810.38 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,357 | -16.47% | -47.82% | -40.70% | 55.60% | -0.39 | -0.36 | -0.86 | 125.7d | $-515.77 |
| 6 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,011 | +0.75% | +124.09% | +244.26% | 0.04% | +13.51 | — | +3265.53 | 2.2d | $+15.06 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,996 | +36.39% | +118.86% | +175.58% | 14.86% | +2.75 | +3.12 | +8.00 | 111.7d | $+532.73 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,865 | -13.42% | -331.76% | -97.16% | 22.99% | -6.11 | -6.73 | -14.43 | 14.8d | $-132.84 |
| 9 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $1,784 | -42.02% | -1116.00% | -100.00% | 64.24% | -0.85 | -0.83 | -17.37 | 13.7d | $-293.31 |
| 10 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,460 | +3.80% | +11.99% | +12.49% | 7.55% | +0.55 | +0.54 | +1.59 | 115.8d | $+348.87 |
| 67 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
