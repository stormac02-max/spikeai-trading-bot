# SpikeAI paper trading

_Updated **Tue 08 Dec 2026, 15:58 PKT** (Tue 05:58 ET). Refreshed after every daily run. Paper trading only: no real money._

## Strategy test: MA crossover vs breakout vs momentum

**19 days left** in the evaluation (until 2026-12-27), then the best strategy is kept.  
Each simulated account started with $10,000. Futures: 2x, long and short, $500 margin per trade. Spot: 1x, buy-only, $500 per buy, copied to Alpaca for coins it lists. Both use an 8% stop.

### Futures

| Strategy | Value | Return | Below peak | Open | Closed (won) | Fees | Funding |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$11,202.65** | +12.03% | −2.16% | 1 | 6 (3) | $5.35 | +$0.98 |
| 🟠 Breakout 20/10 | **$13,908.97** | +39.09% | −3.78% | 11 | 22 (9) | $24.30 | −$26.91 |
| 🟢 Momentum 14d, 5 long/5 short | **$10,253.34** | +2.53% | −6.82% | 5 | 38 (12) | $35.13 | −$27.45 |

**Futures leader:** 🟠 Breakout 20/10, $2,706.33 ahead of MA crossover 20/50.

### Spot

| Strategy | Value | Return | Below peak | Held | Closed (won) | Fees | On Alpaca |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$9,957.70** | −0.42% | −0.42% | 0 | 1 (0) | $2.40 | 0 |
| 🟠 Breakout 20/10 | **$9,957.70** | −0.42% | −0.83% | 0 | 1 (0) | $2.40 | 0 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,278.59** | −7.21% | −7.21% | 2 | 23 (2) | $58.24 | 0 |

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
| 2026-11-30 | $10,943.69 | $12,193.53 | $10,685.50 | $10,000.00 | $10,003.97 | $9,643.71 |
| 2026-12-01 | $10,993.88 | $12,721.50 | $10,480.78 | $9,998.51 | $9,967.95 | $9,493.96 |
| 2026-12-03 | $10,949.35 | $12,982.72 | $10,296.63 | $9,957.70 | $9,957.70 | $9,344.84 |
| 2026-12-04 | $11,227.42 | $14,456.10 | $10,570.61 | $9,957.70 | $9,957.70 | $9,346.26 |
| 2026-12-05 | $11,236.62 | $14,442.83 | $10,612.82 | $9,957.70 | $9,957.70 | $9,366.83 |
| 2026-12-06 | $11,227.51 | $13,831.58 | $10,657.06 | $9,957.70 | $9,957.70 | $9,390.18 |
| 2026-12-07 | $11,202.72 | $13,908.57 | $10,254.73 | $9,957.70 | $9,957.70 | $9,278.59 |
| now | $11,202.65 | $13,908.97 | $10,253.34 | $9,957.70 | $9,957.70 | $9,278.59 |

</details>

### Open positions

