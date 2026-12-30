# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-30 01:12 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $7,032 | +5.18% | +39.69% | +47.25% | 6.81% | +1.98 | +1.86 | +5.83 | 47.7d | $+364.09 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` | $3,737 | -49.76% | -533.13% | -99.94% | 81.53% | +0.32 | +0.29 | -6.54 | 34.1d | $+618.61 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $2,666 | -5.89% | -15.80% | -15.03% | 30.27% | -0.35 | -0.32 | -0.52 | 136.1d | $-455.73 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,581 | -13.94% | -51.35% | -42.48% | 19.71% | -2.42 | -2.25 | -2.61 | 99.1d | $-419.87 |
| 5 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,457 | -26.21% | -79.00% | -59.99% | 34.86% | -1.88 | -1.50 | -2.27 | 121.1d | $-886.27 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,352 | -16.12% | -40.28% | -35.55% | 55.60% | -0.18 | -0.17 | -0.72 | 146.1d | $-505.90 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,011 | +37.31% | +103.11% | +140.19% | 14.86% | +2.57 | +2.96 | +6.94 | 132.1d | $+546.19 |
| 8 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` † | $1,986 | +121.63% | +6150.67% | +30064066270162862080.00% | 0.00% | — | — | — | 7.2d | $+1,090.14 |
| 9 | `0xB98C994ECaf79fE97dFa13Ee9A53e96667D3e0d3` † | $1,953 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 7.2d | $+0.00 |
| 10 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,899 | -4.94% | -80.03% | -55.99% | 16.81% | -0.42 | -0.29 | -4.76 | 22.5d | $-99.46 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
