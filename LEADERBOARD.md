# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-11 20:07 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,952 | -2.11% | -26.19% | -23.26% | 6.81% | -1.16 | -1.10 | -3.85 | 29.4d | $-19.94 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,583 | -5.47% | -16.94% | -15.99% | 30.27% | -0.35 | -0.31 | -0.56 | 117.9d | $-437.82 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,529 | -15.66% | -70.67% | -53.63% | 19.35% | -4.02 | -3.25 | -3.65 | 80.9d | $-471.37 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,460 | -26.18% | -92.86% | -65.93% | 34.86% | -2.08 | -1.62 | -2.66 | 102.9d | $-885.14 |
| 5 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,037 | +2.04% | +171.79% | +447.71% | 3.28% | +5.04 | +5.39 | +52.34 | 4.3d | $+40.71 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,034 | -27.68% | -79.04% | -60.36% | 55.60% | -0.87 | -0.80 | -1.42 | 127.8d | $-830.74 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,994 | +36.25% | +116.20% | +169.55% | 14.86% | +2.71 | +3.12 | +7.82 | 113.8d | $+530.67 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,799 | -16.33% | -353.16% | -97.88% | 22.99% | -6.64 | -6.85 | -15.36 | 16.9d | $-195.45 |
| 9 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $1,484 | -52.31% | -1203.94% | -100.00% | 71.42% | -0.81 | -0.79 | -16.86 | 15.9d | $-613.50 |
| 10 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,464 | +3.89% | +12.04% | +12.53% | 7.55% | +0.56 | +0.54 | +1.60 | 117.9d | $+350.06 |
| 68 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
