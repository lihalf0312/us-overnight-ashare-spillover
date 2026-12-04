# U.S. Overnight Shocks and A-Share Opening Reversals

English · [中文](README.zh-CN.md)

## Research question

How do U.S. overnight moves translate into A-share opening gaps and subsequent reversals? The study aligns the two trading calendars and tests the pattern with small-cap equities and index futures.

| Strategy | Rule |
|---|---|
| Small-cap event basket | Buy at the China open following a U.S. sell-off and exit at the next open |
| CSI 500 intraday futures | Buy at the open after a U.S. sell-off in a stress regime and exit at the close |
| Opening-gap reversal | Fade a large opening gap in a high-volatility regime and exit shortly afterward |
| IM–IC basis spread | Trade relative basis deviations using Chinese index and futures data; exit at the next close |

## Original backtest

The original portfolio weights the four strategies equally and updates parameters monthly using prior data. The cost model includes fees, spread and estimated market impact. Simulated notional is RMB 5 million per leg.

| Backtest | Window | Annualized net return | Sharpe | Maximum drawdown |
|---|---|---:|---:|---:|
| Four-leg portfolio | 2020–2025 | 5.07% | 1.37 | 3.01% |
| IM–IC standalone | 2024–2026 Q1 | 34.12% | 1.91 | 11.62% |

![Original equity and drawdown](figs/en/combined_nav_dd.png)

| Notional per leg | Small-cap basket | Intraday futures | IM–IC spread |
|---|---:|---:|---:|
| RMB 5m | 20.4 bp | 7.5 bp | 8.4 bp |
| RMB 20m | 21.4 bp | 11.4 bp | 15.2 bp |

![Modeled round-trip cost by notional](figs/en/exec_capacity.png)

## Execution timing

The original simulation used the dominant continuous futures series at the open. Before submitting an order, the strategy needs to identify the contract and, for signals using the opening price, observe that price. The timing check selects contracts by prior-session volume, tests entry at 09:32 and 09:35 using minute prices, holds the same spread contracts through exit, and estimates market impact from prior-session liquidity. The cash-equity basket retains its original specification.

| Portfolio and window | Original | 09:32 | 09:35 |
|---|---:|---:|---:|
| **Three equal-weight legs, excluding IM–IC, 2020–2025** | **3.28% / 0.97** | **2.22% / 0.64** | **2.74% / 0.73** |
| Four legs, 2020–2025 | 5.07% / 1.37 | 1.55% / 0.59 | 1.81% / 0.63 |
| IM–IC standalone, 2024–2026 Q1 | 34.12% / 1.91 | −1.70% / −0.49 | −3.11% / −0.83 |

*Figures are arithmetic annualized net return / Sharpe.*

![Annualized net returns by execution setup](figs/en/timing-sensitivity.svg)

IM–IC turned negative under both entry assumptions. The other three legs remained positive, with maximum drawdown rising from 3.32% to 4.22% and 5.36%. The small-cap event basket and the CSI 500 intraday strategy supplied most of the return.

More figures: [Basis spread](figs/en/basis_spread_edge.png) · [Original stress test](figs/en/crisis_cofire.png)
