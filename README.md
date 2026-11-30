# SpikeAI paper trading

_Updated **Mon 30 Nov 2026, 13:31 PKT** (Mon 03:31 ET). Refreshed after every daily run. Paper trading only: no real money._

## Strategy test: MA crossover vs breakout vs momentum

**27 days left** in the evaluation (until 2026-12-27), then the best strategy is kept.  
Each simulated account started with $10,000. Futures: 2x, long and short, $500 margin per trade. Spot: 1x, buy-only, $500 per buy, copied to Alpaca for coins it lists. Both use an 8% stop.

### Futures

| Strategy | Value | Return | Below peak | Open | Closed (won) | Fees | Funding |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$11,021.63** | +10.22% | −3.74% | 2 | 4 (2) | $4.29 | −$0.94 |
| 🟠 Breakout 20/10 | **$12,935.19** | +29.35% | −5.84% | 16 | 12 (4) | $17.86 | +$6.80 |
| 🟢 Momentum 14d, 5 long/5 short | **$10,813.00** | +8.13% | −1.74% | 10 | 23 (9) | $24.18 | −$11.48 |

**Futures leader:** 🟠 Breakout 20/10, $1,913.56 ahead of MA crossover 20/50.

### Spot

| Strategy | Value | Return | Below peak | Held | Closed (won) | Fees | On Alpaca |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$10,000.00** | 0.00% | at peak | 0 | 0 | $0.00 | 0 |
| 🟠 Breakout 20/10 | **$10,000.06** | +0.00% | −0.41% | 1 | 0 | $1.25 | 0 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,565.83** | −4.34% | −4.34% | 5 | 15 (1) | $42.42 | 2 |

_Spot: no clear leader yet._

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
| 2026-11-29 | $11,023.64 | $12,949.46 | $10,816.02 | $10,000.00 | $10,000.47 | $9,566.45 |
| now | $11,021.63 | $12,935.19 | $10,813.00 | $10,000.00 | $10,000.06 | $9,565.83 |

</details>

### Open positions

