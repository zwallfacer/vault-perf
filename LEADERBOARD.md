# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-09 01:27 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,874 | -3.67% | -50.20% | -40.04% | 6.81% | -2.67 | -2.35 | -7.37 | 26.7d | $-98.61 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,580 | -5.57% | -17.65% | -16.61% | 30.27% | -0.38 | -0.33 | -0.58 | 115.1d | $-441.42 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,555 | -14.88% | -69.53% | -52.90% | 19.35% | -4.39 | -3.36 | -3.59 | 78.1d | $-447.97 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,483 | -25.47% | -92.85% | -65.76% | 34.86% | -2.05 | -1.59 | -2.66 | 100.1d | $-861.55 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,111 | -24.87% | -72.59% | -56.59% | 55.60% | -0.82 | -0.75 | -1.31 | 125.1d | $-751.74 |
| 6 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,996 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 1.6d | $+0.00 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,993 | +36.14% | +118.75% | +175.58% | 14.86% | +2.73 | +3.13 | +7.99 | 111.1d | $+529.05 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,887 | -12.45% | -322.29% | -96.80% | 22.99% | -5.69 | -6.36 | -14.02 | 14.1d | $-112.01 |
| 9 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $1,600 | -48.29% | -1347.39% | -100.00% | 64.24% | -1.62 | -1.67 | -20.97 | 13.1d | $-488.33 |
| 10 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,467 | +4.22% | +13.39% | +14.01% | 7.55% | +0.61 | +0.58 | +1.77 | 115.1d | $+354.78 |
| 66 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
