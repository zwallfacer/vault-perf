# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-19 09:38 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,206 | +2.91% | +28.71% | +32.71% | 6.81% | +1.44 | +1.48 | +4.21 | 37.0d | $+234.27 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,495 | -7.78% | -22.65% | -21.00% | 30.27% | -0.55 | -0.50 | -0.75 | 125.4d | $-525.40 |
| 3 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $3,046 | -58.34% | -909.18% | -100.00% | 81.53% | -0.43 | -0.42 | -11.15 | 23.4d | $-19.38 |
| 4 | `0xbCCE5f6E025B7e4e80cd756f0555e81E9643E249` ✂ | $2,684 | +7.37% | +200.80% | +594.06% | 6.05% | +6.18 | +22.38 | +33.19 | 13.4d | $+184.35 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,544 | -15.08% | -62.24% | -49.07% | 19.71% | -3.32 | -2.75 | -3.16 | 88.4d | $-454.06 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,508 | -24.71% | -81.64% | -60.85% | 34.86% | -1.84 | -1.43 | -2.34 | 110.5d | $-836.14 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,344 | -16.43% | -44.28% | -38.35% | 55.60% | -0.27 | -0.25 | -0.80 | 135.4d | $-514.53 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,993 | +36.21% | +108.86% | +153.20% | 14.86% | +2.61 | +2.99 | +7.32 | 121.4d | $+530.14 |
| 9 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,813 | -9.79% | -300.19% | -95.75% | 14.47% | -3.10 | -2.20 | -20.75 | 11.9d | $-196.64 |
| 10 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` ⚠ | $1,630 | -54.25% | — | — | — | — | — | — | 117.4d | $-1,960.57 |
| 70 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
