# SpikeAI paper trading

_Updated **Sun 06 Dec 2026, 12:39 PKT** (Sun 02:39 ET). Refreshed after every daily run. Paper trading only: no real money._

## Strategy test: MA crossover vs breakout vs momentum

**21 days left** in the evaluation (until 2026-12-27), then the best strategy is kept.  
Each simulated account started with $10,000. Futures: 2x, long and short, $500 margin per trade. Spot: 1x, buy-only, $500 per buy, copied to Alpaca for coins it lists. Both use an 8% stop.

### Futures

| Strategy | Value | Return | Below peak | Open | Closed (won) | Fees | Funding |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$11,237.12** | +12.37% | −1.85% | 2 | 5 (2) | $5.15 | +$0.55 |
| 🟠 Breakout 20/10 | **$14,441.95** | +44.42% | −0.10% | 15 | 18 (7) | $22.70 | −$19.10 |
| 🟢 Momentum 14d, 5 long/5 short | **$10,612.28** | +6.12% | −3.56% | 3 | 30 (9) | $27.30 | −$23.77 |

**Futures leader:** 🟠 Breakout 20/10, $3,204.83 ahead of MA crossover 20/50.

### Spot

| Strategy | Value | Return | Below peak | Held | Closed (won) | Fees | On Alpaca |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$9,957.70** | −0.42% | −0.42% | 0 | 1 (0) | $2.40 | 0 |
| 🟠 Breakout 20/10 | **$9,957.70** | −0.42% | −0.83% | 0 | 1 (0) | $2.40 | 0 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,366.83** | −6.33% | −6.33% | 1 | 19 (1) | $47.01 | 0 |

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
| now | $11,237.12 | $14,441.95 | $10,612.28 | $9,957.70 | $9,957.70 | $9,366.83 |

</details>

### Open positions

| Strategy | Coin | Side | Entry → now | Profit | To stop | To liquidation / Alpaca |
|---|---|---|---|--:|--:|--:|
| 🔵 MA | **NEAR** | ▼ Short | 4.0459 → 2.8466 | +$296.42 (+58.8%) | ✅ 53.5% | ✅ 103.6% |
| 🔵 MA | **ZRO** | ▼ Short | 1.6048 → 0.70944 | +$557.93 (+110.5%) | ✅ 144.3% | ✅ 209.5% |
| 🟠 Breakout | **SOL** | ▼ Short | 91.244 → 58.889 | +$354.60 (+70.7%) | ✅ 67.3% | ✅ 127.0% |
| 🟠 Breakout | **ENA** | ▼ Short | 0.1646 → 0.088752 | +$460.80 (+91.5%) | ✅ 100.3% | ✅ 165.6% |
| 🟠 Breakout | **XRP** | ▼ Short | 1.1619 → 0.74714 | +$356.97 (+71.3%) | ✅ 68.0% | ✅ 127.7% |
| 🟠 Breakout | **HYPE** | ▼ Short | 71.8649 → 60.48 | +$158.42 (+31.3%) | ✅ 28.3% | ✅ 70.4% |
| 🟠 Breakout | **UNI** | ▼ Short | 6.1326 → 3.8506 | +$372.11 (+74.4%) | ✅ 72.0% | ✅ 127.5% |
| 🟠 Breakout | **BNB** | ▼ Short | 632.05 → 438.12 | +$306.83 (+61.1%) | ✅ 55.8% | ✅ 106.3% |
| 🟠 Breakout | **AAVE** | ▼ Short | 111.00 → 78.2635 | +$294.94 (+58.9%) | ✅ 53.2% | ✅ 102.7% |
| 🟠 Breakout | **XMR** | ▼ Short | 490.83 → 270.33 | +$449.24 (+89.9%) | ✅ 96.1% | ✅ 147.5% |
| 🟠 Breakout | **kPEPE** | ▼ Short | 0.003924 → 0.003151 | +$196.99 (+39.9%) | ✅ 34.5% | ✅ 77.1% |
| 🟠 Breakout | **ZRO** | ▼ Short | 1.4562 → 0.70944 | +$512.81 (+101.8%) | ✅ 121.7% | ✅ 180.6% |
| 🟠 Breakout | **WLFI** | ▼ Short | 0.01626 → 0.007069 | +$565.26 (+117.7%) | ✅ 148.4% | ✅ 209.6% |
| 🟠 Breakout | **LIT** | ▼ Short | 2.1231 → 2.134 | −$5.14 (−1.0%) | ✅ 7.4% | ✅ 35.7% |
| 🟠 Breakout | **MON** | ▼ Short | 0.0079525 → 0.007356 | +$75.01 (+15.0%) | ✅ 16.8% | ✅ 47.4% |
| 🟠 Breakout | **ADA** | ▼ Short | 0.12204 → 0.12271 | −$5.49 (−1.1%) | ✅ 7.4% | ✅ 42.0% |
| 🟠 Breakout | **DOGE** | ▼ Short | 0.046201 → 0.045987 | +$4.63 (+0.9%) | ✅ 8.5% | ✅ 43.5% |
| 🟢 Momentum | **ENA** | ▼ Short | 0.14951 → 0.088752 | +$406.39 (+80.7%) | ✅ 81.9% | ✅ 141.2% |
| 🟢 Momentum | **VVV** | ▲ Long | 20.0544 → 23.51 | +$172.31 (+35.2%) | ✅ 21.5% | ✅ 47.8% |
| 🟢 Momentum | **ZRO** | ▼ Short | 1.1263 → 0.70944 | +$370.12 (+73.9%) | ✅ 71.5% | ✅ 116.6% |
| 🟢 Momentum (spot) | **VVV** | ▲ Long | 20.0503 → 23.475 | +$82.48 (+16.5%) | ✅ 21.4% | not on Alpaca |