| Strategy | Coin | Side | Entry → now | Profit | To stop | To liquidation / Alpaca |
|---|---|---|---|--:|--:|--:|
| 🔵 MA | **NEAR** | ▼ Short | 4.0459 → 2.9874 | +$261.62 (+52.0%) | ✅ 46.3% | ✅ 93.9% |
| 🔵 MA | **ZRO** | ▼ Short | 1.6048 → 1.1268 | +$297.87 (+59.1%) | ✅ 53.8% | ✅ 94.8% |
| 🟠 Breakout | **SOL** | ▼ Short | 91.244 → 71.525 | +$216.11 (+43.1%) | ✅ 37.8% | ✅ 86.8% |
| 🟠 Breakout | **NEAR** | ▼ Short | 3.6822 → 2.9874 | +$188.69 (+37.5%) | ✅ 33.1% | ✅ 76.5% |
| 🟠 Breakout | **ENA** | ▼ Short | 0.1646 → 0.1006 | +$388.82 (+77.3%) | ✅ 76.7% | ✅ 134.2% |
| 🟠 Breakout | **XRP** | ▼ Short | 1.1619 → 0.9422 | +$189.09 (+37.8%) | ✅ 33.2% | ✅ 80.5% |
| 🟠 Breakout | **PUMP** | ▼ Short | 0.003674 → 0.002654 | +$277.63 (+55.2%) | ✅ 49.5% | ✅ 98.1% |
| 🟠 Breakout | **HYPE** | ▼ Short | 71.8649 → 66.4305 | +$75.62 (+15.0%) | ✅ 16.8% | ✅ 55.0% |
| 🟠 Breakout | **ZEC** | ▼ Short | 1,003.70 → 753.02 | +$249.76 (+49.5%) | ✅ 44.0% | ✅ 90.9% |
| 🟠 Breakout | **UNI** | ▼ Short | 6.1326 → 4.6486 | +$241.98 (+48.4%) | ✅ 42.5% | ✅ 88.4% |
| 🟠 Breakout | **BNB** | ▼ Short | 632.05 → 552.51 | +$125.85 (+25.1%) | ✅ 23.5% | ✅ 63.6% |
| 🟠 Breakout | **AAVE** | ▼ Short | 111.00 → 92.64 | +$165.43 (+33.1%) | ✅ 29.4% | ✅ 71.2% |
| 🟠 Breakout | **XMR** | ▼ Short | 490.83 → 401.78 | +$181.43 (+36.4%) | ✅ 31.9% | ✅ 66.4% |
| 🟠 Breakout | **kPEPE** | ▼ Short | 0.003924 → 0.003525 | +$101.68 (+20.4%) | ✅ 20.2% | ✅ 58.8% |
| 🟠 Breakout | **ZRO** | ▼ Short | 1.4562 → 1.1268 | +$226.20 (+45.0%) | ✅ 39.6% | ✅ 76.6% |
| 🟠 Breakout | **VVV** | ▲ Long | 24.993 → 25.026 | +$1.32 (+0.3%) | ✅ 8.1% | ✅ 39.9% |
| 🟠 Breakout | **WLFI** | ▼ Short | 0.013827 → 0.01382 | +$0.52 (+0.1%) | ✅ 8.1% | ✅ 36.4% |
| 🟠 Breakout | **TRUMP** | ▼ Short | 0.70636 → 0.70746 | −$1.56 (−0.3%) | ✅ 7.8% | ✅ 42.6% |
| 🟢 Momentum | **ENA** | ▼ Short | 0.14951 → 0.1006 | +$327.14 (+65.1%) | ✅ 60.5% | ✅ 112.7% |
| 🟢 Momentum | **VVV** | ▲ Long | 20.0544 → 25.026 | +$247.91 (+50.2%) | ✅ 26.3% | ✅ 51.3% |
| 🟢 Momentum | **XRP** | ▲ Long | 0.94163 → 0.9422 | +$0.61 (+0.1%) | ✅ 8.1% | ✅ 48.7% |
| 🟢 Momentum | **HYPE** | ▲ Long | 66.4242 → 66.4305 | +$0.09 (+0.0%) | ✅ 8.0% | ✅ 47.4% |
| 🟢 Momentum | **SOL** | ▲ Long | 71.488 → 71.525 | +$0.52 (+0.1%) | ✅ 8.0% | ✅ 48.7% |
| 🟢 Momentum | **LIT** | ▲ Long | 2.8193 → 2.8197 | +$0.13 (+0.0%) | ✅ 8.0% | ✅ 44.5% |
| 🟢 Momentum | **WLFI** | ▼ Short | 0.013826 → 0.01382 | +$0.42 (+0.1%) | ✅ 8.0% | ✅ 36.4% |
| 🟢 Momentum | **MON** | ▼ Short | 0.0091084 → 0.009113 | −$0.50 (−0.1%) | ✅ 7.9% | ✅ 36.3% |
| 🟢 Momentum | **TRUMP** | ▼ Short | 0.70623 → 0.70746 | −$1.74 (−0.3%) | ✅ 7.8% | ✅ 42.6% |
| 🟢 Momentum | **ZRO** | ▼ Short | 1.1263 → 1.1268 | −$0.43 (−0.1%) | ✅ 8.0% | ✅ 36.3% |
| 🟠 Breakout (spot) | **VVV** | ▲ Long | 24.9223 → 24.988 | −$1.19 (−0.2%) | ✅ 8.2% | not on Alpaca |
| 🟢 Momentum (spot) | **VVV** | ▲ Long | 20.0503 → 24.988 | +$120.02 (+24.0%) | ✅ 26.2% | not on Alpaca |
| 🟢 Momentum (spot) | **XRP** | ▲ Long | 0.9366 → 0.94164 | +$0.18 (+0.0%) | ✅ 8.5% | ✅ copied |
| 🟢 Momentum (spot) | **HYPE** | ▲ Long | 66.47 → 66.45 | −$2.65 (−0.5%) | ✅ 8.0% | 🔴 copy failed |
| 🟢 Momentum (spot) | **SOL** | ▲ Long | 71.48 → 71.47 | −$2.57 (−0.5%) | ✅ 8.0% | ✅ copied |
| 🟢 Momentum (spot) | **LIT** | ▲ Long | 0.083384 → 0.0825 | −$7.77 (−1.6%) | ✅ 7.0% | not on Alpaca |

_Distance = how far the price can still move against the position. ✅ over 5% · ⚠️ 2–5% · 🔴 under 2%. Spot can't be liquidated; its last column shows whether the trade is copied to Alpaca._

### Recent trades

| Time (PKT) | Strategy | Coin | What | Price | Result |
|---|---|---|---|--:|--:|
| Mon 30 Nov, 13:31 | 🟢 Momentum (spot) | **SOL** | Bought | 71.48 | fee $1.25 |
| Mon 30 Nov, 13:31 | 🟢 Momentum (spot) | **LIT** | Bought | 0.083384 | fee $1.25 |
| Mon 30 Nov, 13:30 | 🔵 MA | **WLD** | Closed | 0.24231 | +$360.80 |
| Mon 30 Nov, 13:30 | 🟠 Breakout | **WLD** | Closed | 0.24231 | +$285.83 |
| Mon 30 Nov, 13:30 | 🟠 Breakout | **SUI** | Closed | 0.65494 | +$199.13 |
| Mon 30 Nov, 13:30 | 🟠 Breakout | **WLFI** | Opened short | 0.013827 | fee $0.45 |
| Mon 30 Nov, 13:30 | 🟠 Breakout | **TRUMP** | Opened short | 0.70636 | fee $0.45 |
| Mon 30 Nov, 13:30 | 🟢 Momentum | **WLD** | Closed | 0.24231 | +$360.80 |
| Mon 30 Nov, 13:30 | 🟢 Momentum | **PUMP** | Closed | 0.002655 | +$76.74 |
| Mon 30 Nov, 13:30 | 🟢 Momentum | **UNI** | Closed | 4.6474 | +$99.51 |
| Mon 30 Nov, 13:30 | 🟢 Momentum | **XRP** | Opened long | 0.94163 | fee $0.45 |
| Mon 30 Nov, 13:30 | 🟢 Momentum | **HYPE** | Opened long | 66.4242 | fee $0.45 |
| Mon 30 Nov, 13:30 | 🟢 Momentum | **SOL** | Opened long | 71.488 | fee $0.45 |
| Mon 30 Nov, 13:30 | 🟢 Momentum | **LIT** | Opened long | 2.8193 | fee $0.45 |
| Mon 30 Nov, 13:30 | 🟢 Momentum | **WLFI** | Opened short | 0.013826 | fee $0.45 |

