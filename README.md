# SpikeAI paper trading

_Updated **Mon 21 Dec 2026, 10:46 PKT** (Mon 00:46 ET). Refreshed after every daily run. Paper trading only: no real money._

## Strategy test: MA crossover vs breakout vs momentum

**6 days left** in the evaluation (until 2026-12-27), then the best strategy is kept.  
Each simulated account started with $10,000. Futures: 2x, long and short, $500 margin per trade. Spot: 1x, buy-only, $500 per buy, copied to Alpaca for coins it lists. Both use an 8% stop.

### Futures

| Strategy | Value | Return | Below peak | Open | Closed (won) | Fees | Funding |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$11,290.84** | +12.91% | −1.39% | 1 | 7 (3) | $6.22 | +$2.93 |
| 🟠 Breakout 20/10 | **$13,334.34** | +33.34% | −7.76% | 8 | 30 (14) | $29.57 | −$36.33 |
| 🟢 Momentum 14d, 5 long/5 short | **$10,361.82** | +3.62% | −5.84% | 10 | 48 (14) | $46.49 | −$20.39 |

**Futures leader:** 🟠 Breakout 20/10, $2,043.50 ahead of MA crossover 20/50.

### Spot

| Strategy | Value | Return | Below peak | Held | Closed (won) | Fees | On Alpaca |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$9,915.41** | −0.85% | −0.85% | 0 | 2 (0) | $4.79 | 0 |
| 🟠 Breakout 20/10 | **$10,022.66** | +0.23% | −0.18% | 3 | 1 (0) | $6.15 | 1 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,388.52** | −6.11% | −6.11% | 5 | 28 (3) | $74.55 | 1 |

**Spot leader:** 🟠 Breakout 20/10, $107.25 ahead of MA crossover 20/50.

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
| now | $11,290.84 | $13,334.34 | $10,361.82 | $9,915.41 | $10,022.66 | $9,388.52 |

</details>

### Open positions

| Strategy | Coin | Side | Entry → now | Profit | To stop | To liquidation / Alpaca |
|---|---|---|---|--:|--:|--:|
| 🔵 MA | **NEAR** | ▼ Short | 4.0459 → 2.3113 | +$428.73 (+84.7%) | ✅ 89.1% | ✅ 151.1% |
| 🟠 Breakout | **SOL** | ▼ Short | 91.244 → 59.068 | +$352.64 (+70.1%) | ✅ 66.8% | ✅ 126.5% |
| 🟠 Breakout | **XRP** | ▼ Short | 1.1619 → 0.76696 | +$339.91 (+68.0%) | ✅ 63.6% | ✅ 121.7% |
| 🟠 Breakout | **HYPE** | ▼ Short | 71.8649 → 67.063 | +$66.82 (+13.1%) | ✅ 15.7% | ✅ 54.0% |
| 🟠 Breakout | **BNB** | ▼ Short | 632.05 → 444.40 | +$296.90 (+59.0%) | ✅ 53.6% | ✅ 103.6% |
| 🟠 Breakout | **NEAR** | ▼ Short | 2.5123 → 2.3113 | +$80.00 (+15.9%) | ✅ 17.4% | ✅ 55.5% |
| 🟠 Breakout | **ENA** | ▲ Long | 0.11661 → 0.12621 | +$82.30 (+16.5%) | ✅ 15.0% | ✅ 51.3% |
| 🟠 Breakout | **VVV** | ▲ Long | 28.439 → 30.884 | +$85.97 (+17.2%) | ✅ 15.3% | ✅ 44.7% |
| 🟠 Breakout | **kPEPE** | ▲ Long | 0.004132 → 0.004002 | −$31.46 (−6.3%) | ✅ 5.0% | ✅ 45.6% |
| 🟢 Momentum | **BNB** | ▼ Short | 463.35 → 444.40 | +$40.89 (+8.1%) | ✅ 12.6% | ✅ 49.1% |
| 🟢 Momentum | **ENA** | ▲ Long | 0.10246 → 0.12621 | +$231.80 (+46.5%) | ✅ 25.3% | ✅ 57.1% |
| 🟢 Momentum | **SOL** | ▼ Short | 57.673 → 59.068 | −$24.19 (−4.8%) | ✅ 5.4% | ✅ 43.0% |
| 🟢 Momentum | **LTC** | ▲ Long | 42.8619 → 42.843 | −$0.44 (−0.1%) | ✅ 8.0% | ✅ 47.3% |
| 🟢 Momentum | **XMR** | ▲ Long | 372.60 → 372.33 | −$0.72 (−0.1%) | ✅ 7.9% | ✅ 44.4% |
| 🟢 Momentum | **VVV** | ▲ Long | 30.8993 → 30.884 | −$0.49 (−0.1%) | ✅ 8.0% | ✅ 40.0% |
| 🟢 Momentum | **INIT** | ▲ Long | 0.31429 → 0.31451 | +$0.69 (+0.1%) | ✅ 8.1% | ✅ 40.0% |
| 🟢 Momentum | **NEAR** | ▼ Short | 2.3116 → 2.3113 | +$0.12 (+0.0%) | ✅ 8.0% | ✅ 42.9% |
| 🟢 Momentum | **ZEC** | ▼ Short | 654.16 → 654.17 | −$0.02 (−0.0%) | ✅ 8.0% | ✅ 42.9% |
| 🟢 Momentum | **STRK** | ▼ Short | 0.053225 → 0.0531 | +$2.34 (+0.5%) | ✅ 8.3% | ✅ 36.7% |
| 🟠 Breakout (spot) | **ENA** | ▲ Long | 0.1165 → 0.1262 | +$38.93 (+7.8%) | ✅ 15.1% | not on Alpaca |
| 🟠 Breakout (spot) | **VVV** | ▲ Long | 28.398 → 30.813 | +$39.81 (+8.0%) | ✅ 15.2% | not on Alpaca |
| 🟠 Breakout (spot) | **PEPE** | ▲ Long | 0.000004125 → 0.000003999 | −$17.69 (−3.5%) | ✅ 5.1% | ✅ copied |
| 🟢 Momentum (spot) | **ENA** | ▲ Long | 0.1024 → 0.1262 | +$113.13 (+22.6%) | ✅ 25.4% | not on Alpaca |
| 🟢 Momentum (spot) | **LTC** | ▲ Long | 42.84 → 42.84 | −$2.50 (−0.5%) | ✅ 8.0% | ✅ copied |
| 🟢 Momentum (spot) | **XMR** | ▲ Long | 372.23 → 372.24 | −$2.49 (−0.5%) | ✅ 8.0% | not on Alpaca |
| 🟢 Momentum (spot) | **VVV** | ▲ Long | 30.864 → 30.813 | −$3.32 (−0.7%) | ✅ 7.8% | not on Alpaca |
| 🟢 Momentum (spot) | **INIT** | ▲ Long | 0.31316 → 0.3088 | −$9.42 (−1.9%) | ✅ 6.7% | not on Alpaca |

