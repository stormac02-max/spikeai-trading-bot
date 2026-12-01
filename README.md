# SpikeAI paper trading

_Updated **Tue 01 Dec 2026, 21:10 PKT** (Tue 11:10 ET). Refreshed after every daily run. Paper trading only: no real money._

## Strategy test: MA crossover vs breakout vs momentum

**26 days left** in the evaluation (until 2026-12-27), then the best strategy is kept.  
Each simulated account started with $10,000. Futures: 2x, long and short, $500 margin per trade. Spot: 1x, buy-only, $500 per buy, copied to Alpaca for coins it lists. Both use an 8% stop.

### Futures

| Strategy | Value | Return | Below peak | Open | Closed (won) | Fees | Funding |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$10,945.52** | +9.46% | −4.40% | 2 | 4 (2) | $4.29 | −$0.35 |
| 🟠 Breakout 20/10 | **$12,208.49** | +22.08% | −11.13% | 14 | 15 (4) | $19.69 | +$0.34 |
| 🟢 Momentum 14d, 5 long/5 short | **$10,687.56** | +6.88% | −2.88% | 8 | 25 (9) | $25.15 | −$21.10 |

**Futures leader:** 🟠 Breakout 20/10, $1,262.97 ahead of MA crossover 20/50.

### Spot

| Strategy | Value | Return | Below peak | Held | Closed (won) | Fees | On Alpaca |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$10,000.00** | 0.00% | at peak | 0 | 0 | $0.00 | 0 |
| 🟠 Breakout 20/10 | **$10,003.97** | +0.04% | −0.37% | 1 | 0 | $1.25 | 0 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,643.71** | −3.56% | −3.56% | 5 | 15 (1) | $42.42 | 2 |

**Spot leader:** 🟠 Breakout 20/10, $3.97 ahead of MA crossover 20/50.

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
| now | $10,945.52 | $12,208.49 | $10,687.56 | $10,000.00 | $10,003.97 | $9,643.71 |

</details>

### Open positions

