# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-12 18:56 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $4,970 | -1.75% | -20.97% | -19.07% | 6.81% | -0.91 | -0.89 | -3.08 | 30.4d | $-1.39 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,590 | -5.28% | -16.21% | -15.34% | 30.27% | -0.33 | -0.30 | -0.54 | 118.8d | $-430.47 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,558 | -14.69% | -65.54% | -50.78% | 19.35% | -3.70 | -3.00 | -3.39 | 81.8d | $-442.43 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,469 | -25.87% | -90.92% | -65.08% | 34.86% | -2.04 | -1.58 | -2.61 | 103.8d | $-874.79 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,111 | -24.74% | -70.12% | -55.31% | 55.60% | -0.73 | -0.67 | -1.26 | 128.8d | $-748.10 |
| 6 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,037 | +2.07% | +143.05% | +312.03% | 3.28% | +4.68 | +4.38 | +43.59 | 5.3d | $+41.34 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,995 | +36.25% | +115.26% | +167.38% | 14.86% | +2.70 | +3.09 | +7.76 | 114.8d | $+530.76 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,823 | -15.21% | -311.30% | -96.58% | 22.99% | -6.11 | -6.24 | -13.54 | 17.8d | $-171.27 |
| 9 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` † | $1,449 | -53.40% | -1159.58% | -100.00% | 71.42% | -0.91 | -0.91 | -16.24 | 16.8d | $-647.56 |
| 10 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,416 | +0.60% | +1.84% | +1.85% | 7.89% | +0.14 | +0.13 | +0.23 | 118.8d | $+303.79 |
| 68 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
