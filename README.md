# SpikeAI paper trading

_Updated **Thu 03 Dec 2026, 02:38 PKT** (Wed 16:38 ET). Refreshed after every daily run. Paper trading only: no real money._

## Strategy test: MA crossover vs breakout vs momentum

**25 days left** in the evaluation (until 2026-12-27), then the best strategy is kept.  
Each simulated account started with $10,000. Futures: 2x, long and short, $500 margin per trade. Spot: 1x, buy-only, $500 per buy, copied to Alpaca for coins it lists. Both use an 8% stop.

### Futures

| Strategy | Value | Return | Below peak | Open | Closed (won) | Fees | Funding |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$10,992.65** | +9.93% | −3.99% | 3 | 4 (2) | $4.74 | −$0.03 |
| 🟠 Breakout 20/10 | **$12,722.33** | +27.22% | −7.39% | 13 | 16 (5) | $20.05 | −$4.72 |
| 🟢 Momentum 14d, 5 long/5 short | **$10,481.02** | +4.81% | −4.75% | 7 | 26 (9) | $25.64 | −$21.70 |

**Futures leader:** 🟠 Breakout 20/10, $1,729.68 ahead of MA crossover 20/50.

### Spot

| Strategy | Value | Return | Below peak | Held | Closed (won) | Fees | On Alpaca |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$9,998.51** | −0.01% | −0.01% | 1 | 0 | $1.25 | 0 |
| 🟠 Breakout 20/10 | **$9,967.95** | −0.32% | −0.73% | 1 | 0 | $1.25 | 0 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,494.10** | −5.06% | −5.06% | 5 | 15 (1) | $42.42 | 2 |

**Spot leader:** 🔵 MA crossover 20/50, $30.56 ahead of Breakout 20/10.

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
| now | $10,992.65 | $12,722.33 | $10,481.02 | $9,998.51 | $9,967.95 | $9,494.10 |

</details>

### Open positions

