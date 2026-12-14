# SpikeAI paper trading

_Updated **Mon 14 Dec 2026, 19:14 PKT** (Mon 09:14 ET). Refreshed after every daily run. Paper trading only: no real money._

## Strategy test: MA crossover vs breakout vs momentum

**13 days left** in the evaluation (until 2026-12-27), then the best strategy is kept.  
Each simulated account started with $10,000. Futures: 2x, long and short, $500 margin per trade. Spot: 1x, buy-only, $500 per buy, copied to Alpaca for coins it lists. Both use an 8% stop.

### Futures

| Strategy | Value | Return | Below peak | Open | Closed (won) | Fees | Funding |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$11,326.70** | +13.27% | −1.07% | 1 | 6 (3) | $5.35 | +$1.30 |
| 🟠 Breakout 20/10 | **$13,788.39** | +37.88% | −4.62% | 11 | 23 (10) | $24.94 | −$37.61 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,987.10** | −0.13% | −9.24% | 10 | 41 (12) | $40.11 | −$32.87 |

**Futures leader:** 🟠 Breakout 20/10, $2,461.69 ahead of MA crossover 20/50.

### Spot

| Strategy | Value | Return | Below peak | Held | Closed (won) | Fees | On Alpaca |
|---|--:|--:|--:|--:|--:|--:|--:|
| 🔵 MA crossover 20/50 | **$9,957.70** | −0.42% | −0.42% | 0 | 1 (0) | $2.40 | 0 |
| 🟠 Breakout 20/10 | **$9,957.70** | −0.42% | −0.83% | 0 | 1 (0) | $2.40 | 0 |
| 🟢 Momentum 14d, 5 long/5 short | **$9,200.19** | −8.00% | −8.00% | 5 | 24 (2) | $64.39 | 1 |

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
| 2026-12-10 | $11,312.92 | $14,192.07 | $10,060.00 | $9,957.70 | $9,957.70 | $9,189.32 |
| 2026-12-11 | $11,316.89 | $13,960.83 | $10,078.54 | $9,957.70 | $9,957.70 | $9,211.67 |
| 2026-12-12 | $11,320.14 | $13,843.16 | $10,075.05 | $9,957.70 | $9,957.70 | $9,211.40 |
| 2026-12-13 | $11,326.33 | $13,784.22 | $9,991.16 | $9,957.70 | $9,957.70 | $9,200.19 |
| now | $11,326.70 | $13,788.39 | $9,987.10 | $9,957.70 | $9,957.70 | $9,200.19 |

</details>

### Open positions