_Distance = how far the price can still move against the position. ✅ over 5% · ⚠️ 2–5% · 🔴 under 2%. Spot can't be liquidated; its last column shows whether the trade is copied to Alpaca._

### Recent trades

| Time (PKT) | Strategy | Coin | What | Price | Result |
|---|---|---|---|--:|--:|
| Mon 21 Dec, 10:46 | 🟢 Momentum | **XPL** | Closed | 0.024256 | +$61.94 |
| Mon 21 Dec, 10:46 | 🟢 Momentum | **STRK** | Closed | 0.05324 | +$399.02 |
| Mon 21 Dec, 10:46 | 🟢 Momentum | **DOGE** | Closed | 0.048187 | −$10.78 |
| Mon 21 Dec, 10:46 | 🟢 Momentum | **LTC** | Opened long | 42.8619 | fee $0.45 |
| Mon 21 Dec, 10:46 | 🟢 Momentum | **XMR** | Opened long | 372.60 | fee $0.45 |
| Mon 21 Dec, 10:46 | 🟢 Momentum | **VVV** | Opened long | 30.8993 | fee $0.45 |
| Mon 21 Dec, 10:46 | 🟢 Momentum | **INIT** | Opened long | 0.31429 | fee $0.45 |
| Mon 21 Dec, 10:46 | 🟢 Momentum | **NEAR** | Opened short | 2.3116 | fee $0.45 |
| Mon 21 Dec, 10:46 | 🟢 Momentum | **ZEC** | Opened short | 654.16 | fee $0.45 |
| Mon 21 Dec, 10:46 | 🟢 Momentum | **STRK** | Opened short | 0.053225 | fee $0.45 |
| Mon 21 Dec, 10:46 | 🟢 Momentum (spot) | **STRK** | Sold | 0.053013 | +$186.53 |
| Mon 21 Dec, 10:46 | 🟢 Momentum (spot) | **LTC** | Bought | 42.84 | fee $1.25 |
| Mon 21 Dec, 10:46 | 🟢 Momentum (spot) | **XMR** | Bought | 372.23 | fee $1.25 |
| Mon 21 Dec, 10:46 | 🟢 Momentum (spot) | **VVV** | Bought | 30.864 | fee $1.25 |
| Mon 21 Dec, 10:46 | 🟢 Momentum (spot) | **INIT** | Bought | 0.31316 | fee $1.25 |

