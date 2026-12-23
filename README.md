# SpikeAI paper trading

_Updated **Wed 23 Dec 2026, 11:06 PKT** (Wed 01:06 ET). Refreshed after every daily run. Paper trading only: no real money._

## Strategy test: MA crossover vs breakout vs momentum

**4 days left** in the evaluation (until 2026-12-27), then the best strategy is kept.  
Each simulated account started with $10,000. Futures: 2x, long and short, $500 margin per trade. Spot: 1x, buy-only, $500 per buy, copied to Alpaca for coins it lists. Both use an 8% stop.

### Futures

| Strategy | Value | Return | Below peak | Open | Closed (won) | Fees | Funding |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$11,332.22** | +13.32% | −1.02% | 1 | 7 (3) | $6.22 | +$3.15 |
| 🟠 Breakout 20/10 | **$13,265.12** | +32.65% | −8.24% | 7 | 32 (16) | $30.76 | −$35.35 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,949.06** | −0.51% | −9.59% | 5 | 53 (14) | $48.78 | −$19.81 |

**Futures leader:** 🟠 Breakout 20/10, $1,932.90 ahead of MA crossover 20/50.

### Spot

| Strategy | Value | Return | Below peak | Held | Closed (won) | Fees | On Alpaca |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$9,915.41** | −0.85% | −0.85% | 0 | 2 (0) | $4.79 | 0 |
| 🟠 Breakout 20/10 | **$9,950.08** | −0.50% | −0.91% | 4 | 1 (0) | $7.40 | 0 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,267.60** | −7.32% | −7.32% | 3 | 30 (3) | $76.84 | 1 |

**Spot leader:** 🟠 Breakout 20/10, $34.67 ahead of MA crossover 20/50.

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
| 2026-12-10 | $11,312.92 | $14,192.07 | $10,060.00 | $9,957.70 | $9,957.70 | $9,189.32 |
| 2026-12-11 | $11,316.89 | $13,960.83 | $10,078.54 | $9,957.70 | $9,957.70 | $9,211.67 |
| 2026-12-12 | $11,320.14 | $13,843.16 | $10,075.05 | $9,957.70 | $9,957.70 | $9,211.40 |
| 2026-12-13 | $11,326.33 | $13,784.22 | $9,991.16 | $9,957.70 | $9,957.70 | $9,200.19 |
| 2026-12-14 | $11,356.19 | $13,807.36 | $10,042.29 | $9,957.57 | $9,957.70 | $9,177.30 |
| 2026-12-15 | $11,312.68 | $14,035.34 | $10,074.64 | $9,915.41 | $9,957.70 | $9,121.47 |
| 2026-12-16 | $11,291.81 | $13,645.46 | $9,945.19 | $9,915.41 | $9,957.70 | $9,127.69 |
| 2026-12-17 | $11,308.60 | $13,617.75 | $10,126.12 | $9,915.41 | $9,956.88 | $9,222.48 |
| 2026-12-18 | $11,258.49 | $13,182.70 | $9,998.40 | $9,915.41 | $9,974.93 | $9,287.66 |
| 2026-12-19 | $11,274.75 | $13,296.16 | $10,113.35 | $9,915.41 | $10,021.19 | $9,329.35 |
| 2026-12-20 | $11,290.94 | $13,333.90 | $10,357.55 | $9,915.41 | $10,022.66 | $9,388.52 |
| 2026-12-21 | $11,344.71 | $13,375.96 | $10,397.64 | $9,915.41 | $9,946.10 | $9,245.69 |
| 2026-12-22 | $11,332.14 | $13,267.08 | $9,952.15 | $9,915.41 | $9,950.08 | $9,267.51 |
| now | $11,332.22 | $13,265.12 | $9,949.06 | $9,915.41 | $9,950.08 | $9,267.60 |

</details>

### Open positions