_Distance = how far the price can still move against the position. ✅ over 5% · ⚠️ 2–5% · 🔴 under 2%. Spot can't be liquidated; its last column shows whether the trade is copied to Alpaca._

### Recent trades

| Time (PKT) | Strategy | Coin | What | Price | Result |
|---|---|---|---|--:|--:|
| Sat 05 Dec, 12:52 | 🟠 Breakout | **LIT** | Opened short | 2.1231 | fee $0.45 |
| Sat 05 Dec, 12:52 | 🟠 Breakout | **MON** | Opened short | 0.0079525 | fee $0.45 |
| Sat 05 Dec, 12:52 | 🟠 Breakout | **ADA** | Opened short | 0.12204 | fee $0.45 |
| Sat 05 Dec, 12:52 | 🟠 Breakout | **DOGE** | Opened short | 0.046201 | fee $0.45 |
| Fri 04 Dec, 06:08 | 🟠 Breakout | **ZEC** | Closed | 958.80 | +$49.34 |
| Fri 04 Dec, 06:08 | 🟠 Breakout | **NEAR** | Closed | 3.5128 | +$49.98 |
| Thu 03 Dec, 17:00 | 🟢 Momentum | **XRP** | Stopped out | 0.8663 | −$80.69 |
| Thu 03 Dec, 17:00 | 🟢 Momentum (spot) | **XRP** | Stopped out (Alpaca: stopped on Alpaca) | 0.86167 | −$42.30 |
| Thu 03 Dec, 14:00 | 🟢 Momentum | **SOL** | Stopped out | 65.769 | −$80.72 |
| Thu 03 Dec, 14:00 | 🟢 Momentum (spot) | **SOL** | Stopped out (Alpaca: stopped on Alpaca) | 65.7616 | −$42.30 |
| Thu 03 Dec, 12:00 | 🔵 MA | **VVV** | Stopped out | 21.542 | −$80.52 |
| Thu 03 Dec, 12:00 | 🔵 MA (spot) | **VVV** | Stopped out | 21.5229 | −$42.30 |
| Thu 03 Dec, 10:00 | 🟢 Momentum | **HYPE** | Stopped out | 61.1103 | −$81.09 |
| Thu 03 Dec, 10:00 | 🟢 Momentum | **LIT** | Stopped out | 2.5938 | −$80.71 |
| Thu 03 Dec, 10:00 | 🟢 Momentum (spot) | **HYPE** | Stopped out | 61.1524 | −$42.30 |

