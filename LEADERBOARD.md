# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-14 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,006 | -1.08% | -12.44% | -11.76% | 6.81% | -0.50 | -0.49 | -1.83 | 31.7d | $+32.39 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,610 | -4.76% | -14.47% | -13.78% | 30.27% | -0.28 | -0.25 | -0.48 | 120.1d | $-410.89 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,559 | -14.72% | -64.66% | -50.31% | 19.35% | -3.65 | -3.00 | -3.34 | 83.1d | $-443.19 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,480 | -25.57% | -88.79% | -64.14% | 34.86% | -1.99 | -1.56 | -2.55 | 105.1d | $-864.78 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,196 | -21.97% | -61.65% | -50.15% | 55.60% | -0.59 | -0.55 | -1.11 | 130.0d | $-670.17 |
| 6 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,055 | +2.45% | +136.82% | +286.40% | 3.28% | +4.77 | +5.18 | +41.69 | 6.5d | $+48.94 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,995 | +36.29% | +114.14% | +164.80% | 14.86% | +2.68 | +3.10 | +7.68 | 116.1d | $+531.33 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,849 | -14.20% | -271.63% | -94.66% | 22.99% | -5.30 | -5.40 | -11.81 | 19.1d | $-149.64 |
| 9 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $1,482 | -52.15% | -1053.82% | -100.00% | 71.42% | -0.74 | -0.69 | -14.76 | 18.1d | $-608.53 |
| 10 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,358 | -3.50% | -10.62% | -10.25% | 11.93% | -0.35 | -0.32 | -0.89 | 120.1d | $+246.16 |
| 69 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