| Strategy | Coin | Side | Entry → now | Profit | To stop | To liquidation / Alpaca |
|---|---|---|---|--:|--:|--:|
| 🔵 MA | **NEAR** | ▼ Short | 4.0459 → 2.9874 | +$261.62 (+51.8%) | ✅ 46.3% | ✅ 94.1% |
| 🟠 Breakout | **SOL** | ▼ Short | 91.244 → 59.9465 | +$343.01 (+68.4%) | ✅ 64.4% | ✅ 123.0% |
| 🟠 Breakout | **ENA** | ▼ Short | 0.1646 → 0.090414 | +$450.70 (+89.4%) | ✅ 96.6% | ✅ 160.8% |
| 🟠 Breakout | **XRP** | ▼ Short | 1.1619 → 0.79465 | +$316.08 (+63.2%) | ✅ 57.9% | ✅ 114.0% |
| 🟠 Breakout | **HYPE** | ▼ Short | 71.8649 → 59.6666 | +$169.74 (+33.5%) | ✅ 30.1% | ✅ 72.8% |
| 🟠 Breakout | **UNI** | ▼ Short | 6.1326 → 3.9732 | +$352.12 (+70.4%) | ✅ 66.7% | ✅ 120.5% |
| 🟠 Breakout | **BNB** | ▼ Short | 632.05 → 448.79 | +$289.95 (+57.8%) | ✅ 52.1% | ✅ 101.4% |
| 🟠 Breakout | **AAVE** | ▼ Short | 111.00 → 90.771 | +$182.27 (+36.4%) | ✅ 32.1% | ✅ 74.7% |
| 🟠 Breakout | **XMR** | ▼ Short | 490.83 → 345.69 | +$295.71 (+59.1%) | ✅ 53.3% | ✅ 93.7% |
| 🟠 Breakout | **kPEPE** | ▼ Short | 0.003924 → 0.00369 | +$59.63 (+12.2%) | ✅ 14.8% | ✅ 51.0% |
| 🟠 Breakout | **WLFI** | ▼ Short | 0.01626 → 0.007254 | +$553.88 (+116.9%) | ✅ 142.1% | ✅ 200.3% |
| 🟠 Breakout | **LIT** | ▼ Short | 2.1231 → 1.8727 | +$117.92 (+23.6%) | ✅ 22.4% | ✅ 54.7% |
| 🟢 Momentum | **NEAR** | ▲ Long | 2.8836 → 2.9874 | +$36.00 (+7.2%) | ✅ 11.2% | ✅ 49.2% |
| 🟢 Momentum | **kPEPE** | ▲ Long | 0.003707 → 0.00369 | −$4.59 (−0.9%) | ✅ 7.6% | ✅ 47.2% |
| 🟢 Momentum | **WLFI** | ▼ Short | 0.0071372 → 0.007254 | −$16.37 (−3.3%) | ✅ 6.3% | ✅ 33.9% |
| 🟢 Momentum | **BNB** | ▼ Short | 463.35 → 448.79 | +$31.41 (+6.3%) | ✅ 11.5% | ✅ 47.5% |
| 🟢 Momentum | **TRUMP** | ▼ Short | 0.74428 → 0.76715 | −$30.73 (−6.2%) | ⚠️ 4.8% | ✅ 38.6% |
| 🟢 Momentum (spot) | **NEAR** | ▲ Long | 2.8879 → 2.985 | +$14.24 (+2.8%) | ✅ 11.0% | not on Alpaca |
| 🟢 Momentum (spot) | **PEPE** | ▲ Long | 0.000003728 → 0.000003691 | −$7.43 (−1.5%) | ✅ 7.1% | 🔴 copy failed |

_Distance = how far the price can still move against the position. ✅ over 5% · ⚠️ 2–5% · 🔴 under 2%. Spot can't be liquidated; its last column shows whether the trade is copied to Alpaca._

### Recent trades

| Time (PKT) | Strategy | Coin | What | Price | Result |
|---|---|---|---|--:|--:|
| Tue 08 Dec, 12:00 | 🟢 Momentum | **XMR** | Stopped out | 335.78 | −$80.32 |
| Tue 08 Dec, 01:00 | 🟢 Momentum | **HYPE** | Stopped out | 57.5505 | −$80.46 |
| Tue 08 Dec, 01:00 | 🟢 Momentum (spot) | **HYPE** | Stopped out | 57.5527 | −$42.30 |
| Mon 07 Dec, 21:00 | 🟢 Momentum | **ZEC** | Stopped out | 747.01 | −$80.49 |
| Mon 07 Dec, 21:00 | 🟢 Momentum (spot) | **ZEC** | Stopped out | 748.95 | −$42.30 |
| Mon 07 Dec, 20:00 | 🟢 Momentum | **XPL** | Stopped out | 0.025577 | −$80.69 |
| Mon 07 Dec, 14:00 | 🟢 Momentum | **STRK** | Stopped out | 0.056525 | −$80.41 |
| Mon 07 Dec, 14:00 | 🟢 Momentum (spot) | **STRK** | Stopped out | 0.056405 | −$42.30 |
| Mon 07 Dec, 13:21 | 🟢 Momentum | **TRUMP** | Opened short | 0.74428 | fee $0.45 |
| Mon 07 Dec, 13:21 | 🟢 Momentum (spot) | **VVV** | Sold | 24.7156 | +$113.26 |
| Mon 07 Dec, 13:21 | 🟢 Momentum (spot) | **NEAR** | Bought | 2.8879 | fee $1.25 |
| Mon 07 Dec, 13:21 | 🟢 Momentum (spot) | **HYPE** | Bought | 62.5573 | fee $1.25 |
| Mon 07 Dec, 13:21 | 🟢 Momentum (spot) | **ZEC** | Bought | 814.07 | fee $1.25 |
| Mon 07 Dec, 13:21 | 🟢 Momentum (spot) | **PEPE** | Bought | 0.000003728 | fee $1.25 |
| Mon 07 Dec, 13:21 | 🟢 Momentum (spot) | **STRK** | Bought | 0.06131 | fee $1.25 |