### Signal board (daily candle of 2026-11-29)

What each strategy sees per coin. 🔔 = the condition for a trade is met.

| Coin | MA: 20d vs 50d | Breakout: vs 20-day range | Momentum: 14d return |
|---|---|---|---|
| **HYPE** | below (−11.9%) | +16.3% to high / −15.5% to low | −3.2% (#4) 🔔 top 5: long |
| **ZEC** | below (−21.3%) | +66.2% to high / −11.7% to low | −17.9% (#15) |
| **SOL** | below (−17.5%) | +23.9% to high / −9.1% to low | −1.9% (#3) 🔔 top 5: long |
| **XMR** | below (−10.7%) | +47.8% to high / −4.0% to low | −17.9% (#14) |
| **NEAR** | below (−20.8%) | +29.0% to high / −13.9% to low | −7.9% (#9) |
| **XRP** | below (−16.6%) | +19.9% to high / −8.4% to low | −3.5% (#5) 🔔 top 5: long |
| **VVV** | below (−1.6%) | +19.4% to high / −35.0% to low | +25.3% (#1) 🔔 top 5: long |
| **PUMP** | below (−25.0%) | +39.7% to high / −18.2% to low | −10.1% (#10) |
| **WLFI** | below (−13.5%) | 🔔 below 20d low | −67.2% (#20) 🔔 bottom 5: short |
| **LIT** | below (−8.9%) | +23.5% to high / −24.5% to low | +1.0% (#2) 🔔 top 5: long |
| **TRUMP** | below (−30.8%) | 🔔 below 20d low | −25.3% (#18) 🔔 bottom 5: short |
| **ENA** | below (−29.0%) | +59.4% to high / −9.8% to low | −18.0% (#16) 🔔 bottom 5: short |
| **UNI** | below (−19.3%) | +53.9% to high / −10.1% to low | −10.2% (#11) |
| **kPEPE** | below (−10.2%) | +61.9% to high / −8.8% to low | −10.3% (#12) |
| **AAVE** | below (−18.0%) | +47.0% to high / −2.0% to low | −16.5% (#13) |
| **ZRO** | below (−19.3%) | +43.8% to high / −17.8% to low | −19.1% (#17) 🔔 bottom 5: short |
| **MON** | below (−24.7%) | +91.8% to high / −1.7% to low | −40.6% (#19) 🔔 bottom 5: short |
| **BNB** | below (−12.3%) | +24.8% to high / −9.4% to low | −7.0% (#7) |
| **ADA** | below (−17.4%) | +27.1% to high / −7.6% to low | −7.2% (#8) |
| **DOGE** | below (−16.0%) | +23.3% to high / −11.6% to low | −4.0% (#6) |

_Momentum trades its top/bottom 5 at the Monday rebalance; MA and breakout act at each daily run. Spot uses the same signals but only buys: a short signal just sells what it holds._

### This week's coins (chosen 2026-11-30)

HYPE · ZEC · SOL · XMR · NEAR · XRP · VVV · PUMP · WLFI · LIT · TRUMP · ENA · UNI · kPEPE · AAVE · ZRO · MON · BNB · ADA · DOGE

_The 20 most-traded Hyperliquid futures over the past week, excluding BTC and ETH. Refreshed Mondays 00:00 UTC (5:00 AM PKT)._

## Alpaca paper account

Value **$49,343.86** · cash $44,943.83 · account ending YUU8  
Holding: 2 MU (−$522.84), 7e-09 PEPEUSD ($0.00), 6.97748 SOLUSD (−$0.91), 532.511 XRPUSD (+$2.80)

**2** simulated spot trade(s) copied and open · 🔴 1 copy error(s): see the spot log. Copies use the same number of coins as the simulation, with a real stop order on Alpaca.

Crypto spot bot: no coins on its watchlist yet (daily 00:15 UTC). Stock bot: stopped.

---
✅ Last run OK · [futures log](logs/futures_bot.log) · [spot log](logs/spot_bot.log) · [project log](PROJECT_LOG.md) · on the PC: `python dashboard.py`

<sub>This page is written by summary.py; edits by hand are overwritten.</sub>
