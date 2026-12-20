# SpikeAI paper trading

_Updated **Sun 20 Dec 2026, 10:07 PKT** (Sun 00:07 ET). Refreshed after every daily run. Paper trading only: no real money._

## Strategy test: MA crossover vs breakout vs momentum

**7 days left** in the evaluation (until 2026-12-27), then the best strategy is kept.  
Each simulated account started with $10,000. Futures: 2x, long and short, $500 margin per trade. Spot: 1x, buy-only, $500 per buy, copied to Alpaca for coins it lists. Both use an 8% stop.

### Futures

| Strategy | Value | Return | Below peak | Open | Closed (won) | Fees | Funding |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$11,274.83** | +12.75% | −1.53% | 1 | 7 (3) | $6.22 | +$2.75 |
| 🟠 Breakout 20/10 | **$13,296.44** | +32.96% | −8.02% | 8 | 30 (14) | $29.57 | −$36.62 |
| 🟢 Momentum 14d, 5 long/5 short | **$10,112.22** | +1.12% | −8.10% | 6 | 45 (12) | $41.84 | −$22.16 |

**Futures leader:** 🟠 Breakout 20/10, $2,021.61 ahead of MA crossover 20/50.

### Spot

| Strategy | Value | Return | Below peak | Held | Closed (won) | Fees | On Alpaca |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$9,915.41** | −0.85% | −0.85% | 0 | 2 (0) | $4.79 | 0 |
| 🟠 Breakout 20/10 | **$10,021.19** | +0.21% | −0.20% | 3 | 1 (0) | $6.15 | 1 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,329.35** | −6.71% | −6.71% | 2 | 27 (2) | $67.83 | 0 |

**Spot leader:** 🟠 Breakout 20/10, $105.78 ahead of MA crossover 20/50.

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
| now | $11,274.83 | $13,296.44 | $10,112.22 | $9,915.41 | $10,021.19 | $9,329.35 |

</details>

### Open positions

| Strategy | Coin | Side | Entry → now | Profit | To stop | To liquidation / Alpaca |
|---|---|---|---|--:|--:|--:|
| 🔵 MA | **NEAR** | ▼ Short | 4.0459 → 2.3754 | +$412.89 (+81.6%) | ✅ 84.0% | ✅ 144.3% |
| 🟠 Breakout | **SOL** | ▼ Short | 91.244 → 59.366 | +$349.37 (+69.5%) | ✅ 66.0% | ✅ 125.3% |
| 🟠 Breakout | **XRP** | ▼ Short | 1.1619 → 0.78162 | +$327.29 (+65.5%) | ✅ 60.5% | ✅ 117.5% |
| 🟠 Breakout | **HYPE** | ▼ Short | 71.8649 → 66.083 | +$80.46 (+15.8%) | ✅ 17.4% | ✅ 56.2% |
| 🟠 Breakout | **BNB** | ▼ Short | 632.05 → 449.85 | +$288.28 (+57.3%) | ✅ 51.7% | ✅ 101.1% |
| 🟠 Breakout | **NEAR** | ▼ Short | 2.5123 → 2.3754 | +$54.48 (+10.9%) | ✅ 14.2% | ✅ 51.3% |
| 🟠 Breakout | **ENA** | ▲ Long | 0.11661 → 0.12935 | +$109.24 (+21.9%) | ✅ 17.1% | ✅ 52.5% |
| 🟠 Breakout | **VVV** | ▲ Long | 28.439 → 29.601 | +$40.86 (+8.2%) | ✅ 11.6% | ✅ 42.3% |
| 🟠 Breakout | **kPEPE** | ▲ Long | 0.004132 → 0.004072 | −$14.52 (−2.9%) | ✅ 6.6% | ✅ 46.6% |
| 🟢 Momentum | **BNB** | ▼ Short | 463.35 → 449.85 | +$29.14 (+5.8%) | ✅ 11.2% | ✅ 47.3% |
| 🟢 Momentum | **ENA** | ▲ Long | 0.10246 → 0.12935 | +$262.45 (+52.6%) | ✅ 27.1% | ✅ 58.2% |
| 🟢 Momentum | **STRK** | ▲ Long | 0.03833 → 0.04626 | +$206.89 (+40.6%) | ✅ 23.8% | ✅ 54.8% |
| 🟢 Momentum | **XPL** | ▼ Short | 0.025829 → 0.025674 | +$5.99 (+1.2%) | ✅ 8.7% | ✅ 37.3% |
| 🟢 Momentum | **SOL** | ▼ Short | 57.673 → 59.366 | −$29.36 (−5.9%) | ⚠️ 4.9% | ✅ 42.3% |
| 🟢 Momentum | **DOGE** | ▼ Short | 0.047647 → 0.049508 | −$39.07 (−7.8%) | ⚠️ 3.9% | ✅ 37.6% |
| 🟠 Breakout (spot) | **ENA** | ▲ Long | 0.1165 → 0.129 | +$50.88 (+10.2%) | ✅ 16.9% | not on Alpaca |
| 🟠 Breakout (spot) | **VVV** | ▲ Long | 28.398 → 29.551 | +$17.70 (+3.5%) | ✅ 11.6% | not on Alpaca |
| 🟠 Breakout (spot) | **PEPE** | ▲ Long | 0.000004125 → 0.000004071 | −$9.01 (−1.8%) | ✅ 6.8% | ✅ copied |
| 🟢 Momentum (spot) | **ENA** | ▲ Long | 0.1024 → 0.129 | +$126.74 (+25.3%) | ✅ 27.0% | not on Alpaca |
| 🟢 Momentum (spot) | **STRK** | ▲ Long | 0.038416 → 0.04629 | +$99.47 (+19.9%) | ✅ 23.6% | not on Alpaca |