| Strategy | Coin | Side | Entry → now | Profit | To stop | To liquidation / Alpaca |
|---|---|---|---|--:|--:|--:|
| 🔵 MA | **NEAR** | ▼ Short | 4.0459 → 2.4868 | +$385.35 (+76.3%) | ✅ 75.7% | ✅ 133.2% |
| 🟠 Breakout | **SOL** | ▼ Short | 91.244 → 57.669 | +$367.97 (+73.3%) | ✅ 70.9% | ✅ 131.9% |
| 🟠 Breakout | **ENA** | ▼ Short | 0.1646 → 0.10239 | +$377.94 (+74.9%) | ✅ 73.6% | ✅ 130.4% |
| 🟠 Breakout | **XRP** | ▼ Short | 1.1619 → 0.77643 | +$331.76 (+66.4%) | ✅ 61.6% | ✅ 118.9% |
| 🟠 Breakout | **HYPE** | ▼ Short | 71.8649 → 62.248 | +$133.82 (+26.4%) | ✅ 24.7% | ✅ 65.7% |
| 🟠 Breakout | **UNI** | ▼ Short | 6.1326 → 4.0173 | +$344.93 (+68.9%) | ✅ 64.9% | ✅ 118.2% |
| 🟠 Breakout | **BNB** | ▼ Short | 632.05 → 447.44 | +$292.09 (+58.2%) | ✅ 52.6% | ✅ 102.1% |
| 🟠 Breakout | **AAVE** | ▼ Short | 111.00 → 90.095 | +$188.36 (+37.8%) | ✅ 33.1% | ✅ 75.8% |
| 🟠 Breakout | **XMR** | ▼ Short | 490.83 → 340.21 | +$306.87 (+61.3%) | ✅ 55.8% | ✅ 96.8% |
| 🟠 Breakout | **kPEPE** | ▼ Short | 0.003924 → 0.003585 | +$86.39 (+17.7%) | ✅ 18.2% | ✅ 55.2% |
| 🟠 Breakout | **LIT** | ▼ Short | 2.1231 → 2.121 | +$0.99 (+0.2%) | ✅ 8.1% | ✅ 36.6% |
| 🟠 Breakout | **NEAR** | ▼ Short | 2.5123 → 2.4868 | +$10.14 (+2.0%) | ✅ 9.1% | ✅ 44.3% |
| 🟢 Momentum | **kPEPE** | ▲ Long | 0.003707 → 0.003585 | −$32.91 (−6.5%) | ⚠️ 4.9% | ✅ 45.9% |
| 🟢 Momentum | **BNB** | ▼ Short | 463.35 → 447.44 | +$34.33 (+6.9%) | ✅ 11.8% | ✅ 48.0% |
| 🟢 Momentum | **ENA** | ▲ Long | 0.10246 → 0.10239 | −$0.68 (−0.1%) | ✅ 7.9% | ✅ 47.3% |
| 🟢 Momentum | **TRUMP** | ▲ Long | 0.80202 → 0.80199 | −$0.04 (−0.0%) | ✅ 8.0% | ✅ 47.4% |
| 🟢 Momentum | **PONS** | ▲ Long | 0.13984 → 0.13977 | −$0.47 (−0.1%) | ✅ 8.0% | ✅ 40.0% |
| 🟢 Momentum | **STRK** | ▲ Long | 0.03833 → 0.03831 | −$0.52 (−0.1%) | ✅ 8.0% | ✅ 44.4% |
| 🟢 Momentum | **XPL** | ▼ Short | 0.025829 → 0.02582 | +$0.34 (+0.1%) | ✅ 8.0% | ✅ 36.4% |
| 🟢 Momentum | **LIT** | ▼ Short | 2.1207 → 2.121 | −$0.15 (−0.0%) | ✅ 8.0% | ✅ 36.3% |
| 🟢 Momentum | **SOL** | ▼ Short | 57.673 → 57.669 | +$0.07 (+0.0%) | ✅ 8.0% | ✅ 46.4% |
| 🟢 Momentum | **DOGE** | ▼ Short | 0.047647 → 0.047649 | −$0.05 (−0.0%) | ✅ 8.0% | ✅ 42.8% |
| 🟢 Momentum (spot) | **PEPE** | ▲ Long | 0.000003728 → 0.000003579 | −$22.38 (−4.5%) | ⚠️ 4.2% | 🔴 copy failed |
| 🟢 Momentum (spot) | **ENA** | ▲ Long | 0.1024 → 0.1025 | −$2.01 (−0.4%) | ✅ 8.1% | not on Alpaca |
| 🟢 Momentum (spot) | **TRUMP** | ▲ Long | 0.8038 → 0.8038 | −$2.50 (−0.5%) | ✅ 8.0% | ✅ copied |
| 🟢 Momentum (spot) | **PONS** | ▲ Long | 0.13988 → 0.1396 | −$3.48 (−0.7%) | ✅ 7.8% | not on Alpaca |
| 🟢 Momentum (spot) | **STRK** | ▲ Long | 0.038416 → 0.03841 | −$2.58 (−0.5%) | ✅ 8.0% | not on Alpaca |

_Distance = how far the price can still move against the position. ✅ over 5% · ⚠️ 2–5% · 🔴 under 2%. Spot can't be liquidated; its last column shows whether the trade is copied to Alpaca._

### Recent trades

| Time (PKT) | Strategy | Coin | What | Price | Result |
|---|---|---|---|--:|--:|
| Mon 14 Dec, 19:14 | 🟠 Breakout | **WLFI** | Closed | 0.006821 | +$545.54 |
| Mon 14 Dec, 19:14 | 🟢 Momentum | **ENA** | Opened long | 0.10246 | fee $0.45 |
| Mon 14 Dec, 19:14 | 🟢 Momentum | **TRUMP** | Opened long | 0.80202 | fee $0.45 |
| Mon 14 Dec, 19:14 | 🟢 Momentum | **PONS** | Opened long | 0.13984 | fee $0.45 |
| Mon 14 Dec, 19:14 | 🟢 Momentum | **STRK** | Opened long | 0.03833 | fee $0.45 |
| Mon 14 Dec, 19:14 | 🟢 Momentum | **XPL** | Opened short | 0.025829 | fee $0.45 |
| Mon 14 Dec, 19:14 | 🟢 Momentum | **LIT** | Opened short | 2.1207 | fee $0.45 |
| Mon 14 Dec, 19:14 | 🟢 Momentum | **SOL** | Opened short | 57.673 | fee $0.45 |
| Mon 14 Dec, 19:14 | 🟢 Momentum | **DOGE** | Opened short | 0.047647 | fee $0.45 |
| Mon 14 Dec, 19:14 | 🟢 Momentum (spot) | **ENA** | Bought | 0.1024 | fee $1.25 |
| Mon 14 Dec, 19:14 | 🟢 Momentum (spot) | **TRUMP** | Bought | 0.8038 | fee $1.25 |
| Mon 14 Dec, 19:14 | 🟢 Momentum (spot) | **PONS** | Bought | 0.13988 | fee $1.25 |
| Mon 14 Dec, 19:14 | 🟢 Momentum (spot) | **STRK** | Bought | 0.038416 | fee $1.25 |
| Mon 14 Dec, 14:00 | 🟢 Momentum | **TRUMP** | Stopped out | 0.80382 | −$86.33 |
| Sun 13 Dec, 18:31 | 🟠 Breakout | **NEAR** | Opened short | 2.5123 | fee $0.45 |