### Signal board (daily candle of 2026-12-05)

What each strategy sees per coin. 🔔 = the condition for a trade is met.

| Coin | MA: 20d vs 50d | Breakout: vs 20-day range | Momentum: 14d return |
|---|---|---|---|
| **HYPE** | below (−11.8%) | +22.6% to high / −5.3% to low | −4.0% (#3) 🔔 top 5: long |
| **ZEC** | below (−20.8%) | +18.9% to high / −19.7% to low | +6.1% (#1) 🔔 top 5: long |
| **SOL** | below (−17.0%) | +38.5% to high / −8.2% to low | −19.4% (#12) |
| **XMR** | below (−17.3%) | 🔔 below 20d low | −49.7% (#19) 🔔 bottom 5: short |
| **NEAR** | below (−17.6%) | +26.4% to high / −9.5% to low | −2.5% (#2) 🔔 top 5: long |
| **XRP** | below (−16.2%) | +39.0% to high / −12.3% to low | −20.8% (#13) |
| **VVV** | above (+4.0%) | +29.2% to high / −29.5% to low | −5.1% (#4) 🔔 top 5: long |
| **PUMP** | below (−25.1%) | +36.5% to high / −10.4% to low | −6.3% (#5) 🔔 top 5: long |
| **WLFI** | below (−27.6%) | 🔔 below 20d low | −83.8% (#20) 🔔 bottom 5: short |
| **LIT** | below (−12.5%) | +48.1% to high / −19.7% to low | −10.4% (#7) |
| **TRUMP** | below (−30.5%) | +47.8% to high / −15.6% to low | −15.6% (#10) |
| **ENA** | below (−30.0%) | +38.1% to high / −12.3% to low | −10.2% (#6) |
| **UNI** | below (−21.4%) | +45.4% to high / −10.0% to low | −21.0% (#14) |
| **kPEPE** | below (−16.6%) | +35.3% to high / −16.6% to low | −11.8% (#8) |
| **AAVE** | below (−18.3%) | +49.8% to high / −6.9% to low | −21.7% (#15) |
| **ZRO** | below (−23.7%) | +127.5% to high / −15.9% to low | −42.2% (#17) 🔔 bottom 5: short |
| **MON** | below (−30.6%) | +115.1% to high / −11.1% to low | −43.6% (#18) 🔔 bottom 5: short |
| **BNB** | below (−14.6%) | +41.1% to high / −6.0% to low | −22.5% (#16) 🔔 bottom 5: short |
| **ADA** | below (−16.8%) | +28.2% to high / −9.7% to low | −15.4% (#9) |
| **DOGE** | below (−16.1%) | +36.5% to high / −3.5% to low | −19.4% (#11) |

_Momentum trades its top/bottom 5 at the Monday rebalance; MA and breakout act at each daily run. Spot uses the same signals but only buys: a short signal just sells what it holds._

### This week's coins (chosen 2026-11-30)

HYPE · ZEC · SOL · XMR · NEAR · XRP · VVV · PUMP · WLFI · LIT · TRUMP · ENA · UNI · kPEPE · AAVE · ZRO · MON · BNB · ADA · DOGE

_The 20 most-traded Hyperliquid futures over the past week, excluding BTC and ETH. Refreshed Mondays 00:00 UTC (5:00 AM PKT)._

## Alpaca paper account

Value **$49,357.07** · cash $45,858.92 · account ending YUU8  
Holding: 2 MU (−$424.70), 7e-09 PEPEUSD ($0.00)

**0** simulated spot trade(s) copied and open. Copies use the same number of coins as the simulation, with a real stop order on Alpaca.

Crypto spot bot: no coins on its watchlist yet (daily 00:15 UTC). Stock bot: stopped.

---
✅ Last run OK · [futures log](logs/futures_bot.log) · [spot log](logs/spot_bot.log) · [project log](PROJECT_LOG.md) · on the PC: `python dashboard.py`

<sub>This page is written by summary.py; edits by hand are overwritten.</sub>
