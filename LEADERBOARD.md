# buoy.finance — top 11 vaults by TVL

_Generated 2027-01-02 10:50 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $7,015 | +4.92% | +35.19% | +40.99% | 6.81% | +1.79 | +1.64 | +5.17 | 51.1d | $+346.75 |
| 2 | `0x3b412AbB90A11aFaF271270eBa9EBcac0203d2b0` | $3,789 | -49.26% | -479.84% | -99.87% | 81.53% | +0.33 | +0.30 | -5.89 | 37.5d | $+655.99 |
| 3 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $2,635 | -7.00% | -18.31% | -17.29% | 30.27% | -0.44 | -0.41 | -0.60 | 139.5d | $-487.01 |
| 4 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,542 | -15.22% | -54.22% | -44.46% | 19.71% | -2.49 | -2.33 | -2.75 | 102.5d | $-458.34 |
| 5 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,427 | -27.18% | -79.69% | -60.54% | 34.86% | -1.94 | -1.56 | -2.29 | 124.5d | $-918.62 |
| 6 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,403 | -14.78% | -36.09% | -32.33% | 55.60% | -0.12 | -0.12 | -0.65 | 149.5d | $-468.18 |
| 7 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,073 | +3.83% | +53.89% | +69.69% | 16.81% | +1.04 | +0.78 | +3.21 | 25.9d | $+75.67 |
| 8 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $2,013 | +37.49% | +101.03% | +135.83% | 14.86% | +2.56 | +2.91 | +6.80 | 135.5d | $+548.95 |
| 9 | `0xD9E830CbBf536838eB321cA64aB9D9955EC89A56` † | $2,005 | +0.55% | +8.54% | +8.89% | 0.21% | +6.55 | +18.18 | +41.34 | 23.5d | $+5.09 |
| 10 | `0x331a15Bc952218d7359e288C65b565e81fB5653F` ✂ | $1,986 | +0.00% | +0.00% | +0.00% | 0.00% | — | — | — | 10.5d | $+0.00 |
| 79 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
