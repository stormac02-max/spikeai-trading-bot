# SpikeAI paper trading

_Updated **Sun 29 Nov 2026, 12:32 PKT** (Sun 02:32 ET). Refreshed after every daily run. Paper trading only: no real money._

## Strategy test: MA crossover vs breakout vs momentum

**28 days left** in the evaluation (until 2026-12-27), then the best strategy is kept.  
Each simulated account started with $10,000. Futures: 2x, long and short, $500 margin per trade. Spot: 1x, buy-only, $500 per buy, copied to Alpaca for coins it lists. Both use an 8% stop.

### Futures

| Strategy | Value | Return | Below peak | Open | Closed (won) | Fees | Funding |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$11,083.62** | +10.84% | −3.20% | 3 | 3 (1) | $4.01 | −$0.92 |
| 🟠 Breakout 20/10 | **$13,178.05** | +31.78% | −4.07% | 16 | 10 (2) | $16.28 | +$6.72 |
| 🟢 Momentum 14d, 5 long/5 short | **$10,866.98** | +8.67% | −1.25% | 5 | 20 (6) | $19.48 | −$11.00 |

**Futures leader:** 🟠 Breakout 20/10, $2,094.43 ahead of MA crossover 20/50.

### Spot

| Strategy | Value | Return | Below peak | Held | Closed (won) | Fees | On Alpaca |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$10,000.00** | 0.00% | at peak | 0 | 0 | $0.00 | 0 |
| 🟠 Breakout 20/10 | **$10,010.39** | +0.10% | −0.31% | 1 | 0 | $1.25 | 0 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,603.21** | −3.97% | −3.97% | 4 | 13 (0) | $36.16 | 2 |

**Spot leader:** 🟠 Breakout 20/10, $10.39 ahead of MA crossover 20/50.

![Account value over time: solid = futures, dashed = spot](reports/equity.svg)

_Solid lines = futures, dashed = spot._

<details><summary>Account values as a table</summary>

| Date | MA | Breakout | Momentum | MA (spot) | Breakout (spot) | Momentum (spot) |
|---|--:|--:|--:|--:|--:|--:|
| 2026-10-30 | $9,999.54 | $10,000.00 | $10,000.00 | – | – | – |
| 2026-10-31 | $9,988.39 | $9,999.78 | $10,000.00 | $10,000.00 | $10,000.00 | $10,000.00 |
| 2026-11-01 | $10,001.28 | $9,989.21 | $9,994.61 | $10,000.00 | $10,000.00 | $9,992.51 |
| 2026-11-02 | $10,096.92 | $9,967.06 | $10,026.63 | $10,000.00 | $10,000.00 | $9,853.76 |
| 2026-11-03 | $10,000.52 | $9,881.85 | $9,970.65 | $10,000.00 | $10,000.00 | $9,867.56 |
| 2026-11-04 | $9,986.04 | $9,792.20 | $9,920.22 | $10,000.00 | $10,000.00 | $9,861.45 |
| 2026-11-05 | $10,238.48 | $9,996.69 | $10,194.43 | $10,000.00 | $10,000.00 | $9,837.02 |
| 2026-11-06 | $10,220.57 | $9,970.30 | $10,178.96 | $10,000.00 | $10,000.00 | $9,837.64 |
| 2026-11-07 | $10,276.98 | $10,108.40 | $10,188.26 | $10,000.00 | $10,000.00 | $9,834.86 |
| 2026-11-08 | $10,442.05 | $10,440.36 | $10,294.79 | $10,000.00 | $10,000.00 | $9,844.28 |
| 2026-11-09 | $10,397.12 | $10,331.10 | $10,239.06 | $10,000.00 | $10,000.00 | $9,837.31 |
| 2026-11-10 | $10,416.71 | $10,474.48 | $10,101.45 | $10,000.00 | $10,000.00 | $9,752.48 |
| 2026-11-11 | $10,465.16 | $10,591.82 | $10,003.86 | $10,000.00 | $10,000.00 | $9,639.79 |
| 2026-11-12 | $10,502.65 | $10,863.61 | $10,142.84 | $10,000.00 | $10,000.00 | $9,643.96 |
| 2026-11-13 | $10,569.20 | $11,143.10 | $10,203.16 | $10,000.00 | $10,000.00 | $9,619.33 |
| 2026-11-14 | $10,842.64 | $12,031.38 | $10,629.43 | $10,000.00 | $10,000.00 | $9,619.33 |
| 2026-11-15 | $10,879.67 | $12,066.42 | $10,633.32 | $10,000.00 | $10,000.00 | $9,614.19 |
| 2026-11-16 | $10,754.52 | $11,659.55 | $10,585.62 | $10,000.00 | $10,000.00 | $9,678.18 |
| 2026-11-17 | $10,822.96 | $11,790.38 | $10,654.51 | $10,000.00 | $10,000.00 | $9,820.39 |
| 2026-11-18 | $10,770.65 | $11,796.49 | $10,712.06 | $10,000.00 | $10,000.00 | $9,874.21 |
| 2026-11-19 | $11,045.66 | $12,571.77 | $10,718.62 | $10,000.00 | $10,000.00 | $9,759.36 |
| 2026-11-20 | $11,449.50 | $13,737.30 | $10,920.02 | $10,000.00 | $10,000.00 | $9,645.85 |
| 2026-11-21 | $11,254.31 | $13,278.13 | $11,004.09 | $10,000.00 | $9,998.52 | $9,612.09 |
| 2026-11-22 | $11,083.23 | – | – | $10,000.00 | $10,021.08 | $9,635.59 |
| 2026-11-23 | $11,088.22 | $12,939.80 | $10,903.60 | $10,000.00 | $10,004.27 | $9,613.54 |
| 2026-11-24 | $11,161.99 | $13,215.80 | $10,981.81 | $10,000.00 | $9,995.08 | $9,550.56 |
| 2026-11-25 | $11,043.46 | $12,812.25 | $10,894.07 | $10,000.00 | $10,041.11 | $9,658.04 |
| 2026-11-26 | $10,967.35 | $12,633.25 | $10,805.93 | $10,000.00 | $10,036.95 | $9,710.48 |
| 2026-11-27 | $11,032.81 | $12,991.39 | $10,891.11 | $10,000.00 | $10,026.90 | $9,624.13 |
| 2026-11-28 | $11,083.74 | $13,181.32 | $10,868.94 | $10,000.00 | $10,010.39 | $9,603.21 |
| now | $11,083.62 | $13,178.05 | $10,866.98 | $10,000.00 | $10,010.39 | $9,603.21 |