| Strategy | Coin | Side | Entry → now | Profit | To stop | To liquidation / Alpaca |
|---|---|---|---|--:|--:|--:|
| 🔵 MA | **NEAR** | ▼ Short | 4.0459 → 3.2566 | +$195.09 (+38.7%) | ✅ 34.2% | ✅ 77.9% |
| 🔵 MA | **ZRO** | ▼ Short | 1.6048 → 1.1431 | +$287.71 (+57.0%) | ✅ 51.6% | ✅ 92.0% |
| 🟠 Breakout | **SOL** | ▼ Short | 91.244 → 73.488 | +$194.60 (+38.8%) | ✅ 34.1% | ✅ 81.8% |
| 🟠 Breakout | **NEAR** | ▼ Short | 3.6822 → 3.2566 | +$115.58 (+22.9%) | ✅ 22.1% | ✅ 62.0% |
| 🟠 Breakout | **ENA** | ▼ Short | 0.1646 → 0.10965 | +$333.84 (+66.3%) | ✅ 62.1% | ✅ 114.9% |
| 🟠 Breakout | **XRP** | ▼ Short | 1.1619 → 0.9581 | +$175.40 (+35.0%) | ✅ 31.0% | ✅ 77.5% |
| 🟠 Breakout | **PUMP** | ▼ Short | 0.003674 → 0.002952 | +$196.52 (+39.1%) | ✅ 34.4% | ✅ 78.2% |
| 🟠 Breakout | **HYPE** | ▼ Short | 71.8649 → 69.6157 | +$31.30 (+6.2%) | ✅ 11.5% | ✅ 47.9% |
| 🟠 Breakout | **ZEC** | ▼ Short | 1,003.70 → 849.43 | +$153.70 (+30.5%) | ✅ 27.6% | ✅ 69.3% |
| 🟠 Breakout | **UNI** | ▼ Short | 6.1326 → 4.9613 | +$191.00 (+38.2%) | ✅ 33.5% | ✅ 76.6% |
| 🟠 Breakout | **BNB** | ▼ Short | 632.05 → 562.70 | +$109.73 (+21.9%) | ✅ 21.3% | ✅ 60.6% |
| 🟠 Breakout | **AAVE** | ▼ Short | 111.00 → 98.042 | +$116.76 (+23.3%) | ✅ 22.3% | ✅ 61.8% |
| 🟠 Breakout | **XMR** | ▼ Short | 490.83 → 382.44 | +$220.83 (+44.3%) | ✅ 38.6% | ✅ 74.8% |
| 🟠 Breakout | **kPEPE** | ▼ Short | 0.003924 → 0.003554 | +$94.29 (+18.9%) | ✅ 19.2% | ✅ 57.5% |
| 🟠 Breakout | **ZRO** | ▼ Short | 1.4562 → 1.1431 | +$215.01 (+42.7%) | ✅ 37.6% | ✅ 74.1% |
| 🟠 Breakout | **WLFI** | ▼ Short | 0.01626 → 0.016234 | +$1.61 (+0.3%) | ✅ 8.2% | ✅ 36.6% |
| 🟢 Momentum | **ENA** | ▼ Short | 0.14951 → 0.10965 | +$266.61 (+53.0%) | ✅ 47.3% | ✅ 95.2% |
| 🟢 Momentum | **VVV** | ▲ Long | 20.0544 → 25.147 | +$253.94 (+51.5%) | ✅ 26.6% | ✅ 51.5% |
| 🟢 Momentum | **XRP** | ▲ Long | 0.94163 → 0.9581 | +$17.49 (+3.5%) | ✅ 9.6% | ✅ 49.6% |
| 🟢 Momentum | **HYPE** | ▲ Long | 66.4242 → 69.6157 | +$48.05 (+9.6%) | ✅ 12.2% | ✅ 49.8% |
| 🟢 Momentum | **SOL** | ▲ Long | 71.488 → 73.488 | +$27.98 (+5.6%) | ✅ 10.5% | ✅ 50.1% |
| 🟢 Momentum | **LIT** | ▲ Long | 2.8193 → 2.9654 | +$51.81 (+10.4%) | ✅ 12.5% | ✅ 47.2% |
| 🟢 Momentum | **MON** | ▼ Short | 0.0091084 → 0.009397 | −$31.68 (−6.3%) | ⚠️ 4.7% | ✅ 32.2% |
| 🟢 Momentum | **ZRO** | ▼ Short | 1.1263 → 1.1431 | −$14.91 (−3.0%) | ✅ 6.4% | ✅ 34.4% |
| 🟠 Breakout (spot) | **VVV** | ▲ Long | 24.9223 → 25.183 | +$2.71 (+0.5%) | ✅ 9.0% | not on Alpaca |
| 🟢 Momentum (spot) | **VVV** | ▲ Long | 20.0503 → 25.183 | +$124.86 (+25.0%) | ✅ 26.8% | not on Alpaca |
| 🟢 Momentum (spot) | **XRP** | ▲ Long | 0.9366 → 0.95721 | +$8.45 (+1.7%) | ✅ 10.0% | ✅ copied |
| 🟢 Momentum (spot) | **HYPE** | ▲ Long | 66.47 → 69.57 | +$20.71 (+4.1%) | ✅ 12.1% | 🔴 copy failed |
| 🟢 Momentum (spot) | **SOL** | ▲ Long | 71.48 → 73.45 | +$11.21 (+2.2%) | ✅ 10.5% | ✅ copied |
| 🟢 Momentum (spot) | **LIT** | ▲ Long | 0.083384 → 0.0871 | +$19.68 (+3.9%) | ✅ 11.9% | not on Alpaca |

_Distance = how far the price can still move against the position. ✅ over 5% · ⚠️ 2–5% · 🔴 under 2%. Spot can't be liquidated; its last column shows whether the trade is copied to Alpaca._

### Recent trades

| Time (PKT) | Strategy | Coin | What | Price | Result |
|---|---|---|---|--:|--:|
| Tue 01 Dec, 21:10 | 🟠 Breakout | **WLFI** | Opened short | 0.01626 | fee $0.45 |
| Tue 01 Dec, 07:00 | 🟠 Breakout | **WLFI** | Stopped out | 0.014933 | −$89.06 |
| Tue 01 Dec, 07:00 | 🟢 Momentum | **WLFI** | Stopped out | 0.014932 | −$89.06 |
| Tue 01 Dec, 02:00 | 🟠 Breakout | **VVV** | Stopped out | 22.9936 | −$82.43 |
| Mon 30 Nov, 22:00 | 🟠 Breakout | **TRUMP** | Stopped out | 0.76286 | −$81.08 |
| Mon 30 Nov, 22:00 | 🟢 Momentum | **TRUMP** | Stopped out | 0.76273 | −$81.08 |
| Mon 30 Nov, 13:31 | 🟢 Momentum (spot) | **SOL** | Bought | 71.48 | fee $1.25 |
| Mon 30 Nov, 13:31 | 🟢 Momentum (spot) | **LIT** | Bought | 0.083384 | fee $1.25 |
| Mon 30 Nov, 13:30 | 🔵 MA | **WLD** | Closed | 0.24231 | +$360.80 |
| Mon 30 Nov, 13:30 | 🟠 Breakout | **WLD** | Closed | 0.24231 | +$285.83 |
| Mon 30 Nov, 13:30 | 🟠 Breakout | **SUI** | Closed | 0.65494 | +$199.13 |
| Mon 30 Nov, 13:30 | 🟠 Breakout | **WLFI** | Opened short | 0.013827 | fee $0.45 |
| Mon 30 Nov, 13:30 | 🟠 Breakout | **TRUMP** | Opened short | 0.70636 | fee $0.45 |
| Mon 30 Nov, 13:30 | 🟢 Momentum | **WLD** | Closed | 0.24231 | +$360.80 |
| Mon 30 Nov, 13:30 | 🟢 Momentum | **PUMP** | Closed | 0.002655 | +$76.74 |