| Strategy | Coin | Side | Entry → now | Profit | To stop | To liquidation / Alpaca |
|---|---|---|---|--:|--:|--:|
| 🔵 MA | **NEAR** | ▼ Short | 4.0459 → 2.1448 | +$469.88 (+92.8%) | ✅ 103.7% | ✅ 170.6% |
| 🟠 Breakout | **SOL** | ▼ Short | 91.244 → 58.433 | +$359.60 (+71.5%) | ✅ 68.6% | ✅ 129.0% |
| 🟠 Breakout | **XRP** | ▼ Short | 1.1619 → 0.76619 | +$340.57 (+68.1%) | ✅ 63.8% | ✅ 122.0% |
| 🟠 Breakout | **NEAR** | ▼ Short | 2.5123 → 2.1448 | +$146.27 (+29.1%) | ✅ 26.5% | ✅ 67.6% |
| 🟠 Breakout | **ENA** | ▲ Long | 0.11661 → 0.11981 | +$27.42 (+5.5%) | ✅ 10.5% | ✅ 48.6% |
| 🟠 Breakout | **VVV** | ▲ Long | 28.439 → 29.382 | +$33.16 (+6.6%) | ✅ 11.0% | ✅ 41.8% |
| 🟠 Breakout | **kPEPE** | ▲ Long | 0.004132 → 0.003843 | −$69.94 (−14.0%) | 🔴 1.1% | ✅ 43.5% |
| 🟠 Breakout | **HYPE** | ▲ Long | 66.153 → 66.095 | −$0.88 (−0.2%) | ✅ 7.9% | ✅ 47.3% |
| 🟢 Momentum | **BNB** | ▼ Short | 463.35 → 449.75 | +$29.34 (+5.8%) | ✅ 11.3% | ✅ 47.4% |
| 🟢 Momentum | **ENA** | ▲ Long | 0.10246 → 0.11981 | +$169.33 (+34.0%) | ✅ 21.3% | ✅ 54.8% |
| 🟢 Momentum | **LTC** | ▲ Long | 42.8619 → 41.621 | −$28.95 (−5.8%) | ✅ 5.3% | ✅ 45.8% |
| 🟢 Momentum | **XMR** | ▲ Long | 372.60 → 371.50 | −$2.95 (−0.6%) | ✅ 7.7% | ✅ 44.2% |
| 🟢 Momentum | **NEAR** | ▼ Short | 2.3116 → 2.1448 | +$72.14 (+14.4%) | ✅ 16.4% | ✅ 54.0% |
| 🟠 Breakout (spot) | **ENA** | ▲ Long | 0.1165 → 0.1198 | +$11.60 (+2.3%) | ✅ 10.5% | not on Alpaca |
| 🟠 Breakout (spot) | **VVV** | ▲ Long | 28.398 → 29.407 | +$15.18 (+3.0%) | ✅ 11.2% | not on Alpaca |
| 🟠 Breakout (spot) | **PEPE** | ▲ Long | 0.000004125 → 0.000003843 | −$36.51 (−7.3%) | 🔴 1.2% | ⚠️ diverged |
| 🟠 Breakout (spot) | **HYPE** | ▲ Long | 66.09 → 66.04 | −$2.87 (−0.6%) | ✅ 7.9% | 🔴 copy failed |
| 🟢 Momentum (spot) | **ENA** | ▲ Long | 0.1024 → 0.1198 | +$82.04 (+16.4%) | ✅ 21.4% | not on Alpaca |
| 🟢 Momentum (spot) | **LTC** | ▲ Long | 42.84 → 41.62 | −$16.66 (−3.3%) | ✅ 5.3% | ✅ copied |
| 🟢 Momentum (spot) | **XMR** | ▲ Long | 372.23 → 371.34 | −$3.69 (−0.7%) | ✅ 7.8% | not on Alpaca |

_Distance = how far the price can still move against the position. ✅ over 5% · ⚠️ 2–5% · 🔴 under 2%. Spot can't be liquidated; its last column shows whether the trade is copied to Alpaca._

### Recent trades

| Time (PKT) | Strategy | Coin | What | Price | Result |
|---|---|---|---|--:|--:|
| Wed 23 Dec, 11:06 | 🟠 Breakout (spot) | **HYPE** | Bought | 66.09 | fee $1.25 |
| Wed 23 Dec, 11:05 | 🟠 Breakout | **HYPE** | Closed | 66.153 | +$88.19 |
| Wed 23 Dec, 11:05 | 🟠 Breakout | **HYPE** | Opened long | 66.153 | fee $0.45 |
| Wed 23 Dec, 11:05 | 🟠 Breakout | **BNB** | Closed | 449.79 | +$291.49 |
| Wed 23 Dec, 04:00 | 🟢 Momentum | **STRK** | Stopped out | 0.057483 | −$81.19 |
| Wed 23 Dec, 03:00 | 🟢 Momentum | **SOL** | Stopped out | 62.2868 | −$78.94 |
| Wed 23 Dec, 01:00 | 🟢 Momentum | **ZEC** | Stopped out | 706.49 | −$80.05 |
| Mon 21 Dec, 20:00 | 🟢 Momentum | **VVV** | Stopped out | 28.4274 | −$80.52 |
| Mon 21 Dec, 20:00 | 🟢 Momentum (spot) | **VVV** | Stopped out | 28.3949 | −$42.30 |
| Mon 21 Dec, 15:00 | 🟢 Momentum | **INIT** | Stopped out | 0.28915 | −$78.93 |
| Mon 21 Dec, 15:00 | 🟢 Momentum (spot) | **INIT** | Stopped out | 0.2881 | −$42.30 |
| Mon 21 Dec, 10:46 | 🟢 Momentum | **XPL** | Closed | 0.024256 | +$61.94 |
| Mon 21 Dec, 10:46 | 🟢 Momentum | **STRK** | Closed | 0.05324 | +$399.02 |
| Mon 21 Dec, 10:46 | 🟢 Momentum | **DOGE** | Closed | 0.048187 | −$10.78 |
| Mon 21 Dec, 10:46 | 🟢 Momentum | **LTC** | Opened long | 42.8619 | fee $0.45 |

