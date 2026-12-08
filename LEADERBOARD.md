# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-08 14:54 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,782 | -5.48% | -76.23% | -54.34% | 6.81% | -4.01 | -3.44 | -11.19 | 26.2d | $-190.20 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,556 | -6.10% | -19.43% | -18.17% | 30.27% | -0.43 | -0.39 | -0.64 | 114.7d | $-461.80 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,542 | -15.34% | -72.11% | -54.29% | 19.35% | -4.55 | -3.50 | -3.73 | 77.6d | $-461.90 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,486 | -25.31% | -92.67% | -65.65% | 34.86% | -2.04 | -1.58 | -2.66 | 99.7d | $-856.19 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,091 | -25.33% | -74.17% | -57.49% | 55.60% | -0.84 | -0.77 | -1.33 | 124.6d | $-764.54 |
| 6 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,998 | +36.50% | +120.41% | +179.12% | 14.86% | +2.77 | +3.12 | +8.10 | 110.6d | $+534.34 |
| 7 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,996 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 1.1d | $+0.00 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,921 | -10.63% | -284.12% | -95.04% | 22.99% | -5.00 | -5.63 | -12.36 | 13.7d | $-72.95 |
| 9 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $1,698 | -45.40% | -1310.97% | -100.00% | 64.24% | -1.31 | -1.23 | -20.41 | 12.6d | $-398.58 |
| 10 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,455 | +3.36% | +10.69% | +11.08% | 7.55% | +0.50 | +0.49 | +1.42 | 114.7d | $+342.59 |
| 65 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
