# buoy.finance — top 11 vaults by TVL

_Generated 2026-12-14 20:01 UTC. Time-weighted, net of fees and funding._

Ranked by TVL. Vaults are identified by address only.

| # | Address | TVL | TWR | APR | APY | Max DD | Sharpe | Sortino | Calmar | Window | Net P&L |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | `0x1af42a9937C2E0D0446e3Ea9659725Eff909A14E` | $4,973 | -1.73% | -19.46% | -17.82% | 6.81% | -0.86 | -0.84 | -2.86 | 32.4d | $-0.53 |
| 2 | `0xad9EC77a455F25860F050DABFDb9FcFE547e1689` | $3,589 | -5.31% | -16.03% | -15.18% | 30.27% | -0.33 | -0.29 | -0.53 | 120.9d | $-431.59 |
| 3 | `0x754eaF74Dee8DAF61E75FE778007202f8Fd8F9F6` | $2,530 | -15.53% | -67.58% | -52.02% | 19.35% | -3.85 | -3.15 | -3.49 | 83.9d | $-467.46 |
| 4 | `0xE18544A0DB06301f75bde5ea8b4EAAFf134726a8` | $2,457 | -26.19% | -90.28% | -64.89% | 34.86% | -2.05 | -1.61 | -2.59 | 105.9d | $-885.55 |
| 5 | `0x38C820BC1776d759527050ad0bfb953eF2B39AA0` ✂ | $2,066 | -26.26% | -73.27% | -57.26% | 55.60% | -0.78 | -0.72 | -1.32 | 130.8d | $-790.89 |
| 6 | `0x2B423C1d314A6F73cE0bbf1f2389Ee9B8AFD7F1B` † | $2,009 | +0.10% | +4.96% | +5.08% | 3.28% | +0.30 | +0.31 | +1.51 | 7.3d | $+1.76 |
| 7 | `0x87F76a7e6C346904192c884d48C02D3AC640DE1E` | $1,996 | +36.41% | +113.75% | +163.80% | 14.86% | +2.69 | +3.08 | +7.65 | 116.8d | $+533.14 |
| 8 | `0x7eA4874B3Db446a3ba1fE71C84b4d4bb7efD9afC` † | $1,671 | -22.16% | -407.07% | -99.00% | 23.77% | -7.19 | -6.79 | -17.12 | 19.9d | $-320.92 |
| 9 | `0x6e8075CF5f840067a3d82453677Db2C0D88dB51e` | $1,356 | -9.40% | -40.67% | -34.76% | 14.49% | -1.85 | -1.70 | -2.81 | 84.4d | $-140.98 |
| 10 | `0x3C8535595a962B8578647BDF7Ce4C7320af91b14` | $1,338 | -4.99% | -15.07% | -14.33% | 12.97% | -0.53 | -0.48 | -1.16 | 120.9d | $+225.09 |
| 70 | `0x7c9bbcfd592dcf4b76F75219DDfd2C9F2188bAc5` **ML Yield Hunter** | $0 | -2.05% | -20.29% | -18.53% | 16.21% | +0.10 | +0.10 | -1.25 | 36.9d | $-298.23 |

† window shorter than 30 days — annualised figures are fragile at that length.

✂ earlier history contained an impossible period return, so the figures are computed on the clean trailing window only; the Window column shows its length.

⚠ chain invalid or unavailable — annualised columns suppressed rather than printed from an impossible period return (usually a deposit landing between two API samples).

Net P&L is the realised dollar result over the same window as the other columns -- net of fees and funding, deposits and withdrawals excluded. It is a total, not a rate, so it is shown even where the annualised columns are suppressed: it never divides by an equity figure.

Returns are time-weighted: per-period returns chained over Hyperliquid's `pnlHistory`, which excludes deposits and withdrawals. TVL rank says nothing about performance — that is what the other columns are for.

A sortable version of this table is published at [the GitHub Pages site](https://zwallfacer.github.io/vault-perf/).