</details>

### Open positions

| Strategy | Coin | Side | Entry → now | Profit | To stop | To liquidation / Alpaca |
|---|---|---|---|--:|--:|--:|
| 🔵 MA | **WLD** | ▼ Short | 0.38553 → 0.23994 | +$377.64 (+77.1%) | ✅ 73.5% | ✅ 128.0% |
| 🔵 MA | **NEAR** | ▼ Short | 4.0459 → 2.957 | +$269.14 (+53.5%) | ✅ 47.8% | ✅ 95.9% |
| 🔵 MA | **ZRO** | ▼ Short | 1.6048 → 1.0497 | +$345.91 (+68.6%) | ✅ 65.1% | ✅ 109.0% |
| 🟠 Breakout | **SOL** | ▼ Short | 91.244 → 71.092 | +$220.86 (+44.1%) | ✅ 38.6% | ✅ 87.9% |
| 🟠 Breakout | **NEAR** | ▼ Short | 3.6822 → 2.957 | +$196.95 (+39.1%) | ✅ 34.5% | ✅ 78.3% |
| 🟠 Breakout | **ENA** | ▼ Short | 0.1646 → 0.10063 | +$388.64 (+77.3%) | ✅ 76.7% | ✅ 134.1% |
| 🟠 Breakout | **WLD** | ▼ Short | 0.34441 → 0.23994 | +$303.34 (+61.9%) | ✅ 55.0% | ✅ 103.7% |
| 🟠 Breakout | **XRP** | ▼ Short | 1.1619 → 0.93479 | +$195.46 (+39.1%) | ✅ 34.2% | ✅ 81.9% |
| 🟠 Breakout | **PUMP** | ▼ Short | 0.003674 → 0.002579 | +$298.04 (+59.3%) | ✅ 53.9% | ✅ 103.9% |
| 🟠 Breakout | **SUI** | ▼ Short | 0.81988 → 0.65507 | +$201.02 (+40.3%) | ✅ 35.2% | ✅ 78.6% |
| 🟠 Breakout | **HYPE** | ▼ Short | 71.8649 → 63.2981 | +$119.21 (+23.7%) | ✅ 22.6% | ✅ 62.6% |
| 🟠 Breakout | **ZEC** | ▼ Short | 1,003.70 → 722.74 | +$279.92 (+55.5%) | ✅ 50.0% | ✅ 98.9% |
| 🟠 Breakout | **UNI** | ▼ Short | 6.1326 → 4.687 | +$235.72 (+47.1%) | ✅ 41.3% | ✅ 86.9% |
| 🟠 Breakout | **BNB** | ▼ Short | 632.05 → 552.73 | +$125.50 (+25.0%) | ✅ 23.5% | ✅ 63.5% |
| 🟠 Breakout | **AAVE** | ▼ Short | 111.00 → 91.162 | +$178.75 (+35.7%) | ✅ 31.5% | ✅ 74.0% |
| 🟠 Breakout | **XMR** | ▼ Short | 490.83 → 401.29 | +$182.43 (+36.5%) | ✅ 32.1% | ✅ 66.7% |
| 🟠 Breakout | **kPEPE** | ▼ Short | 0.003924 → 0.003364 | +$142.71 (+28.7%) | ✅ 26.0% | ✅ 66.4% |
| 🟠 Breakout | **ZRO** | ▼ Short | 1.4562 → 1.0497 | +$279.15 (+55.5%) | ✅ 49.8% | ✅ 89.5% |
| 🟠 Breakout | **VVV** | ▲ Long | 24.993 → 25.49 | +$19.89 (+4.0%) | ✅ 9.8% | ✅ 41.0% |
| 🟢 Momentum | **WLD** | ▼ Short | 0.38553 → 0.23994 | +$377.64 (+77.1%) | ✅ 73.5% | ✅ 128.0% |
| 🟢 Momentum | **ENA** | ▼ Short | 0.14951 → 0.10063 | +$326.94 (+65.1%) | ✅ 60.5% | ✅ 112.6% |
| 🟢 Momentum | **VVV** | ▲ Long | 20.0544 → 25.49 | +$271.04 (+54.9%) | ✅ 27.6% | ✅ 52.2% |
| 🟢 Momentum | **PUMP** | ▼ Short | 0.00287 → 0.002579 | +$101.39 (+20.2%) | ✅ 20.2% | ✅ 59.2% |
| 🟢 Momentum | **UNI** | ▼ Short | 5.1601 → 4.687 | +$91.68 (+18.3%) | ✅ 18.9% | ✅ 57.3% |
| 🟠 Breakout (spot) | **VVV** | ▲ Long | 24.9223 → 25.504 | +$9.12 (+1.8%) | ✅ 10.1% | not on Alpaca |
| 🟢 Momentum (spot) | **VVV** | ▲ Long | 20.0503 → 25.504 | +$132.82 (+26.6%) | ✅ 27.7% | not on Alpaca |
| 🟢 Momentum (spot) | **XRP** | ▲ Long | 0.9366 → 0.93474 | −$3.48 (−0.7%) | ✅ 7.8% | ✅ copied |
| 🟢 Momentum (spot) | **LINK** | ▲ Long | 8.9148 → 9.2938 | +$18.66 (+3.7%) | ✅ 11.8% | ✅ copied |
| 🟢 Momentum (spot) | **XPL** | ▲ Long | 0.0454 → 0.0456 | −$0.31 (−0.1%) | ✅ 8.4% | not on Alpaca |

