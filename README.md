# SpikeAI paper trading

_Updated **Thu 17 Dec 2026, 10:57 PKT** (Thu 00:57 ET). Refreshed after every daily run. Paper trading only: no real money._

## Strategy test: MA crossover vs breakout vs momentum

**10 days left** in the evaluation (until 2026-12-27), then the best strategy is kept.  
Each simulated account started with $10,000. Futures: 2x, long and short, $500 margin per trade. Spot: 1x, buy-only, $500 per buy, copied to Alpaca for coins it lists. Both use an 8% stop.

### Futures

| Strategy | Value | Return | Below peak | Open | Closed (won) | Fees | Funding |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$11,291.67** | +12.92% | −1.38% | 1 | 7 (3) | $6.22 | +$2.30 |
| 🟠 Breakout 20/10 | **$13,643.12** | +36.43% | −5.62% | 11 | 24 (10) | $25.88 | −$39.13 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,943.83** | −0.56% | −9.64% | 6 | 45 (12) | $41.84 | −$27.48 |

**Futures leader:** 🟠 Breakout 20/10, $2,351.45 ahead of MA crossover 20/50.

### Spot

| Strategy | Value | Return | Below peak | Held | Closed (won) | Fees | On Alpaca |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$9,915.41** | −0.85% | −0.85% | 0 | 2 (0) | $4.79 | 0 |
| 🟠 Breakout 20/10 | **$9,957.70** | −0.42% | −0.83% | 0 | 1 (0) | $2.40 | 0 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,127.69** | −8.72% | −8.72% | 2 | 27 (2) | $67.83 | 0 |

**Spot leader:** 🟠 Breakout 20/10, $42.30 ahead of MA crossover 20/50.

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
| now | $11,291.67 | $13,643.12 | $9,943.83 | $9,915.41 | $9,957.70 | $9,127.69 |

</details>

### Open positions

| Strategy | Coin | Side | Entry → now | Profit | To stop | To liquidation / Alpaca |
|---|---|---|---|--:|--:|--:|
| 🔵 MA | **NEAR** | ▼ Short | 4.0459 → 2.3054 | +$430.19 (+85.1%) | ✅ 89.5% | ✅ 151.6% |
| 🟠 Breakout | **SOL** | ▼ Short | 91.244 → 55.623 | +$390.39 (+77.7%) | ✅ 77.2% | ✅ 140.4% |
| 🟠 Breakout | **ENA** | ▼ Short | 0.1646 → 0.10816 | +$342.89 (+67.9%) | ✅ 64.4% | ✅ 118.1% |
| 🟠 Breakout | **XRP** | ▼ Short | 1.1619 → 0.74823 | +$356.03 (+71.3%) | ✅ 67.7% | ✅ 127.2% |
| 🟠 Breakout | **HYPE** | ▼ Short | 71.8649 → 65.482 | +$88.82 (+17.5%) | ✅ 18.5% | ✅ 57.6% |
| 🟠 Breakout | **UNI** | ▼ Short | 6.1326 → 3.9547 | +$355.13 (+70.9%) | ✅ 67.5% | ✅ 121.7% |
| 🟠 Breakout | **BNB** | ▼ Short | 632.05 → 434.37 | +$312.76 (+62.2%) | ✅ 57.2% | ✅ 108.2% |
| 🟠 Breakout | **AAVE** | ▼ Short | 111.00 → 90.531 | +$184.43 (+37.0%) | ✅ 32.4% | ✅ 74.9% |
| 🟠 Breakout | **XMR** | ▼ Short | 490.83 → 354.28 | +$278.21 (+55.7%) | ✅ 49.6% | ✅ 88.9% |
| 🟠 Breakout | **kPEPE** | ▼ Short | 0.003924 → 0.00383 | +$23.96 (+4.9%) | ✅ 10.7% | ✅ 45.2% |
| 🟠 Breakout | **NEAR** | ▼ Short | 2.5123 → 2.3054 | +$82.35 (+16.4%) | ✅ 17.7% | ✅ 55.8% |
| 🟠 Breakout | **ZEC** | ▼ Short | 636.17 → 659.41 | −$36.53 (−7.3%) | ⚠️ 4.2% | ✅ 37.9% |
| 🟢 Momentum | **BNB** | ▼ Short | 463.35 → 434.37 | +$62.53 (+12.5%) | ✅ 15.2% | ✅ 52.5% |
| 🟢 Momentum | **ENA** | ▲ Long | 0.10246 → 0.10816 | +$55.63 (+11.1%) | ✅ 12.8% | ✅ 50.1% |
| 🟢 Momentum | **STRK** | ▲ Long | 0.03833 → 0.03858 | +$6.52 (+1.3%) | ✅ 8.6% | ✅ 45.5% |
| 🟢 Momentum | **XPL** | ▼ Short | 0.025829 → 0.024268 | +$60.42 (+12.1%) | ✅ 14.9% | ✅ 45.2% |
| 🟢 Momentum | **SOL** | ▼ Short | 57.673 → 55.623 | +$35.55 (+7.1%) | ✅ 12.0% | ✅ 51.8% |
| 🟢 Momentum | **DOGE** | ▼ Short | 0.047647 → 0.045154 | +$52.31 (+10.5%) | ✅ 14.0% | ✅ 50.7% |
| 🟢 Momentum (spot) | **ENA** | ▲ Long | 0.1024 → 0.1082 | +$25.68 (+5.1%) | ✅ 12.9% | not on Alpaca |
| 🟢 Momentum (spot) | **STRK** | ▲ Long | 0.038416 → 0.03856 | −$0.64 (−0.1%) | ✅ 8.3% | not on Alpaca |

