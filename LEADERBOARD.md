# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-13 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $4,951 | -2.14% | -25.46% | -22.69% | 6.81% | -1.13 | -1.12 | -3.74 | 30.7d | $-21.21 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,591 | -5.25% | -16.08% | -15.23% | 30.27% | -0.32 | -0.29 | -0.53 | 119.1d | $-429.28 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,558 | -14.67% | -65.26% | -50.63% | 19.35% | -3.66 | -2.99 | -3.37 | 82.1d | $-441.91 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,473 | -25.75% | -90.30% | -64.80% | 34.86% | -2.02 | -1.58 | -2.59 | 104.1d | $-871.04 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,142 | -23.84% | -67.44% | -53.72% | 55.60% | -0.68 | -0.63 | -1.21 | 129.0d | $-722.91 |
| 6 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,037 | +2.04% | +134.21% | +277.60% | 3.28% | +4.25 | +5.06 | +40.89 | 5.5d | $+40.64 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,994 | +36.21% | +114.86% | +166.52% | 14.86% | +2.68 | +3.09 | +7.73 | 115.1d | $+530.08 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,835 | -14.69% | -296.64% | -95.96% | 22.99% | -5.67 | -5.91 | -12.90 | 18.1d | $-160.29 |
| 9 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $1,439 | -53.82% | -1151.29% | -100.00% | 71.42% | -0.93 | -0.89 | -16.12 | 17.1d | $-660.49 |
| 10 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,424 | +1.25% | +3.83% | +3.88% | 7.89% | +0.22 | +0.21 | +0.49 | 119.1d | $+312.94 |
| 68 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