### Signal board (daily candle of 2026-12-07)

What each strategy sees per coin. 🔔 = the condition for a trade is met.

| Coin | MA: 20d vs 50d | Breakout: vs 20-day range | Momentum: 14d return |
|---|---|---|---|
| **HYPE** | below (−12.3%) | +24.9% to high / −5.5% to low | −9.3% (#7) |
| **ZEC** | below (−21.3%) | +33.0% to high / −10.3% to low | −4.7% (#5) 🔔 top 5: long |
| **SOL** | below (−16.9%) | +32.7% to high / −12.1% to low | −17.9% (#14) |
| **NEAR** | below (−16.8%) | +21.5% to high / −14.7% to low | −1.8% (#3) 🔔 top 5: long |
| **XRP** | below (−16.4%) | +30.4% to high / −17.8% to low | −16.3% (#13) |
| **XMR** | below (−19.3%) | +67.6% to high / −24.9% to low | −35.1% (#18) 🔔 bottom 5: short |
| **STRK** | below (−12.5%) | +52.8% to high / −54.2% to low | +68.2% (#1) 🔔 top 5: long |
| **TRUMP** | below (−30.0%) | +47.9% to high / −15.6% to low | −15.1% (#12) |
| **LIT** | below (−14.4%) | +64.7% to high / −10.7% to low | −22.5% (#17) 🔔 bottom 5: short |
| **PUMP** | below (−24.9%) | +29.4% to high / −15.1% to low | −8.2% (#6) |
| **DOGE** | below (−16.1%) | +25.2% to high / −14.4% to low | −13.8% (#11) |
| **kPEPE** | below (−17.0%) | +12.9% to high / −30.0% to low | +4.7% (#2) 🔔 top 5: long |
| **BNB** | below (−15.4%) | +33.2% to high / −11.3% to low | −19.1% (#15) |
| **ENA** | below (−29.9%) | +35.7% to high / −12.0% to low | −12.8% (#10) |
| **VVV** | above (+5.1%) | +28.7% to high / −19.7% to low | −3.0% (#4) 🔔 top 5: long |
| **WLFI** | below (−33.5%) | +557.3% to high / −3.2% to low | −82.9% (#20) 🔔 bottom 5: short |
| **AAVE** | below (−18.6%) | +34.6% to high / −16.8% to low | −12.5% (#8) |
| **SUI** | below (−17.4%) | +26.3% to high / −15.5% to low | −12.6% (#9) |
| **XPL** | below (−23.8%) | +89.0% to high / −12.8% to low | −42.9% (#19) 🔔 bottom 5: short |
| **UNI** | below (−21.9%) | +39.4% to high / −13.7% to low | −19.3% (#16) 🔔 bottom 5: short |

_Momentum trades its top/bottom 5 at the Monday rebalance; MA and breakout act at each daily run. Spot uses the same signals but only buys: a short signal just sells what it holds._

### This week's coins (chosen 2026-12-07)

HYPE · ZEC · SOL · NEAR · XRP · XMR · STRK · TRUMP · LIT · PUMP · DOGE · kPEPE · BNB · ENA · VVV · WLFI · AAVE · SUI · XPL · UNI

_The 20 most-traded Hyperliquid futures over the past week, excluding BTC and ETH. Refreshed Mondays 00:00 UTC (5:00 AM PKT)._

## Alpaca paper account

Value **$49,274.35** · cash $44,847.41 · account ending YUU8  
Holding: 2 MU (−$499.48), 1.33785e+08 PEPEUSD (−$6.69)

**0** simulated spot trade(s) copied and open · 🔴 1 copy error(s): see the spot log. Copies use the same number of coins as the simulation, with a real stop order on Alpaca.

Crypto spot bot: no coins on its watchlist yet (daily 00:15 UTC). Stock bot: stopped.

---
✅ Last run OK · [futures log](logs/futures_bot.log) · [spot log](logs/spot_bot.log) · [project log](PROJECT_LOG.md) · on the PC: `python dashboard.py`

<sub>This page is written by summary.py; edits by hand are overwritten.</sub>
