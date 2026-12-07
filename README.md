# SpikeAI paper trading

_Updated **Mon 07 Dec 2026, 13:21 PKT** (Mon 03:21 ET). Refreshed after every daily run. Paper trading only: no real money._

## Strategy test: MA crossover vs breakout vs momentum

**20 days left** in the evaluation (until 2026-12-27), then the best strategy is kept.  
Each simulated account started with $10,000. Futures: 2x, long and short, $500 margin per trade. Spot: 1x, buy-only, $500 per buy, copied to Alpaca for coins it lists. Both use an 8% stop.

### Futures

| Strategy | Value | Return | Below peak | Open | Closed (won) | Fees | Funding |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$11,225.87** | +12.26% | −1.95% | 1 | 6 (3) | $5.35 | +$0.75 |
| 🟠 Breakout 20/10 | **$13,825.50** | +38.26% | −4.36% | 11 | 22 (9) | $24.30 | −$24.70 |
| 🟢 Momentum 14d, 5 long/5 short | **$10,645.41** | +6.45% | −3.26% | 10 | 33 (12) | $32.91 | −$23.94 |

**Futures leader:** 🟠 Breakout 20/10, $2,599.63 ahead of MA crossover 20/50.

### Spot

| Strategy | Value | Return | Below peak | Held | Closed (won) | Fees | On Alpaca |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$9,957.70** | −0.42% | −0.42% | 0 | 1 (0) | $2.40 | 0 |
| 🟠 Breakout 20/10 | **$9,957.70** | −0.42% | −0.83% | 0 | 1 (0) | $2.40 | 0 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,390.59** | −6.09% | −6.09% | 5 | 20 (2) | $54.80 | 0 |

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
| now | $11,225.87 | $13,825.50 | $10,645.41 | $9,957.70 | $9,957.70 | $9,390.59 |

</details>

### Open positions

| Strategy | Coin | Side | Entry → now | Profit | To stop | To liquidation / Alpaca |
|---|---|---|---|--:|--:|--:|
| 🔵 MA | **NEAR** | ▼ Short | 4.0459 → 2.8925 | +$285.08 (+56.5%) | ✅ 51.1% | ✅ 100.4% |
| 🟠 Breakout | **SOL** | ▼ Short | 91.244 → 62.238 | +$317.89 (+63.4%) | ✅ 58.3% | ✅ 114.8% |
| 🟠 Breakout | **ENA** | ▼ Short | 0.1646 → 0.092454 | +$438.31 (+87.0%) | ✅ 92.3% | ✅ 155.0% |
| 🟠 Breakout | **XRP** | ▼ Short | 1.1619 → 0.79457 | +$316.15 (+63.1%) | ✅ 57.9% | ✅ 114.1% |
| 🟠 Breakout | **HYPE** | ▼ Short | 71.8649 → 62.573 | +$129.30 (+25.6%) | ✅ 24.0% | ✅ 64.7% |
| 🟠 Breakout | **UNI** | ▼ Short | 6.1326 → 4.0581 | +$338.27 (+67.6%) | ✅ 63.2% | ✅ 115.9% |
| 🟠 Breakout | **BNB** | ▼ Short | 632.05 → 463.85 | +$266.12 (+53.0%) | ✅ 47.2% | ✅ 94.9% |
| 🟠 Breakout | **AAVE** | ▼ Short | 111.00 → 86.009 | +$225.17 (+45.0%) | ✅ 39.4% | ✅ 84.4% |
| 🟠 Breakout | **XMR** | ▼ Short | 490.83 → 311.04 | +$366.30 (+73.2%) | ✅ 70.4% | ✅ 115.3% |
| 🟠 Breakout | **kPEPE** | ▼ Short | 0.003924 → 0.00372 | +$51.99 (+10.6%) | ✅ 13.9% | ✅ 49.8% |
| 🟠 Breakout | **WLFI** | ▼ Short | 0.01626 → 0.007138 | +$561.01 (+118.0%) | ✅ 146.0% | ✅ 205.5% |
| 🟠 Breakout | **LIT** | ▼ Short | 2.1231 → 2.0492 | +$34.81 (+7.0%) | ✅ 11.9% | ✅ 41.3% |
| 🟢 Momentum | **NEAR** | ▲ Long | 2.8836 → 2.8925 | +$3.08 (+0.6%) | ✅ 8.3% | ✅ 47.5% |
| 🟢 Momentum | **HYPE** | ▲ Long | 62.5549 → 62.573 | +$0.29 (+0.1%) | ✅ 8.0% | ✅ 47.4% |
| 🟢 Momentum | **ZEC** | ▲ Long | 811.97 → 813.78 | +$2.23 (+0.4%) | ✅ 8.2% | ✅ 47.5% |
| 🟢 Momentum | **kPEPE** | ▲ Long | 0.003707 → 0.00372 | +$3.51 (+0.7%) | ✅ 8.3% | ✅ 47.6% |
| 🟢 Momentum | **STRK** | ▲ Long | 0.06144 → 0.06116 | −$4.56 (−0.9%) | ✅ 7.6% | ✅ 44.2% |
| 🟢 Momentum | **WLFI** | ▼ Short | 0.0071372 → 0.007138 | −$0.12 (−0.0%) | ✅ 8.0% | ✅ 36.3% |
| 🟢 Momentum | **XPL** | ▼ Short | 0.023682 → 0.023687 | −$0.21 (−0.0%) | ✅ 8.0% | ✅ 42.8% |
| 🟢 Momentum | **XMR** | ▼ Short | 310.91 → 311.04 | −$0.42 (−0.1%) | ✅ 8.0% | ✅ 36.3% |
| 🟢 Momentum | **BNB** | ▼ Short | 463.35 → 463.85 | −$1.09 (−0.2%) | ✅ 7.9% | ✅ 42.7% |
| 🟢 Momentum | **TRUMP** | ▼ Short | 0.74428 → 0.74475 | −$0.63 (−0.1%) | ✅ 7.9% | ✅ 42.8% |
| 🟢 Momentum (spot) | **NEAR** | ▲ Long | 2.8879 → 2.8933 | −$1.56 (−0.3%) | ✅ 8.2% | not on Alpaca |
| 🟢 Momentum (spot) | **HYPE** | ▲ Long | 62.5573 → 62.59 | −$2.24 (−0.4%) | ✅ 8.0% | 🔴 copy failed |
| 🟢 Momentum (spot) | **ZEC** | ▲ Long | 814.07 → 813.24 | −$3.01 (−0.6%) | ✅ 7.9% | not on Alpaca |
| 🟢 Momentum (spot) | **PEPE** | ▲ Long | 0.000003728 → 0.000003728 | −$2.50 (−0.5%) | ✅ 8.0% | 🔴 copy failed |
| 🟢 Momentum (spot) | **STRK** | ▲ Long | 0.06131 → 0.06131 | −$2.50 (−0.5%) | ✅ 8.0% | not on Alpaca |