| Strategy | Coin | Side | Entry → now | Profit | To stop | To liquidation / Alpaca |
|---|---|---|---|--:|--:|--:|
| 🔵 MA | **NEAR** | ▼ Short | 4.0459 → 3.2932 | +$186.04 (+36.9%) | ✅ 32.7% | ✅ 76.0% |
| 🔵 MA | **ZRO** | ▼ Short | 1.6048 → 1.0527 | +$344.02 (+68.2%) | ✅ 64.6% | ✅ 108.5% |
| 🔵 MA | **VVV** | ▲ Long | 23.4153 → 23.415 | −$0.01 (−0.0%) | ✅ 8.0% | ✅ 40.0% |
| 🟠 Breakout | **SOL** | ▼ Short | 91.244 → 71.748 | +$213.67 (+42.6%) | ✅ 37.3% | ✅ 86.3% |
| 🟠 Breakout | **NEAR** | ▼ Short | 3.6822 → 3.2932 | +$105.64 (+21.0%) | ✅ 20.8% | ✅ 60.2% |
| 🟠 Breakout | **ENA** | ▼ Short | 0.1646 → 0.10568 | +$357.95 (+71.1%) | ✅ 68.2% | ✅ 123.0% |
| 🟠 Breakout | **XRP** | ▼ Short | 1.1619 → 0.93373 | +$196.38 (+39.2%) | ✅ 34.4% | ✅ 82.2% |
| 🟠 Breakout | **HYPE** | ▼ Short | 71.8649 → 65.54 | +$88.01 (+17.4%) | ✅ 18.4% | ✅ 57.1% |
| 🟠 Breakout | **ZEC** | ▼ Short | 1,003.70 → 779.94 | +$222.94 (+44.2%) | ✅ 39.0% | ✅ 84.4% |
| 🟠 Breakout | **UNI** | ▼ Short | 6.1326 → 4.8199 | +$214.05 (+42.8%) | ✅ 37.4% | ✅ 81.8% |
| 🟠 Breakout | **BNB** | ▼ Short | 632.05 → 561.77 | +$111.20 (+22.2%) | ✅ 21.5% | ✅ 60.9% |
| 🟠 Breakout | **AAVE** | ▼ Short | 111.00 → 95.94 | +$135.70 (+27.1%) | ✅ 25.0% | ✅ 65.4% |
| 🟠 Breakout | **XMR** | ▼ Short | 490.83 → 392.73 | +$199.87 (+40.2%) | ✅ 35.0% | ✅ 70.2% |
| 🟠 Breakout | **kPEPE** | ▼ Short | 0.003924 → 0.003395 | +$134.81 (+27.1%) | ✅ 24.8% | ✅ 64.8% |
| 🟠 Breakout | **ZRO** | ▼ Short | 1.4562 → 1.0527 | +$277.07 (+55.0%) | ✅ 49.4% | ✅ 89.1% |
| 🟠 Breakout | **WLFI** | ▼ Short | 0.01626 → 0.013093 | +$194.78 (+39.4%) | ✅ 34.1% | ✅ 68.7% |
| 🟢 Momentum | **ENA** | ▼ Short | 0.14951 → 0.10568 | +$293.17 (+58.3%) | ✅ 52.8% | ✅ 102.5% |
| 🟢 Momentum | **VVV** | ▲ Long | 20.0544 → 23.415 | +$167.57 (+34.0%) | ✅ 21.2% | ✅ 47.9% |
| 🟢 Momentum | **XRP** | ▲ Long | 0.94163 → 0.93373 | −$8.39 (−1.7%) | ✅ 7.2% | ✅ 48.2% |
| 🟢 Momentum | **HYPE** | ▲ Long | 66.4242 → 65.54 | −$13.31 (−2.7%) | ✅ 6.8% | ✅ 46.6% |
| 🟢 Momentum | **SOL** | ▲ Long | 71.488 → 71.748 | +$3.64 (+0.7%) | ✅ 8.3% | ✅ 48.9% |
| 🟢 Momentum | **LIT** | ▲ Long | 2.8193 → 2.7794 | −$14.16 (−2.8%) | ✅ 6.7% | ✅ 43.6% |
| 🟢 Momentum | **ZRO** | ▼ Short | 1.1263 → 1.0527 | +$65.33 (+13.1%) | ✅ 15.5% | ✅ 46.0% |
| 🔵 MA (spot) | **VVV** | ▲ Long | 23.3945 → 23.383 | −$2.74 (−0.5%) | ✅ 8.0% | not on Alpaca |
| 🟠 Breakout (spot) | **VVV** | ▲ Long | 24.9223 → 23.383 | −$33.22 (−6.6%) | 🔴 1.9% | not on Alpaca |
| 🟢 Momentum (spot) | **VVV** | ▲ Long | 20.0503 → 23.383 | +$80.20 (+16.0%) | ✅ 21.1% | not on Alpaca |
| 🟢 Momentum (spot) | **XRP** | ▲ Long | 0.9366 → 0.93285 | −$4.49 (−0.9%) | ✅ 7.6% | ✅ copied |
| 🟢 Momentum (spot) | **HYPE** | ▲ Long | 66.47 → 65.51 | −$9.68 (−1.9%) | ✅ 6.7% | 🔴 copy failed |
| 🟢 Momentum (spot) | **SOL** | ▲ Long | 71.48 → 71.68 | −$1.10 (−0.2%) | ✅ 8.3% | ✅ copied |
| 🟢 Momentum (spot) | **LIT** | ▲ Long | 0.083384 → 0.0789 | −$29.25 (−5.8%) | ⚠️ 2.8% | not on Alpaca |

_Distance = how far the price can still move against the position. ✅ over 5% · ⚠️ 2–5% · 🔴 under 2%. Spot can't be liquidated; its last column shows whether the trade is copied to Alpaca._

### Recent trades

| Time (PKT) | Strategy | Coin | What | Price | Result |
|---|---|---|---|--:|--:|
| Thu 03 Dec, 02:38 | 🔵 MA (spot) | **VVV** | Bought | 23.3945 | fee $1.25 |
| Thu 03 Dec, 02:37 | 🔵 MA | **VVV** | Opened long | 23.4153 | fee $0.45 |
| Thu 03 Dec, 02:37 | 🟠 Breakout | **PUMP** | Closed | 0.0028755 | +$220.41 |
| Wed 02 Dec, 11:00 | 🟢 Momentum | **MON** | Stopped out | 0.0098371 | −$79.93 |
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

