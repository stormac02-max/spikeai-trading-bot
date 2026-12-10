# SpikeAI paper trading

_Updated **Thu 10 Dec 2026, 19:32 PKT** (Thu 09:32 ET). Refreshed after every daily run. Paper trading only: no real money._

## Strategy test: MA crossover vs breakout vs momentum

**17 days left** in the evaluation (until 2026-12-27), then the best strategy is kept.  
Each simulated account started with $10,000. Futures: 2x, long and short, $500 margin per trade. Spot: 1x, buy-only, $500 per buy, copied to Alpaca for coins it lists. Both use an 8% stop.

### Futures

| Strategy | Value | Return | Below peak | Open | Closed (won) | Fees | Funding |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$11,261.69** | +12.62% | −1.64% | 1 | 6 (3) | $5.35 | +$1.17 |
| 🟠 Breakout 20/10 | **$13,664.06** | +36.64% | −5.48% | 11 | 22 (9) | $24.30 | −$28.95 |
| 🟢 Momentum 14d, 5 long/5 short | **$10,114.85** | +1.15% | −8.08% | 4 | 39 (12) | $35.61 | −$30.01 |

**Futures leader:** 🟠 Breakout 20/10, $2,402.37 ahead of MA crossover 20/50.

### Spot

| Strategy | Value | Return | Below peak | Held | Closed (won) | Fees | On Alpaca |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$9,957.70** | −0.42% | −0.42% | 0 | 1 (0) | $2.40 | 0 |
| 🟠 Breakout 20/10 | **$9,957.70** | −0.42% | −0.83% | 0 | 1 (0) | $2.40 | 0 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,236.79** | −7.63% | −7.63% | 2 | 23 (2) | $58.24 | 0 |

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
| 2026-12-08 | $11,244.66 | $13,870.04 | $10,210.47 | $9,957.70 | $9,957.70 | $9,244.56 |
| 2026-12-09 | $11,261.52 | $13,666.09 | $10,112.17 | $9,957.70 | $9,957.70 | $9,236.79 |
| now | $11,261.69 | $13,664.06 | $10,114.85 | $9,957.70 | $9,957.70 | $9,236.79 |

</details>

### Open positions

| Strategy | Coin | Side | Entry → now | Profit | To stop | To liquidation / Alpaca |
|---|---|---|---|--:|--:|--:|
| 🔵 MA | **NEAR** | ▼ Short | 4.0459 → 2.7493 | +$320.47 (+63.5%) | ✅ 58.9% | ✅ 110.9% |
| 🟠 Breakout | **SOL** | ▼ Short | 91.244 → 60.513 | +$336.80 (+67.1%) | ✅ 62.8% | ✅ 120.9% |
| 🟠 Breakout | **ENA** | ▼ Short | 0.1646 → 0.10095 | +$386.69 (+76.7%) | ✅ 76.1% | ✅ 133.6% |
| 🟠 Breakout | **XRP** | ▼ Short | 1.1619 → 0.8115 | +$301.58 (+60.3%) | ✅ 54.6% | ✅ 109.5% |
| 🟠 Breakout | **HYPE** | ▼ Short | 71.8649 → 64.004 | +$109.38 (+21.6%) | ✅ 21.3% | ✅ 61.1% |
| 🟠 Breakout | **UNI** | ▼ Short | 6.1326 → 3.9206 | +$360.70 (+72.1%) | ✅ 68.9% | ✅ 123.5% |
| 🟠 Breakout | **BNB** | ▼ Short | 632.05 → 450.99 | +$286.47 (+57.1%) | ✅ 51.4% | ✅ 100.5% |
| 🟠 Breakout | **AAVE** | ▼ Short | 111.00 → 94.854 | +$145.48 (+29.1%) | ✅ 26.4% | ✅ 67.2% |
| 🟠 Breakout | **XMR** | ▼ Short | 490.83 → 338.64 | +$310.07 (+61.9%) | ✅ 56.5% | ✅ 97.8% |
| 🟠 Breakout | **kPEPE** | ▼ Short | 0.003924 → 0.003692 | +$59.12 (+12.1%) | ✅ 14.8% | ✅ 50.7% |
| 🟠 Breakout | **WLFI** | ▼ Short | 0.01626 → 0.007261 | +$553.45 (+117.3%) | ✅ 141.9% | ✅ 199.6% |
| 🟠 Breakout | **LIT** | ▼ Short | 2.1231 → 2.0416 | +$38.39 (+7.7%) | ✅ 12.3% | ✅ 41.9% |
| 🟢 Momentum | **NEAR** | ▲ Long | 2.8836 → 2.7493 | −$46.58 (−9.3%) | ⚠️ 3.5% | ✅ 44.7% |
| 🟢 Momentum | **kPEPE** | ▲ Long | 0.003707 → 0.003692 | −$4.05 (−0.8%) | ✅ 7.6% | ✅ 47.4% |
| 🟢 Momentum | **BNB** | ▼ Short | 463.35 → 450.99 | +$26.67 (+5.3%) | ✅ 11.0% | ✅ 46.8% |
| 🟢 Momentum | **TRUMP** | ▼ Short | 0.74428 → 0.756 | −$15.75 (−3.2%) | ✅ 6.3% | ✅ 40.4% |
| 🟢 Momentum (spot) | **NEAR** | ▲ Long | 2.8879 → 2.7461 | −$26.92 (−5.4%) | ⚠️ 3.3% | not on Alpaca |
| 🟢 Momentum (spot) | **PEPE** | ▲ Long | 0.000003728 → 0.000003687 | −$7.97 (−1.6%) | ✅ 7.0% | 🔴 copy failed |

