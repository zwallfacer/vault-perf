# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-23 10:55 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,135 | +1.49% | +13.24% | +14.05% | 6.81% | +0.72 | +0.70 | +1.94 | 41.1d | $+162.36 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,572 | -5.75% | -16.20% | -15.37% | 30.27% | -0.35 | -0.32 | -0.54 | 129.5d | $-448.28 |
| 3 | `0x7CF610c70b13beD733AA3CBCe129B7F0AD0d3FEb` † | $2,946 | +47.68% | +7780.59% | +427498202382513610401603649536.00% | 8.66% | +13.55 | — | +898.33 | 2.2d | $+951.22 |
| 4 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $2,750 | -63.47% | -843.18% | -100.00% | 81.53% | -0.68 | -0.66 | -10.34 | 27.5d | $-400.79 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,556 | -14.82% | -58.50% | -46.91% | 19.71% | -2.82 | -2.55 | -2.97 | 92.5d | $-446.34 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,477 | -25.72% | -81.98% | -61.24% | 34.86% | -1.89 | -1.49 | -2.35 | 114.5d | $-869.88 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,308 | -17.94% | -46.94% | -40.39% | 55.60% | -0.28 | -0.27 | -0.84 | 139.5d | $-556.94 |
| 8 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,061 | +2.88% | +65.90% | +91.50% | 14.47% | +1.16 | +0.92 | +4.56 | 16.0d | $+57.58 |
| 9 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,011 | +37.24% | +108.35% | +151.18% | 14.86% | +2.64 | +3.01 | +7.29 | 125.5d | $+545.28 |
| 10 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` † | $1,986 | +121.63% | +71343.31% | +5402723703730756215087999936457537162171814326991569297425598890813324373161987542167424683180176141129713887417800963748173971674498180578526303216381564160554760875540977157798474761608982258836429602816.00% | 0.00% | — | — | — | 0.6d | $+1,090.14 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
