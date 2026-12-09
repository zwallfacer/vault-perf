# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-09 08:55 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` † | $4,960 | -1.95% | -26.43% | -23.43% | 6.81% | -1.29 | -1.15 | -3.88 | 27.0d | $-11.87 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,626 | -4.32% | -13.66% | -13.04% | 30.27% | -0.25 | -0.22 | -0.45 | 115.4d | $-394.20 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,576 | -14.01% | -65.21% | -50.47% | 19.35% | -4.06 | -3.14 | -3.37 | 78.4d | $-421.93 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,498 | -24.99% | -90.83% | -64.84% | 34.86% | -2.00 | -1.54 | -2.61 | 100.4d | $-845.63 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,164 | -22.67% | -65.99% | -52.68% | 55.60% | -0.71 | -0.64 | -1.19 | 125.4d | $-689.81 |
| 6 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $1,995 | -0.04% | -7.43% | -7.16% | 0.04% | -13.51 | -9.55 | -195.41 | 1.9d | $-0.76 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,993 | +36.18% | +118.55% | +175.08% | 14.86% | +2.73 | +3.14 | +7.98 | 111.4d | $+529.67 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,892 | -12.00% | -303.95% | -96.08% | 22.99% | -5.48 | -6.15 | -13.22 | 14.4d | $-102.35 |
| 9 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $1,561 | -49.86% | -1358.90% | -100.00% | 64.24% | -1.81 | -1.86 | -21.15 | 13.4d | $-537.27 |
| 10 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,467 | +4.13% | +13.07% | +13.67% | 7.55% | +0.59 | +0.57 | +1.73 | 115.4d | $+353.53 |
| 66 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
