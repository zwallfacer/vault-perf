# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-20 01:00 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $5,218 | +3.19% | +30.93% | +35.59% | 6.81% | +1.55 | +1.56 | +4.54 | 37.7d | $+248.43 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,499 | -7.67% | -22.22% | -20.64% | 30.27% | -0.54 | -0.48 | -0.73 | 126.1d | $-521.34 |
| 3 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $3,208 | -56.92% | -863.47% | -100.00% | 81.53% | -0.30 | -0.31 | -10.59 | 24.1d | $+86.19 |
| 4 | `0xbCCE5f6E025B7e4e80cd756f0555e81E9643E249` ✂ | $2,684 | +7.37% | +191.65% | +535.41% | 6.05% | +5.69 | +18.65 | +31.68 | 14.0d | $+184.35 |
| 5 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,543 | -15.17% | -62.18% | -49.05% | 19.71% | -3.32 | -2.77 | -3.16 | 89.1d | $-456.92 |
| 6 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,501 | -24.90% | -81.81% | -60.97% | 34.86% | -1.85 | -1.44 | -2.35 | 111.1d | $-842.68 |
| 7 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,385 | -15.09% | -40.48% | -35.52% | 55.60% | -0.22 | -0.20 | -0.73 | 136.0d | $-476.97 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,999 | +36.48% | +109.09% | +153.47% | 14.86% | +2.62 | +2.99 | +7.34 | 122.1d | $+534.10 |
| 9 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,810 | -9.90% | -288.32% | -95.20% | 14.47% | -3.02 | -2.25 | -19.93 | 12.5d | $-199.02 |
| 10 | `0x3Bc0dc0F79421388aA10A9fDE393F73cE92B1dDE` ⚠ | $1,770 | -50.86% | — | — | — | — | — | — | 118.1d | $-1,839.35 |
| 71 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