_Distance = how far the price can still move against the position. ✅ over 5% · ⚠️ 2–5% · 🔴 under 2%. Spot can't be liquidated; its last column shows whether the trade is copied to Alpaca._

### Recent trades

| Time (PKT) | Strategy | Coin | What | Price | Result |
|---|---|---|---|--:|--:|
| Mon 07 Dec, 13:21 | 🟢 Momentum | **TRUMP** | Opened short | 0.74428 | fee $0.45 |
| Mon 07 Dec, 13:21 | 🟢 Momentum (spot) | **VVV** | Sold | 24.7156 | +$113.26 |
| Mon 07 Dec, 13:21 | 🟢 Momentum (spot) | **NEAR** | Bought | 2.8879 | fee $1.25 |
| Mon 07 Dec, 13:21 | 🟢 Momentum (spot) | **HYPE** | Bought | 62.5573 | fee $1.25 |
| Mon 07 Dec, 13:21 | 🟢 Momentum (spot) | **ZEC** | Bought | 814.07 | fee $1.25 |
| Mon 07 Dec, 13:21 | 🟢 Momentum (spot) | **PEPE** | Bought | 0.000003728 | fee $1.25 |
| Mon 07 Dec, 13:21 | 🟢 Momentum (spot) | **STRK** | Bought | 0.06131 | fee $1.25 |
| Mon 07 Dec, 13:20 | 🔵 MA | **ZRO** | Closed | 0.70928 | +$562.86 |
| Mon 07 Dec, 13:20 | 🟠 Breakout | **ZRO** | Closed | 0.7093 | +$516.47 |
| Mon 07 Dec, 13:20 | 🟠 Breakout | **MON** | Closed | 0.0073176 | +$79.97 |
| Mon 07 Dec, 13:20 | 🟠 Breakout | **ADA** | Closed | 0.1305 | −$70.99 |
| Mon 07 Dec, 13:20 | 🟢 Momentum | **ZRO** | Closed | 0.70915 | +$371.10 |
| Mon 07 Dec, 13:20 | 🟢 Momentum | **ENA** | Closed | 0.092479 | +$384.65 |
| Mon 07 Dec, 13:20 | 🟢 Momentum | **VVV** | Closed | 24.7436 | +$222.94 |
| Mon 07 Dec, 13:20 | 🟢 Momentum | **NEAR** | Opened long | 2.8836 | fee $0.45 |