_Distance = how far the price can still move against the position. ✅ over 5% · ⚠️ 2–5% · 🔴 under 2%. Spot can't be liquidated; its last column shows whether the trade is copied to Alpaca._

### Recent trades

| Time (PKT) | Strategy | Coin | What | Price | Result |
|---|---|---|---|--:|--:|
| Wed 25 Nov, 14:00 | 🟢 Momentum (spot) | **HYPE** | Stopped out | 57.831 | −$42.30 |
| Mon 23 Nov, 19:00 | 🔵 MA | **kPEPE** | Stopped out | 0.0036957 | −$80.59 |
| Mon 23 Nov, 18:00 | 🔵 MA | **XMR** | Stopped out | 517.36 | −$78.99 |
| Mon 23 Nov, 18:00 | 🟠 Breakout | **AVAX** | Stopped out | 6.8099 | −$81.62 |
| Mon 23 Nov, 18:00 | 🟠 Breakout | **DOGE** | Stopped out | 0.057597 | −$80.14 |
| Mon 23 Nov, 12:45 | 🟢 Momentum (spot) | **XRP** | Bought | 0.9366 | fee $1.25 |
| Mon 23 Nov, 12:45 | 🟢 Momentum (spot) | **HYPE** | Bought | 62.8598 | fee $1.25 |
| Mon 23 Nov, 12:45 | 🟢 Momentum (spot) | **LINK** | Bought | 8.9148 | fee $1.25 |
| Mon 23 Nov, 12:45 | 🟢 Momentum (spot) | **XPL** | Bought | 0.0454 | fee $1.25 |
| Mon 23 Nov, 12:44 | 🔵 MA | **SUI** | Closed | 0.66734 | +$255.80 |
| Mon 23 Nov, 12:44 | 🔵 MA | **kPEPE** | Opened short | 0.0034219 | fee $0.45 |
| Mon 23 Nov, 09:00 | 🟠 Breakout | **GRAM** | Stopped out | 0.99222 | −$82.07 |
| Sun 22 Nov, 11:54 | 🟠 Breakout | **VVV** | Opened long | 24.993 | fee $0.45 |
| Sun 22 Nov, 11:54 | 🟠 Breakout (spot) | **VVV** | Bought | 24.9223 | fee $1.25 |
| Sat 21 Nov, 20:00 | 🟢 Momentum (spot) | **LIT** | Stopped out | 0.070261 | −$42.30 |