### Signal board (daily candle of 2026-12-01)

What each strategy sees per coin. 🔔 = the condition for a trade is met.

| Coin | MA: 20d vs 50d | Breakout: vs 20-day range | Momentum: 14d return |
|---|---|---|---|
| **HYPE** | below (−11.7%) | +11.0% to high / −17.8% to low | −3.2% (#5) 🔔 top 5: long |
| **ZEC** | below (−21.7%) | +26.9% to high / −19.7% to low | −14.6% (#15) |
| **SOL** | below (−17.4%) | +18.4% to high / −10.5% to low | −3.6% (#6) |
| **XMR** | below (−13.1%) | +53.4% to high / −4.7% to low | −23.7% (#18) 🔔 bottom 5: short |
| **NEAR** | below (−20.0%) | +21.4% to high / −19.0% to low | −7.3% (#10) |
| **XRP** | below (−16.3%) | +14.0% to high / −9.2% to low | −3.7% (#7) |
| **VVV** | above (+0.5%) 🔔 crossed up | +22.8% to high / −33.1% to low | +18.3% (#1) 🔔 top 5: long |
| **PUMP** | below (−24.8%) | +27.7% to high / −24.4% to low | +2.4% (#2) 🔔 top 5: long |
| **WLFI** | below (−17.6%) | +239.5% to high / −14.1% to low | −68.9% (#20) 🔔 bottom 5: short |
| **LIT** | below (−9.7%) | +23.1% to high / −24.7% to low | −0.8% (#3) 🔔 top 5: long |
| **TRUMP** | below (−31.1%) | +42.1% to high / −16.5% to low | −15.9% (#16) 🔔 bottom 5: short |
| **ENA** | below (−29.7%) | +49.0% to high / −14.8% to low | −10.8% (#13) |
| **UNI** | below (−20.5%) | +41.7% to high / −13.1% to low | −9.5% (#11) |
| **kPEPE** | below (−13.1%) | +60.0% to high / −8.2% to low | −9.7% (#12) |
| **AAVE** | below (−18.3%) | +29.4% to high / −8.3% to low | −13.9% (#14) |
| **ZRO** | below (−19.9%) | +48.5% to high / −15.2% to low | −22.5% (#17) 🔔 bottom 5: short |
| **MON** | below (−26.2%) | +106.1% to high / −0.3% to low | −44.3% (#19) 🔔 bottom 5: short |
| **BNB** | below (−13.2%) | +21.9% to high / −11.1% to low | −5.3% (#9) |
| **ADA** | below (−17.2%) | +21.9% to high / −10.1% to low | −4.5% (#8) |
| **DOGE** | below (−16.0%) | +18.5% to high / −13.5% to low | −2.3% (#4) 🔔 top 5: long |

_Momentum trades its top/bottom 5 at the Monday rebalance; MA and breakout act at each daily run. Spot uses the same signals but only buys: a short signal just sells what it holds._

### This week's coins (chosen 2026-11-30)

HYPE · ZEC · SOL · XMR · NEAR · XRP · VVV · PUMP · WLFI · LIT · TRUMP · ENA · UNI · kPEPE · AAVE · ZRO · MON · BNB · ADA · DOGE

_The 20 most-traded Hyperliquid futures over the past week, excluding BTC and ETH. Refreshed Mondays 00:00 UTC (5:00 AM PKT)._

## Alpaca paper account

Value **$49,428.43** · cash $44,943.83 · account ending YUU8  
Holding: 2 MU (−$442.26), 7e-09 PEPEUSD ($0.00), 6.97748 SOLUSD (+$5.17), 532.511 XRPUSD (+$0.71)

**2** simulated spot trade(s) copied and open · 🔴 1 copy error(s): see the spot log. Copies use the same number of coins as the simulation, with a real stop order on Alpaca.

Crypto spot bot: no coins on its watchlist yet (daily 00:15 UTC). Stock bot: stopped.

---
✅ Last run OK · [futures log](logs/futures_bot.log) · [spot log](logs/spot_bot.log) · [project log](PROJECT_LOG.md) · on the PC: `python dashboard.py`

<sub>This page is written by summary.py; edits by hand are overwritten.</sub>