_Distance = how far the price can still move against the position. ✅ over 5% · ⚠️ 2–5% · 🔴 under 2%. Spot can't be liquidated; its last column shows whether the trade is copied to Alpaca._

### Recent trades

| Time (PKT) | Strategy | Coin | What | Price | Result |
|---|---|---|---|--:|--:|
| Thu 17 Dec, 01:00 | 🟠 Breakout | **LIT** | Stopped out | 2.2929 | −$81.93 |
| Thu 17 Dec, 00:00 | 🟢 Momentum | **LIT** | Stopped out | 2.2903 | −$82.65 |
| Wed 16 Dec, 13:00 | 🔵 MA (spot) | **STRK** | Stopped out | 0.041142 | −$42.30 |
| Wed 16 Dec, 12:00 | 🔵 MA | **STRK** | Stopped out | 0.041225 | −$79.83 |
| Wed 16 Dec, 00:35 | 🔵 MA | **STRK** | Opened long | 0.04481 | fee $0.45 |
| Wed 16 Dec, 00:35 | 🟠 Breakout | **ZEC** | Opened short | 636.17 | fee $0.45 |
| Wed 16 Dec, 00:35 | 🔵 MA (spot) | **STRK** | Bought | 0.04472 | fee $1.25 |
| Tue 15 Dec, 11:00 | 🟢 Momentum | **PONS** | Stopped out | 0.12865 | −$80.60 |
| Tue 15 Dec, 11:00 | 🟢 Momentum (spot) | **PONS** | Stopped out | 0.12869 | −$42.30 |
| Tue 15 Dec, 10:00 | 🟢 Momentum | **kPEPE** | Stopped out | 0.0034104 | −$76.95 |
| Tue 15 Dec, 09:00 | 🟢 Momentum (spot) | **PEPE** | Stopped out | 0.0000034298 | −$42.30 |
| Tue 15 Dec, 02:00 | 🟢 Momentum | **TRUMP** | Stopped out | 0.73786 | −$80.12 |
| Tue 15 Dec, 02:00 | 🟢 Momentum (spot) | **TRUMP** | Stopped out (Alpaca: stopped on Alpaca) | 0.7395 | −$42.30 |
| Mon 14 Dec, 19:14 | 🟠 Breakout | **WLFI** | Closed | 0.006821 | +$545.54 |
| Mon 14 Dec, 19:14 | 🟢 Momentum | **ENA** | Opened long | 0.10246 | fee $0.45 |