_Distance = how far the price can still move against the position. ✅ over 5% · ⚠️ 2–5% · 🔴 under 2%. Spot can't be liquidated; its last column shows whether the trade is copied to Alpaca._

### Recent trades

| Time (PKT) | Strategy | Coin | What | Price | Result |
|---|---|---|---|--:|--:|
| Sun 20 Dec, 10:07 | 🟠 Breakout | **XMR** | Closed | 376.78 | +$231.46 |
| Sat 19 Dec, 10:18 | 🟠 Breakout (spot) | **VVV** | Bought | 28.398 | fee $1.25 |
| Sat 19 Dec, 10:18 | 🟠 Breakout (spot) | **PEPE** | Bought | 0.000004125 | fee $1.25 |
| Sat 19 Dec, 10:17 | 🟠 Breakout | **AAVE** | Closed | 96.5931 | +$127.03 |
| Sat 19 Dec, 10:17 | 🟠 Breakout | **VVV** | Opened long | 28.439 | fee $0.45 |
| Sat 19 Dec, 10:17 | 🟠 Breakout | **kPEPE** | Closed | 0.004132 | −$65.45 |
| Sat 19 Dec, 10:17 | 🟠 Breakout | **kPEPE** | Opened long | 0.004132 | fee $0.45 |
| Sat 19 Dec, 10:17 | 🟠 Breakout | **UNI** | Closed | 4.4354 | +$277.72 |
| Fri 18 Dec, 10:28 | 🟠 Breakout | **ENA** | Closed | 0.11661 | +$296.47 |
| Fri 18 Dec, 10:28 | 🟠 Breakout | **ENA** | Opened long | 0.11661 | fee $0.45 |
| Fri 18 Dec, 10:28 | 🟠 Breakout (spot) | **ENA** | Bought | 0.1165 | fee $1.25 |
| Fri 18 Dec, 00:00 | 🟠 Breakout | **ZEC** | Stopped out | 687.06 | −$79.97 |
| Thu 17 Dec, 01:00 | 🟠 Breakout | **LIT** | Stopped out | 2.2929 | −$81.93 |
| Thu 17 Dec, 00:00 | 🟢 Momentum | **LIT** | Stopped out | 2.2903 | −$82.65 |
| Wed 16 Dec, 13:00 | 🔵 MA (spot) | **STRK** | Stopped out | 0.041142 | −$42.30 |

