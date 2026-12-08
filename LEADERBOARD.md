# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-08 08:09 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,723 | -6.66% | -93.70% | -62.08% | 6.81% | -4.50 | -3.69 | -13.76 | 26.0d | $-250.08 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,572 | -5.73% | -18.30% | -17.17% | 30.27% | -0.40 | -0.35 | -0.60 | 114.4d | $-447.75 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,556 | -14.74% | -69.56% | -52.88% | 19.35% | -4.38 | -3.37 | -3.59 | 77.4d | $-444.00 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,493 | -25.11% | -92.21% | -65.42% | 34.86% | -2.02 | -1.56 | -2.65 | 99.4d | $-849.63 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,146 | -23.57% | -69.18% | -54.57% | 55.60% | -0.76 | -0.69 | -1.24 | 124.3d | $-715.14 |
| 6 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,996 | +36.29% | +120.04% | +178.47% | 14.86% | +2.75 | +3.14 | +8.08 | 110.4d | $+531.36 |
| 7 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,996 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 0.8d | $+0.00 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,886 | -12.38% | -337.85% | -97.29% | 22.99% | -5.83 | -6.42 | -14.69 | 13.4d | $-110.59 |
| 9 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $1,771 | -42.94% | -1268.04% | -100.00% | 64.24% | -1.00 | -0.95 | -19.74 | 12.4d | $-321.87 |
| 10 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,453 | +3.32% | +10.58% | +10.97% | 7.55% | +0.49 | +0.48 | +1.40 | 114.4d | $+342.01 |
| 63 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