### Signal board (daily candle of 2026-12-16)

What each strategy sees per coin. 🔔 = the condition for a trade is met.

| Coin | MA: 20d vs 50d | Breakout: vs 20-day range | Momentum: 14d return |
|---|---|---|---|
| **HYPE** | below (−9.4%) | +13.5% to high / −14.1% to low | −1.0% (#6) |
| **ZEC** | below (−17.3%) | +50.9% to high / −8.8% to low | −15.3% (#12) |
| **SOL** | below (−15.9%) | +37.0% to high / −4.1% to low | −23.1% (#17) 🔔 bottom 5: short |
| **NEAR** | below (−13.3%) | +57.7% to high / −1.3% to low | −28.1% (#19) 🔔 bottom 5: short |
| **XRP** | below (−15.7%) | +34.6% to high / −11.8% to low | −20.8% (#15) |
| **ENA** | below (−20.4%) | +11.0% to high / −24.0% to low | −2.4% (#7) |
| **XMR** | below (−25.2%) | +54.3% to high / −30.9% to low | −11.7% (#9) |
| **STRK** | above (+4.0%) | +109.8% to high / −37.2% to low | +56.3% (#1) 🔔 top 5: long |
| **LIT** | below (−14.9%) | +34.0% to high / −27.4% to low | −14.4% (#11) |
| **AAVE** | below (−15.3%) | +14.9% to high / −18.0% to low | −8.5% (#8) |
| **PUMP** | below (−17.5%) | +24.2% to high / −18.5% to low | −14.3% (#10) |
| **VVV** | above (+4.2%) | +23.9% to high / −17.9% to low | +6.3% (#4) 🔔 top 5: long |
| **kPEPE** | below (−12.8%) | +6.3% to high / −30.9% to low | +8.7% (#3) 🔔 top 5: long |
| **DOGE** | below (−15.0%) | +38.0% to high / −5.6% to low | −23.7% (#18) 🔔 bottom 5: short |
| **XPL** | below (−29.5%) | +113.6% to high / −6.0% to low | −48.9% (#20) 🔔 bottom 5: short |
| **PONS** | below (−16.0%) | +11.8% to high / −51.7% to low | +16.9% (#2) 🔔 top 5: long |
| **BNB** | below (−16.6%) | +33.5% to high / −7.2% to low | −23.0% (#16) 🔔 bottom 5: short |
| **ADA** | below (−14.6%) | +27.6% to high / −8.5% to low | −16.1% (#13) |
| **UNI** | below (−21.1%) | +30.5% to high / −12.3% to low | −18.7% (#14) |
| **TRUMP** | below (−24.0%) | +40.6% to high / −19.7% to low | +1.7% (#5) 🔔 top 5: long |

_Momentum trades its top/bottom 5 at the Monday rebalance; MA and breakout act at each daily run. Spot uses the same signals but only buys: a short signal just sells what it holds._

### This week's coins (chosen 2026-12-14)

HYPE · ZEC · SOL · NEAR · XRP · ENA · XMR · STRK · LIT · AAVE · PUMP · VVV · kPEPE · DOGE · XPL · PONS · BNB · ADA · UNI · TRUMP

_The 20 most-traded Hyperliquid futures over the past week, excluding BTC and ETH. Refreshed Mondays 00:00 UTC (5:00 AM PKT)._

## Alpaca paper account

Value **$49,490.65** · cash $44,804.66 · account ending YUU8  
Holding: 2 MU (−$248.46), 1.33785e+08 PEPEUSD (+$1.34)

**0** simulated spot trade(s) copied and open. Copies use the same number of coins as the simulation, with a real stop order on Alpaca.

Crypto spot bot: no coins on its watchlist yet (daily 00:15 UTC). Stock bot: stopped.

---
✅ Last run OK · [futures log](logs/futures_bot.log) · [spot log](logs/spot_bot.log) · [project log](PROJECT_LOG.md) · on the PC: `python dashboard.py`

<sub>This page is written by summary.py; edits by hand are overwritten.</sub>