_Distance = how far the price can still move against the position. ✅ over 5% · ⚠️ 2–5% · 🔴 under 2%. Spot can't be liquidated; its last column shows whether the trade is copied to Alpaca._

### Recent trades

| Time (PKT) | Strategy | Coin | What | Price | Result |
|---|---|---|---|--:|--:|
| Wed 09 Dec, 21:00 | 🟢 Momentum | **WLFI** | Stopped out | 0.0077082 | −$86.28 |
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

### Signal board (daily candle of 2026-12-09)

What each strategy sees per coin. 🔔 = the condition for a trade is met.

| Coin | MA: 20d vs 50d | Breakout: vs 20-day range | Momentum: 14d return |
|---|---|---|---|
| **HYPE** | below (−12.1%) | +12.0% to high / −15.2% to low | +4.4% (#3) 🔔 top 5: long |
| **ZEC** | below (−21.2%) | +23.7% to high / −16.6% to low | +3.1% (#4) 🔔 top 5: long |
| **SOL** | below (−16.6%) | +25.8% to high / −16.6% to low | −11.5% (#10) |
| **NEAR** | below (−16.0%) | +26.9% to high / −11.0% to low | −8.1% (#8) |
| **XRP** | below (−16.3%) | +25.9% to high / −20.6% to low | −13.1% (#12) |
| **XMR** | below (−20.7%) | +48.6% to high / −33.4% to low | −31.1% (#18) 🔔 bottom 5: short |
| **STRK** | below (−7.9%) | +89.6% to high / −43.2% to low | +38.4% (#1) 🔔 top 5: long |
| **TRUMP** | below (−29.3%) | +44.4% to high / −17.6% to low | −13.6% (#13) |
| **LIT** | below (−15.7%) | +56.9% to high / −15.0% to low | −17.7% (#17) 🔔 bottom 5: short |
| **PUMP** | below (−23.4%) | +20.2% to high / −21.2% to low | −2.9% (#6) |
| **DOGE** | below (−16.0%) | +23.2% to high / −15.7% to low | −11.9% (#11) |
| **kPEPE** | below (−16.6%) | +10.7% to high / −31.4% to low | +5.0% (#2) 🔔 top 5: long |
| **BNB** | below (−15.9%) | +29.7% to high / −12.8% to low | −17.3% (#16) 🔔 bottom 5: short |
| **ENA** | below (−28.4%) | +15.3% to high / −22.6% to low | −0.7% (#5) 🔔 top 5: long |
| **VVV** | above (+6.2%) | +23.5% to high / −23.0% to low | −15.3% (#14) |
| **WLFI** | below (−40.3%) | +504.9% to high / −10.9% to low | −81.9% (#20) 🔔 bottom 5: short |
| **AAVE** | below (−18.3%) | +19.6% to high / −23.6% to low | −2.9% (#7) |
| **SUI** | below (−17.2%) | +22.3% to high / −17.1% to low | −10.1% (#9) |
| **XPL** | below (−24.9%) | +102.0% to high / −7.7% to low | −48.4% (#19) 🔔 bottom 5: short |
| **UNI** | below (−22.0%) | +34.7% to high / −14.4% to low | −17.0% (#15) |

_Momentum trades its top/bottom 5 at the Monday rebalance; MA and breakout act at each daily run. Spot uses the same signals but only buys: a short signal just sells what it holds._

### This week's coins (chosen 2026-12-07)

HYPE · ZEC · SOL · NEAR · XRP · XMR · STRK · TRUMP · LIT · PUMP · DOGE · kPEPE · BNB · ENA · VVV · WLFI · AAVE · SUI · XPL · UNI

_The 20 most-traded Hyperliquid futures over the past week, excluding BTC and ETH. Refreshed Mondays 00:00 UTC (5:00 AM PKT)._

## Alpaca paper account

Value **$49,393.56** · cash $44,847.41 · account ending YUU8  
Holding: 2 MU (−$379.93), 1.33785e+08 PEPEUSD (−$8.03)

**0** simulated spot trade(s) copied and open · 🔴 1 copy error(s): see the spot log. Copies use the same number of coins as the simulation, with a real stop order on Alpaca.

Crypto spot bot: no coins on its watchlist yet (daily 00:15 UTC). Stock bot: stopped.

---
✅ Last run OK · [futures log](logs/futures_bot.log) · [spot log](logs/spot_bot.log) · [project log](PROJECT_LOG.md) · on the PC: `python dashboard.py`

<sub>This page is written by summary.py; edits by hand are overwritten.</sub>