### Signal board (daily candle of 2026-12-06)

What each strategy sees per coin. 🔔 = the condition for a trade is met.

| Coin | MA: 20d vs 50d | Breakout: vs 20-day range | Momentum: 14d return |
|---|---|---|---|
| **HYPE** | below (−11.9%) | +15.6% to high / −12.5% to low | −1.0% (#4) 🔔 top 5: long |
| **ZEC** | below (−20.8%) | +20.3% to high / −18.8% to low | +2.4% (#3) 🔔 top 5: long |
| **SOL** | below (−16.8%) | +28.2% to high / −15.1% to low | −13.5% (#12) |
| **NEAR** | below (−17.1%) | +23.6% to high / −13.2% to low | −3.4% (#5) 🔔 top 5: long |
| **XRP** | below (−16.3%) | +33.3% to high / −15.9% to low | −17.1% (#15) |
| **XMR** | below (−18.3%) | +76.9% to high / −20.7% to low | −39.5% (#18) 🔔 bottom 5: short |
| **STRK** | below (−15.3%) | +9.7% to high / −58.1% to low | +85.3% (#1) 🔔 top 5: long |
| **TRUMP** | below (−30.2%) | +51.1% to high / −13.8% to low | −17.2% (#16) 🔔 bottom 5: short |
| **LIT** | below (−13.4%) | +50.3% to high / −18.5% to low | −14.1% (#13) |
| **PUMP** | below (−24.9%) | +27.0% to high / −16.7% to low | −8.9% (#6) |
| **DOGE** | below (−16.0%) | +24.0% to high / −15.2% to low | −11.3% (#9) |
| **kPEPE** | below (−16.9%) | +15.3% to high / −28.5% to low | +3.6% (#2) 🔔 top 5: long |
| **BNB** | below (−15.0%) | +30.7% to high / −12.9% to low | −18.0% (#17) 🔔 bottom 5: short |
| **ENA** | below (−29.9%) | +32.2% to high / −15.5% to low | −9.3% (#7) |
| **VVV** | above (+4.6%) | +30.1% to high / −18.9% to low | −11.4% (#10) |
| **WLFI** | below (−30.5%) | +546.9% to high / −5.4% to low | −83.4% (#20) 🔔 bottom 5: short |
| **AAVE** | below (−18.4%) | +34.2% to high / −17.0% to low | −13.0% (#11) |
| **SUI** | below (−17.3%) | +26.7% to high / −15.2% to low | −10.5% (#8) |
| **XPL** | below (−23.4%) | +112.0% to high / −2.2% to low | −47.8% (#19) 🔔 bottom 5: short |
| **UNI** | below (−21.6%) | +36.0% to high / −15.8% to low | −14.4% (#14) |

_Momentum trades its top/bottom 5 at the Monday rebalance; MA and breakout act at each daily run. Spot uses the same signals but only buys: a short signal just sells what it holds._

### This week's coins (chosen 2026-12-07)

HYPE · ZEC · SOL · NEAR · XRP · XMR · STRK · TRUMP · LIT · PUMP · DOGE · kPEPE · BNB · ENA · VVV · WLFI · AAVE · SUI · XPL · UNI

_The 20 most-traded Hyperliquid futures over the past week, excluding BTC and ETH. Refreshed Mondays 00:00 UTC (5:00 AM PKT)._

## Alpaca paper account

Value **$49,311.98** · cash $44,847.41 · account ending YUU8  
Holding: 2 MU (−$465.86), 1.33785e+08 PEPEUSD (−$2.68)

**0** simulated spot trade(s) copied and open · 🔴 2 copy error(s): see the spot log. Copies use the same number of coins as the simulation, with a real stop order on Alpaca.

Crypto spot bot: no coins on its watchlist yet (daily 00:15 UTC). Stock bot: stopped.

---
✅ Last run OK · [futures log](logs/futures_bot.log) · [spot log](logs/spot_bot.log) · [project log](PROJECT_LOG.md) · on the PC: `python dashboard.py`

<sub>This page is written by summary.py; edits by hand are overwritten.</sub>