### Signal board (daily candle of 2026-12-20)

What each strategy sees per coin. 🔔 = the condition for a trade is met.

| Coin | MA: 20d vs 50d | Breakout: vs 20-day range | Momentum: 14d return |
|---|---|---|---|
| **HYPE** | below (−6.9%) | +7.3% to high / −18.8% to low | +7.7% (#13) |
| **SOL** | below (−15.9%) | +24.8% to high / −12.6% to low | −2.8% (#17) 🔔 bottom 5: short |
| **ZEC** | below (−14.9%) | +47.4% to high / −11.1% to low | −18.4% (#19) 🔔 bottom 5: short |
| **XRP** | below (−15.7%) | +23.8% to high / −16.8% to low | +1.1% (#14) |
| **NEAR** | below (−13.1%) | +53.6% to high / −8.6% to low | −19.5% (#20) 🔔 bottom 5: short |
| **ENA** | below (−13.1%) | +11.0% to high / −38.0% to low | +36.4% (#2) 🔔 top 5: long |
| **XMR** | below (−24.1%) | +11.5% to high / −37.3% to low | +26.5% (#4) 🔔 top 5: long |
| **DOGE** | below (−15.0%) | +24.4% to high / −14.9% to low | −0.4% (#15) |
| **VVV** | above (+4.9%) | 🔔 above 20d high | +32.8% (#3) 🔔 top 5: long |
| **LIT** | below (−15.7%) | +24.8% to high / −32.3% to low | +20.4% (#6) |
| **STRK** | above (+11.9%) | +51.5% to high / −54.6% to low | −7.5% (#18) 🔔 bottom 5: short |
| **PUMP** | below (−13.5%) | +7.3% to high / −29.6% to low | +18.4% (#8) |
| **WLD** | below (−16.9%) | +12.1% to high / −30.4% to low | +18.5% (#7) |
| **INIT** | above (+21.3%) | +13.6% to high / −72.4% to low | +188.6% (#1) 🔔 top 5: long |
| **TAO** | below (−14.9%) | +11.2% to high / −22.7% to low | +9.1% (#12) |
| **LTC** | below (−11.3%) | +2.4% to high / −28.1% to low | +24.8% (#5) 🔔 top 5: long |
| **kPEPE** | below (−8.8%) | +6.9% to high / −37.5% to low | +14.5% (#9) |
| **BNB** | below (−17.2%) | +27.2% to high / −11.5% to low | −1.5% (#16) 🔔 bottom 5: short |
| **AAVE** | below (−12.8%) | +5.9% to high / −25.1% to low | +10.7% (#10) |
| **FARTCOIN** | below (−24.2%) | +31.6% to high / −25.7% to low | +9.5% (#11) |

_Momentum trades its top/bottom 5 at the Monday rebalance; MA and breakout act at each daily run. Spot uses the same signals but only buys: a short signal just sells what it holds._

### This week's coins (chosen 2026-12-21)

HYPE · SOL · ZEC · XRP · NEAR · ENA · XMR · DOGE · VVV · LIT · STRK · PUMP · WLD · INIT · TAO · LTC · kPEPE · BNB · AAVE · FARTCOIN

_The 20 most-traded Hyperliquid futures over the past week, excluding BTC and ETH. Refreshed Mondays 00:00 UTC (5:00 AM PKT)._

## Alpaca paper account

Value **$49,541.38** · cash $43,803.09 · account ending YUU8  
Holding: 11.6422 LTCUSD (−$4.35), 2 MU (−$250.30), 2.54694e+08 PEPEUSD (+$60.62)

**2** simulated spot trade(s) copied and open. Copies use the same number of coins as the simulation, with a real stop order on Alpaca.

Crypto spot bot: no coins on its watchlist yet (daily 00:15 UTC). Stock bot: stopped.

---
✅ Last run OK · [futures log](logs/futures_bot.log) · [spot log](logs/spot_bot.log) · [project log](PROJECT_LOG.md) · on the PC: `python dashboard.py`

<sub>This page is written by summary.py; edits by hand are overwritten.</sub>
