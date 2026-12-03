# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-03 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $5,144 | +3.80% | +12.70% | +13.28% | 7.55% | +0.57 | +0.56 | +1.68 | 109.1d | $+349.50 |
| 2 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $5,016 | -0.89% | -15.72% | -14.61% | 6.32% | -0.77 | -0.70 | -2.49 | 20.7d | $+41.97 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,136 | -17.24% | -57.69% | -46.91% | 30.27% | -1.91 | -1.54 | -1.91 | 109.1d | $-883.85 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,867 | -13.91% | -53.96% | -44.07% | 30.76% | -1.27 | -1.01 | -1.75 | 94.1d | $-476.56 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,768 | -7.67% | -38.87% | -33.27% | 9.66% | -4.76 | -3.66 | -4.02 | 72.1d | $-232.08 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,533 | +2.93% | +8.97% | +9.25% | 43.98% | +0.28 | +0.28 | +0.20 | 119.0d | $-78.93 |
| 7 | `0x98d28D00de53a9683e1C81f7Aba07a2A54E66096` † | $2,378 | +45.90% | +2328.47% | +21006638470.82% | 40.88% | +7.40 | +8.70 | +56.96 | 7.2d | $+539.28 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,995 | +36.16% | +125.65% | +192.28% | 14.86% | +2.81 | +3.21 | +8.46 | 105.1d | $+529.48 |
| 9 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` | $1,887 | -47.22% | -170.52% | -90.05% | 76.93% | -0.31 | -0.31 | -2.22 | 101.1d | $-1,708.99 |
| 10 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,369 | -8.99% | -45.21% | -37.73% | 14.33% | -2.72 | -2.45 | -3.16 | 72.6d | $-134.82 |
| 58 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
