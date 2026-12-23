# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-23 10:03 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,139 | +1.53% | +13.58% | +14.43% | 6.81% | +0.74 | +0.69 | +1.99 | 41.0d | $+164.22 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,571 | -5.78% | -16.29% | -15.45% | 30.27% | -0.35 | -0.32 | -0.54 | 129.4d | $-449.45 |
| 3 | `0x7CF610c70b13beD733AA3CBCe129B7F0AD0d3FEb` † | $2,946 | +47.68% | +7907.82% | +1209920841789325793706956029952.00% | 8.66% | +13.55 | — | +913.02 | 2.2d | $+951.22 |
| 4 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $2,727 | -63.30% | -842.01% | -100.00% | 81.53% | -0.67 | -0.65 | -10.33 | 27.4d | $-388.04 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,552 | -14.85% | -58.64% | -46.99% | 19.71% | -2.82 | -2.55 | -2.98 | 92.4d | $-447.24 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,477 | -25.62% | -81.70% | -61.09% | 34.86% | -1.88 | -1.48 | -2.34 | 114.5d | $-866.66 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,298 | -18.08% | -47.33% | -40.67% | 55.60% | -0.29 | -0.27 | -0.85 | 139.4d | $-560.93 |
| 8 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,069 | +3.39% | +77.73% | +114.77% | 14.47% | +1.29 | +1.02 | +5.37 | 15.9d | $+67.80 |
| 9 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,008 | +37.10% | +107.97% | +150.50% | 14.86% | +2.63 | +3.00 | +7.27 | 125.4d | $+543.23 |
| 10 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` † | $1,986 | +121.63% | +75720.76% | +14851404364254191647181048740629116464755559032980647665011736891474969784408908457445005747168621097130658048905412346033743259848806827383314474344496819126647235421256694226772601547956653358280698737972817824841728.00% | 0.00% | — | — | — | 0.6d | $+1,090.14 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