### Signal board (daily candle of 2026-12-13)

What each strategy sees per coin. 🔔 = the condition for a trade is met.

| Coin | MA: 20d vs 50d | Breakout: vs 20-day range | Momentum: 14d return |
|---|---|---|---|
| **HYPE** | below (−10.9%) | +17.4% to high / −11.2% to low | −6.8% (#8) |
| **ZEC** | below (−18.9%) | +36.3% to high / −8.0% to low | −4.0% (#7) |
| **SOL** | below (−15.9%) | +36.6% to high / −9.5% to low | −19.5% (#18) 🔔 bottom 5: short |
| **NEAR** | below (−13.7%) | +42.2% to high / −1.7% to low | −15.4% (#14) |
| **XRP** | below (−15.6%) | +30.6% to high / −17.6% to low | −16.4% (#15) |
| **ENA** | below (−24.3%) | +14.5% to high / −23.1% to low | +1.4% (#5) 🔔 top 5: long |
| **XMR** | below (−23.0%) | +47.9% to high / −33.7% to low | −12.5% (#11) |
| **STRK** | below (−1.0%) | +112.7% to high / −36.3% to low | +31.8% (#1) 🔔 top 5: long |
| **LIT** | below (−15.2%) | +48.6% to high / −19.4% to low | −27.1% (#19) 🔔 bottom 5: short |
| **AAVE** | below (−16.4%) | +18.1% to high / −21.4% to low | −1.7% (#6) |
| **PUMP** | below (−19.7%) | +24.2% to high / −18.5% to low | −9.3% (#10) |
| **VVV** | above (+5.9%) | +30.7% to high / −13.4% to low | −8.6% (#9) |
| **kPEPE** | below (−14.2%) | +6.5% to high / −30.7% to low | +4.3% (#3) 🔔 top 5: long |
| **DOGE** | below (−15.1%) | +27.0% to high / −13.1% to low | −16.7% (#16) 🔔 bottom 5: short |
| **XPL** | below (−26.8%) | +88.8% to high / −16.9% to low | −43.0% (#20) 🔔 bottom 5: short |
| **PONS** | below (−25.2%) | +9.6% to high / −52.7% to low | +21.6% (#2) 🔔 top 5: long |
| **BNB** | below (−16.2%) | +30.7% to high / −11.1% to low | −19.1% (#17) 🔔 bottom 5: short |
| **ADA** | below (−14.9%) | +26.5% to high / −10.8% to low | −14.3% (#12) |
| **UNI** | below (−21.5%) | +34.0% to high / −14.8% to low | −14.9% (#13) |
| **TRUMP** | below (−26.5%) | +51.5% to high / −13.5% to low | +3.2% (#4) 🔔 top 5: long |

_Momentum trades its top/bottom 5 at the Monday rebalance; MA and breakout act at each daily run. Spot uses the same signals but only buys: a short signal just sells what it holds._

### This week's coins (chosen 2026-12-14)

HYPE · ZEC · SOL · NEAR · XRP · ENA · XMR · STRK · LIT · AAVE · PUMP · VVV · kPEPE · DOGE · XPL · PONS · BNB · ADA · UNI · TRUMP

_The 20 most-traded Hyperliquid futures over the past week, excluding BTC and ETH. Refreshed Mondays 00:00 UTC (5:00 AM PKT)._

## Alpaca paper account

Value **$49,417.77** · cash $44,347.41 · account ending YUU8  
Holding: 2 MU (−$346.03), 1.33785e+08 PEPEUSD (−$12.04), 620.49 TRUMPUSD (−$3.43)

**1** simulated spot trade(s) copied and open · 🔴 1 copy error(s): see the spot log. Copies use the same number of coins as the simulation, with a real stop order on Alpaca.

Crypto spot bot: no coins on its watchlist yet (daily 00:15 UTC). Stock bot: stopped.

---
✅ Last run OK · [futures log](logs/futures_bot.log) · [spot log](logs/spot_bot.log) · [project log](PROJECT_LOG.md) · on the PC: `python dashboard.py`

<sub>This page is written by summary.py; edits by hand are overwritten.</sub>