### Signal board (daily candle of 2026-11-28)

What each strategy sees per coin. 🔔 = the condition for a trade is met.

| Coin | MA: 20d vs 50d | Breakout: vs 20-day range | Momentum: 14d return |
|---|---|---|---|
| **HYPE** | below (−11.8%) | +24.5% to high / −11.1% to low | −2.4% (#9) |
| **ZEC** | below (−20.1%) | +79.4% to high / −7.7% to low | −16.7% (#19) 🔔 bottom 5: short |
| **SOL** | below (−17.4%) | +27.6% to high / −8.0% to low | +0.4% (#5) 🔔 top 5: long |
| **XRP** | below (−16.6%) | +24.5% to high / −8.4% to low | +2.8% (#3) 🔔 top 5: long |
| **NEAR** | below (−20.9%) | +28.7% to high / −14.1% to low | −1.9% (#8) |
| **LIT** | below (−8.8%) | +38.3% to high / −15.4% to low | −11.2% (#15) |
| **XMR** | below (−9.5%) | +40.3% to high / −9.3% to low | −7.7% (#13) |
| **PUMP** | below (−24.9%) | +48.3% to high / −14.1% to low | −12.7% (#17) 🔔 bottom 5: short |
| **VVV** | below (−2.2%) | +17.8% to high / −35.8% to low | +50.0% (#1) 🔔 top 5: long |
| **kPEPE** | below (−8.5%) | +66.8% to high / −6.0% to low | −13.2% (#18) 🔔 bottom 5: short |
| **AAVE** | below (−17.4%) | +46.4% to high / −2.4% to low | −8.6% (#14) |
| **UNI** | below (−18.2%) | +54.7% to high / −10.7% to low | −4.0% (#10) |
| **ENA** | below (−28.4%) | +57.3% to high / −11.2% to low | −12.2% (#16) 🔔 bottom 5: short |
| **DOGE** | below (−15.7%) | +26.3% to high / −10.5% to low | −1.0% (#6) |
| **WLD** | below (−30.6%) | +39.7% to high / −12.9% to low | −5.8% (#12) |
| **BNB** | below (−11.8%) | +27.2% to high / −8.9% to low | −5.1% (#11) |
| **ZRO** | below (−19.1%) | +55.5% to high / −11.8% to low | −24.9% (#20) 🔔 bottom 5: short |
| **LINK** | below (−13.6%) | +19.8% to high / −12.1% to low | +1.9% (#4) 🔔 top 5: long |
| **ADA** | below (−17.5%) | +25.9% to high / −8.5% to low | −1.3% (#7) |
| **XPL** | below (−25.6%) | +24.8% to high / −12.7% to low | +5.6% (#2) 🔔 top 5: long |

_Momentum trades its top/bottom 5 at the Monday rebalance; MA and breakout act at each daily run. Spot uses the same signals but only buys: a short signal just sells what it holds._

### This week's coins (chosen 2026-11-23)

HYPE · ZEC · SOL · XRP · NEAR · LIT · XMR · PUMP · VVV · kPEPE · AAVE · UNI · ENA · DOGE · WLD · BNB · ZRO · LINK · ADA · XPL

_The 20 most-traded Hyperliquid futures over the past week, excluding BTC and ETH. Refreshed Mondays 00:00 UTC (5:00 AM PKT)._

## Alpaca paper account

Value **$49,292.41** · cash $45,449.84 · account ending YUU8  
Holding: 55.9462 LINKUSD (+$19.93), 2 MU (−$584.96), 7e-09 PEPEUSD ($0.00), 532.511 XRPUSD (−$2.80)

**2** simulated spot trade(s) copied and open. Copies use the same number of coins as the simulation, with a real stop order on Alpaca.

Crypto spot bot: no coins on its watchlist yet (daily 00:15 UTC). Stock bot: stopped.

---
✅ Last run OK · [futures log](logs/futures_bot.log) · [spot log](logs/spot_bot.log) · [project log](PROJECT_LOG.md) · on the PC: `python dashboard.py`

<sub>This page is written by summary.py; edits by hand are overwritten.</sub>