### Signal board (daily candle of 2026-11-30)

What each strategy sees per coin. 🔔 = the condition for a trade is met.

| Coin | MA: 20d vs 50d | Breakout: vs 20-day range | Momentum: 14d return |
|---|---|---|---|
| **HYPE** | below (−11.8%) | +10.6% to high / −18.1% to low | −2.4% (#7) |
| **ZEC** | below (−21.6%) | +41.9% to high / −21.4% to low | −6.6% (#12) |
| **SOL** | below (−17.4%) | +19.6% to high / −10.6% to low | +1.4% (#2) 🔔 top 5: long |
| **XMR** | below (−11.8%) | +51.2% to high / −0.1% to low | −20.3% (#16) 🔔 bottom 5: short |
| **NEAR** | below (−20.3%) | +21.5% to high / −18.9% to low | −0.5% (#4) 🔔 top 5: long |
| **XRP** | below (−16.4%) | +17.3% to high / −8.7% to low | −1.3% (#6) |
| **VVV** | below (−0.4%) | +25.5% to high / −31.6% to low | +20.3% (#1) 🔔 top 5: long |
| **PUMP** | below (−24.8%) | +31.4% to high / −22.2% to low | −1.0% (#5) 🔔 top 5: long |
| **WLFI** | below (−15.6%) | 🔔 below 20d low | −71.6% (#20) 🔔 bottom 5: short |
| **LIT** | below (−9.3%) | +22.6% to high / −25.1% to low | −2.8% (#8) |
| **TRUMP** | below (−31.1%) | +56.4% to high / −7.9% to low | −21.2% (#17) 🔔 bottom 5: short |
| **ENA** | below (−29.3%) | +52.5% to high / −13.7% to low | −9.4% (#14) |
| **UNI** | below (−20.0%) | +48.3% to high / −13.4% to low | −6.5% (#11) |
| **kPEPE** | below (−12.0%) | +56.3% to high / −11.9% to low | −7.8% (#13) |
| **AAVE** | below (−18.1%) | +38.4% to high / −7.0% to low | −11.8% (#15) |
| **ZRO** | below (−19.5%) | +44.5% to high / −17.4% to low | −22.5% (#18) 🔔 bottom 5: short |
| **MON** | below (−25.2%) | +93.9% to high / −1.5% to low | −39.1% (#19) 🔔 bottom 5: short |
| **BNB** | below (−12.7%) | +24.9% to high / −9.3% to low | −6.2% (#10) |
| **ADA** | below (−17.2%) | +22.8% to high / −9.5% to low | −3.8% (#9) |
| **DOGE** | below (−15.9%) | +18.6% to high / −14.4% to low | +0.6% (#3) 🔔 top 5: long |

_Momentum trades its top/bottom 5 at the Monday rebalance; MA and breakout act at each daily run. Spot uses the same signals but only buys: a short signal just sells what it holds._

### This week's coins (chosen 2026-11-30)

HYPE · ZEC · SOL · XMR · NEAR · XRP · VVV · PUMP · WLFI · LIT · TRUMP · ENA · UNI · kPEPE · AAVE · ZRO · MON · BNB · ADA · DOGE

_The 20 most-traded Hyperliquid futures over the past week, excluding BTC and ETH. Refreshed Mondays 00:00 UTC (5:00 AM PKT)._

## Alpaca paper account

Value **$49,434.89** · cash $44,943.83 · account ending YUU8  
Holding: 2 MU (−$453.27), 7e-09 PEPEUSD ($0.00), 6.97748 SOLUSD (+$13.53), 532.511 XRPUSD (+$9.82)

**2** simulated spot trade(s) copied and open · 🔴 1 copy error(s): see the spot log. Copies use the same number of coins as the simulation, with a real stop order on Alpaca.

Crypto spot bot: no coins on its watchlist yet (daily 00:15 UTC). Stock bot: stopped.

---
✅ Last run OK · [futures log](logs/futures_bot.log) · [spot log](logs/spot_bot.log) · [project log](PROJECT_LOG.md) · on the PC: `python dashboard.py`

<sub>This page is written by summary.py; edits by hand are overwritten.</sub>
