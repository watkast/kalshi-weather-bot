# 15-Minute 1¢ Study

*Updated Thu Dec 31, 5:50 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6860 finished bets | 1% | $140.70 | +19% | +2.05¢ | $120.90 / $19.80 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6479 | $72.90 | +11% |
| Momentum model ≥ 2%, hold to the close | 10650 | -$109.80 | -9% |
| Volatility model ≥ 2%, hold to the close | 12945 | -$120.65 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97850 | 97759 | 373 (0%) | 1.07% | -$6,550.00 (-56%) | Hold to the close: -$6,550.00 (-56%) |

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
| Volatility model | 56953 | 4.5% | 0.4% (231) | -637% | ❌ Worse |
| Momentum model | 56953 | 4.4% | 0.4% (231) | -660% | ❌ Worse |
| Mean-reversion model | 56953 | 7.9% | 0.4% (231) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56953 | 231 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12945 | 101 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6860 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3965 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10650 | 78 | -9% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6479 | 54 | +11% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4201 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23551 | 146 | -32% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16463 | 119 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10866 | 85 | -11% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57212 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23147 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17400 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 97759 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 373 | 0% | -$6,550.00 | -56% | — |
| Sell at 2¢ | 4249 | 4% | -$10,191.26 | -87% | 47 sec |
| Sell at 3¢ | 2850 | 3% | -$10,170.50 | -86% | 49 sec |
| Sell at 5¢ | 1888 | 2% | -$9,998.80 | -85% | 63 sec |
| Sell at 10¢ | 1116 | 1% | -$9,582.04 | -81% | 66 sec |
| Sell at 25¢ | 602 | 1% | -$8,827.38 | -75% | 81 sec |
| Sell at 50¢ | 383 | 0% | -$7,940.75 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5821 | 24 | 11% | 4% | -61% | -81% | -83% |
| 2–5 min | 32200 | 164 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23538 | 88 | 3% | 2% | -58% | -92% | -91% |
| Under 1 min | 36184 | 97 | 1% | 0% | -60% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6388 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6382 | 24 | 5% | 2% | -50% | -88% | -87% |
| ETH | 6377 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6368 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6365 | 25 | 5% | 2% | -48% | -86% | -87% |
| DOGE | 6361 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6328 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6326 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6317 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3361 | 13 | 4% | 2% | -51% | -75% | -76% |
| GOLD | 3298 | 12 | 6% | 2% | -55% | -83% | -84% |
| SILVER | 3235 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2966 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2893 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2867 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2813 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2792 | 8 | 2% | 1% | -73% | -80% | -80% |
| USDJPY | 2785 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2705 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2427 | 12 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 2282 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 1977 | 7 | 3% | 1% | -67% | -86% | -86% |
| 30YRRATE | 841 | 2 | 2% | 1% | -78% | -96% | -94% |
| 10YRRATE | 805 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 803 | 3 | 3% | 1% | -65% | -95% | -96% |
| 2YRRATE | 720 | 4 | 3% | 2% | -48% | -69% | -68% |
| USDMXN | 615 | 2 | 2% | 1% | -70% | -82% | -81% |
| INX | 362 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49407 | 206 | 5% | 2% | -51% | -87% | -86% |
| DOWN (bought NO) | 48352 | 167 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7603 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8608 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 13891 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18799 | 88 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8249 | 34 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24463 | 73 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22697 | 104 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23605 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26994 | 83 | 4% | 2% | -64% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,612 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/31 5:44:57 AM | GBPUSD | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:44:57 AM | NATGAS | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:44:57 AM | USDJPY | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:44:41 AM | COPPER | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:44:41 AM | EURUSD | UP | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:44:41 AM | GOLD | UP | 19 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/31 5:44:19 AM | 2YRRATE | DOWN | 41 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:44:19 AM | 5YRRATE | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:43:47 AM | AUDUSD | UP | 73 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:43:32 AM | USDCAD | UP | 87 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:43:00 AM | BRENT | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:42:44 AM | SILVER | DOWN | 2.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:42:13 AM | ZEC | DOWN | 2.8 min | +0.491% | 1¢ | ❌ Lost | $0.00 |
| 12/31 5:41:10 AM | BTC | DOWN | 3.8 min | +0.253% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:40:54 AM | ETH | DOWN | 4.1 min | +0.247% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:40:54 AM | NEAR | DOWN | 4.1 min | +0.414% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:40:07 AM | PLATINUM | DOWN | 4.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:39:24 AM | HYPE | DOWN | 5.6 min | +0.574% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:39:08 AM | WTI | DOWN | 5.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:37:41 AM | SOL | DOWN | 7.3 min | +0.776% | 4¢ | ❌ Lost | -$0.15 |
| 12/31 5:37:25 AM | BNB | DOWN | 7.6 min | +0.386% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:37:25 AM | DOGE | DOWN | 7.6 min | +0.515% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:36:53 AM | XRP | DOWN | 8.1 min | +0.397% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 5:29:53 AM | 30YRRATE | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:29:53 AM | NATGAS | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:29:53 AM | PALLADIUM | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:29:38 AM | BRENT | DOWN | 21 sec | — | 9¢ | ✅ Won | $13.85 |
| 12/31 5:29:38 AM | COPPER | DOWN | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/31 5:29:38 AM | GOLD | DOWN | 21 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/31 5:29:38 AM | WTI | DOWN | 21 sec | — | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