### Signal board (daily candle of 2026-12-22)

What each strategy sees per coin. 🔔 = the condition for a trade is met.

| Coin | MA: 20d vs 50d | Breakout: vs 20-day range | Momentum: 14d return |
|---|---|---|---|
| **HYPE** | below (−5.7%) | 🔔 above 20d high | +15.6% (#7) |
| **SOL** | below (−16.0%) | +22.0% to high / −14.0% to low | +1.2% (#18) 🔔 bottom 5: short |
| **ZEC** | below (−14.1%) | +25.7% to high / −24.2% to low | +1.7% (#17) 🔔 bottom 5: short |
| **XRP** | below (−15.8%) | +22.8% to high / −17.0% to low | −1.2% (#19) 🔔 bottom 5: short |
| **NEAR** | below (−14.1%) | +59.0% to high / −5.4% to low | −23.7% (#20) 🔔 bottom 5: short |
| **ENA** | below (−10.0%) | +14.1% to high / −36.3% to low | +10.9% (#10) |
| **XMR** | below (−22.7%) | +6.7% to high / −37.5% to low | +9.8% (#12) |
| **DOGE** | below (−15.1%) | +17.7% to high / −18.9% to low | +5.5% (#14) |
| **VVV** | above (+5.9%) | +10.4% to high / −31.4% to low | +28.4% (#2) 🔔 top 5: long |
| **LIT** | below (−16.4%) | +26.4% to high / −28.0% to low | +25.8% (#3) 🔔 top 5: long |
| **STRK** | above (+17.6%) | +43.6% to high / −57.0% to low | +16.3% (#6) |
| **PUMP** | below (−12.6%) | +12.7% to high / −24.9% to low | +10.8% (#11) |
| **WLD** | below (−14.9%) | +9.7% to high / −31.9% to low | +21.2% (#5) 🔔 top 5: long |
| **INIT** | above (+27.3%) | +84.8% to high / −51.0% to low | +37.6% (#1) 🔔 top 5: long |
| **TAO** | below (−14.5%) | +11.2% to high / −21.9% to low | +12.1% (#8) |
| **LTC** | below (−10.3%) | +4.4% to high / −26.7% to low | +21.6% (#4) 🔔 top 5: long |
| **kPEPE** | below (−6.5%) | +7.0% to high / −37.4% to low | +8.5% (#13) |
| **BNB** | below (−17.7%) | +24.5% to high / −13.4% to low | +3.3% (#16) 🔔 bottom 5: short |
| **AAVE** | below (−11.9%) | +7.9% to high / −23.6% to low | +4.6% (#15) |
| **FARTCOIN** | below (−24.5%) | +31.2% to high / −25.2% to low | +11.7% (#9) |

_Momentum trades its top/bottom 5 at the Monday rebalance; MA and breakout act at each daily run. Spot uses the same signals but only buys: a short signal just sells what it holds._

### This week's coins (chosen 2026-12-21)

HYPE · SOL · ZEC · XRP · NEAR · ENA · XMR · DOGE · VVV · LIT · STRK · PUMP · WLD · INIT · TAO · LTC · kPEPE · BNB · AAVE · FARTCOIN

_The 20 most-traded Hyperliquid futures over the past week, excluding BTC and ETH. Refreshed Mondays 00:00 UTC (5:00 AM PKT)._

## Alpaca paper account

Value **$49,343.79** · cash $43,749.62 · account ending YUU8  
Holding: 11.6422 LTCUSD (−$18.16), 2 MU (−$343.54), 1.33785e+08 PEPEUSD (−$13.65)

**1** simulated spot trade(s) copied and open · ⚠️ 1 diverged (Alpaca's stop fired, the simulation's didn't) · 🔴 1 copy error(s): see the spot log. Copies use the same number of coins as the simulation, with a real stop order on Alpaca.

Crypto spot bot: no coins on its watchlist yet (daily 00:15 UTC). Stock bot: stopped.

---
✅ Last run OK · [futures log](logs/futures_bot.log) · [spot log](logs/spot_bot.log) · [project log](PROJECT_LOG.md) · on the PC: `python dashboard.py`

<sub>This page is written by summary.py; edits by hand are overwritten.</sub>
