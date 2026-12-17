# 15-Minute 1¢ Study

*Updated Thu Dec 17, 12:54 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5748 finished bets | 1% | $177.75 | +29% | +3.09¢ | $81.70 / $96.05 |

*Expect about **72 buys a day** (~$10.77/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5485 | $78.85 | +14% |
| Volatility model ≥ 2%, hold to the close | 10825 | -$78.20 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5748 | -$81.50 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 81568 | 81488 | 295 (0%) | 1.07% | -$5,710.45 (-58%) | Hold to the close: -$5,710.45 (-58%) |

*In play or awaiting result: 6. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 47731 | 4.5% | 0.4% (189) | -655% | ❌ Worse |
| Momentum model | 47731 | 4.4% | 0.4% (189) | -679% | ❌ Worse |
| Mean-reversion model | 47731 | 7.9% | 0.4% (189) | -800% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47731 | 189 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10825 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5748 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3321 | 35 | +58% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9020 | 65 | -11% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5485 | 47 | +14% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3570 | 31 | +27% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19613 | 124 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13657 | 102 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 9009 | 73 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47943 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19391 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14154 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 81488 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 295 | 0% | -$5,710.45 | -58% | — |
| Sell at 2¢ | 3429 | 4% | -$8,612.91 | -88% | 47 sec |
| Sell at 3¢ | 2297 | 3% | -$8,608.62 | -87% | 49 sec |
| Sell at 5¢ | 1543 | 2% | -$8,473.50 | -86% | 63 sec |
| Sell at 10¢ | 928 | 1% | -$8,176.77 | -83% | 66 sec |
| Sell at 25¢ | 499 | 1% | -$7,558.76 | -77% | 80 sec |
| Sell at 50¢ | 314 | 0% | -$6,866.95 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4500 | 19 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 26628 | 134 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 20010 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30337 | 74 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5359 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5356 | 19 | 5% | 2% | -53% | -89% | -87% |
| SOL | 5343 | 22 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5339 | 16 | 5% | 2% | -61% | -86% | -86% |
| ETH | 5332 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5328 | 25 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5300 | 17 | 4% | 2% | -59% | -88% | -88% |
| NEAR | 5293 | 21 | 5% | 2% | -47% | -86% | -87% |
| BTC | 5293 | 26 | 5% | 2% | -32% | -86% | -87% |
| GOLD | 2820 | 9 | 6% | 2% | -61% | -82% | -83% |
| WTI | 2818 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2769 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2516 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2458 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2432 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2376 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2352 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2345 | 11 | 3% | 1% | -56% | -79% | -79% |
| PALLADIUM | 2283 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1967 | 9 | 2% | 1% | -57% | -91% | -90% |
| USDCAD | 1848 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1464 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 666 | 2 | 3% | 1% | -72% | -81% | -80% |
| 30YRRATE | 662 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 638 | 3 | 3% | 2% | -56% | -94% | -95% |
| 2YRRATE | 604 | 4 | 3% | 1% | -38% | -63% | -63% |
| USDMXN | 289 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 238 | 1 | 3% | 1% | -61% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41295 | 159 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40193 | 136 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6576 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7303 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11557 | 41 | 4% | 2% | -52% | -89% | -88% |
| 0.2–0.5% | 15433 | 68 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7059 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20413 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18640 | 84 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19723 | 90 | 4% | 2% | -46% | -86% | -86% |
| Evening (6pm–12am) | 22712 | 60 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,272 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 12:44:44 AM | GBPUSD | UP | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:44 AM | GOLD | DOWN | 16 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:44:29 AM | USDCAD | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:29 AM | COPPER | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:29 AM | HYPE | UP | 31 sec | -0.107% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:44:29 AM | NATGAS | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:29 AM | BRENT | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:29 AM | ETH | DOWN | 31 sec | +0.053% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:29 AM | DOGE | DOWN | 31 sec | +0.136% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:44:29 AM | BNB | DOWN | 31 sec | +0.023% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:44:29 AM | NEAR | UP | 31 sec | -0.200% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:44:29 AM | XRP | DOWN | 31 sec | +0.079% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:43:43 AM | ZEC | UP | 77 sec | -0.253% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:42:35 AM | EURUSD | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:42:35 AM | AUDUSD | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:42:19 AM | SOL | DOWN | 2.7 min | +0.221% | 1¢ | ❌ Lost | $0.00 |
| 12/17 12:41:11 AM | USDJPY | UP | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:29:12 AM | GBPUSD | DOWN | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:29:12 AM | ZEC | DOWN | 47 sec | +0.130% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:27:30 AM | AUDUSD | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:27:14 AM | DOGE | DOWN | 2.8 min | +0.273% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:26:58 AM | ETH | DOWN | 3.0 min | +0.211% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:26:58 AM | SILVER | DOWN | 3.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:26:42 AM | SOL | DOWN | 3.3 min | +0.307% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:26:05 AM | GOLD | DOWN | 3.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:26:05 AM | NEAR | DOWN | 3.9 min | +0.302% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:25:49 AM | BTC | DOWN | 4.2 min | +0.358% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:25:14 AM | HYPE | DOWN | 4.8 min | +0.551% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:24:58 AM | BNB | DOWN | 5.0 min | +0.217% | 5¢ | ❌ Lost | -$0.15 |
| 12/17 12:24:58 AM | XRP | DOWN | 5.0 min | +0.385% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