### Signal board (daily candle of 2026-12-19)

What each strategy sees per coin. 🔔 = the condition for a trade is met.

| Coin | MA: 20d vs 50d | Breakout: vs 20-day range | Momentum: 14d return |
|---|---|---|---|
| **HYPE** | below (−7.5%) | +8.4% to high / −18.0% to low | +13.1% (#10) |
| **ZEC** | below (−15.0%) | +44.5% to high / −12.9% to low | −17.7% (#19) 🔔 bottom 5: short |
| **SOL** | below (−15.8%) | +23.2% to high / −13.8% to low | +6.4% (#15) |
| **NEAR** | below (−13.0%) | +46.8% to high / −12.7% to low | −13.9% (#18) 🔔 bottom 5: short |
| **XRP** | below (−15.7%) | +21.5% to high / −18.4% to low | +7.5% (#13) |
| **ENA** | below (−14.9%) | 🔔 above 20d high | +50.6% (#3) 🔔 top 5: long |
| **XMR** | below (−24.6%) | +13.9% to high / −37.7% to low | +53.6% (#2) 🔔 top 5: long |
| **STRK** | above (+9.3%) | +83.8% to high / −45.0% to low | −29.9% (#20) 🔔 bottom 5: short |
| **LIT** | below (−15.4%) | +18.6% to high / −35.7% to low | +24.8% (#7) |
| **AAVE** | below (−13.4%) | +2.8% to high / −26.7% to low | +26.3% (#6) |
| **PUMP** | below (−14.3%) | +3.7% to high / −32.0% to low | +31.7% (#5) 🔔 top 5: long |
| **VVV** | above (+4.2%) | +3.0% to high / −29.0% to low | +20.6% (#9) |
| **kPEPE** | below (−9.8%) | 🔔 above 20d high | +37.4% (#4) 🔔 top 5: long |
| **DOGE** | below (−14.9%) | +21.2% to high / −17.1% to low | +12.6% (#11) |
| **XPL** | below (−31.7%) | +89.2% to high / −16.7% to low | +6.3% (#16) 🔔 bottom 5: short |
| **PONS** | below (−8.0%) | +2.6% to high / −55.7% to low | +83.7% (#1) 🔔 top 5: long |
| **BNB** | below (−17.1%) | +26.4% to high / −12.1% to low | +7.0% (#14) |
| **ADA** | below (−13.9%) | +14.1% to high / −17.5% to low | +9.4% (#12) |
| **UNI** | below (−19.9%) | +10.2% to high / −25.9% to low | +21.5% (#8) |
| **TRUMP** | below (−20.1%) | +43.3% to high / −18.2% to low | +3.2% (#17) 🔔 bottom 5: short |

_Momentum trades its top/bottom 5 at the Monday rebalance; MA and breakout act at each daily run. Spot uses the same signals but only buys: a short signal just sells what it holds._

### This week's coins (chosen 2026-12-14)

HYPE · ZEC · SOL · NEAR · XRP · ENA · XMR · STRK · LIT · AAVE · PUMP · VVV · kPEPE · DOGE · XPL · PONS · BNB · ADA · UNI · TRUMP

_The 20 most-traded Hyperliquid futures over the past week, excluding BTC and ETH. Refreshed Mondays 00:00 UTC (5:00 AM PKT)._

## Alpaca paper account

Value **$49,531.17** · cash $44,303.67 · account ending YUU8  
Holding: 2 MU (−$266.12), 2.54694e+08 PEPEUSD (+$60.62)

**1** simulated spot trade(s) copied and open. Copies use the same number of coins as the simulation, with a real stop order on Alpaca.

Crypto spot bot: no coins on its watchlist yet (daily 00:15 UTC). Stock bot: stopped.

---
✅ Last run OK · [futures log](logs/futures_bot.log) · [spot log](logs/spot_bot.log) · [project log](PROJECT_LOG.md) · on the PC: `python dashboard.py`

<sub>This page is written by summary.py; edits by hand are overwritten.</sub>
