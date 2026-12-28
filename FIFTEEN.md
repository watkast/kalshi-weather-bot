# 15-Minute 1¢ Study

*Updated Mon Dec 28, 4:34 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6693 finished bets | 1% | $143.35 | +20% | +2.14¢ | $102.20 / $41.15 |

*Expect about **73 buys a day** (~$11.01/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6320 | $74.35 | +11% |
| Volatility model ≥ 2%, hold to the close | 12588 | -$105.90 | -7% |
| Momentum model ≥ 2%, hold to the close | 10374 | -$107.20 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94088 | 93999 | 353 (0%) | 1.07% | -$6,370.85 (-56%) | Hold to the close: -$6,370.85 (-56%) |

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
| Volatility model | 55241 | 4.5% | 0.4% (224) | -641% | ❌ Worse |
| Momentum model | 55241 | 4.4% | 0.4% (224) | -665% | ❌ Worse |
| Mean-reversion model | 55241 | 7.9% | 0.4% (224) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55241 | 224 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12588 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6693 | 62 | +20% | -74% | -73% | -69% |
| Volatility model ≥ 10% | 3871 | 39 | +50% | -66% | -66% | -62% |
| Momentum model ≥ 2% | 10374 | 76 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6320 | 53 | +11% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4108 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22840 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15944 | 118 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10532 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55500 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22040 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16459 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 93999 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 353 | 0% | -$6,370.85 | -56% | — |
| Sell at 2¢ | 4048 | 4% | -$9,812.37 | -87% | 47 sec |
| Sell at 3¢ | 2717 | 3% | -$9,805.22 | -87% | 49 sec |
| Sell at 5¢ | 1799 | 2% | -$9,667.50 | -85% | 63 sec |
| Sell at 10¢ | 1064 | 1% | -$9,317.01 | -82% | 66 sec |
| Sell at 25¢ | 579 | 1% | -$8,584.36 | -76% | 80 sec |
| Sell at 50¢ | 368 | 0% | -$7,736.85 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5464 | 22 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 30882 | 155 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22773 | 85 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 34865 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6197 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6193 | 22 | 5% | 2% | -53% | -88% | -87% |
| ETH | 6185 | 27 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6175 | 27 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6174 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6173 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6141 | 23 | 4% | 2% | -52% | -88% | -88% |
| BTC | 6134 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6128 | 23 | 5% | 2% | -50% | -86% | -87% |
| WTI | 3222 | 12 | 4% | 2% | -53% | -78% | -79% |
| GOLD | 3157 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3088 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2814 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2770 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2739 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2675 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2670 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2660 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2571 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2286 | 11 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 2148 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1843 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 521 | 1 | 2% | 1% | -82% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47506 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46493 | 160 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7429 | 27 | 2% | 1% | -30% | -82% | -81% |
| 0.05–0.1% | 8384 | 33 | 3% | 1% | -33% | -90% | -89% |
| 0.1–0.2% | 13473 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18111 | 84 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8041 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23613 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 21870 | 99 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22736 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25780 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,655 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 4:29:54 AM | GOLD | UP | 5 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 4:29:54 AM | SILVER | UP | 5 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 4:29:37 AM | COPPER | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:29:05 AM | BTC | UP | 54 sec | -0.129% | 0¢ | ❌ Lost | $0.00 |
| 12/28 4:29:05 AM | DOGE | UP | 54 sec | -0.155% | 0¢ | ❌ Lost | $0.00 |
| 12/28 4:29:05 AM | PALLADIUM | UP | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:28:32 AM | HYPE | UP | 87 sec | -0.211% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:28:32 AM | NEAR | DOWN | 87 sec | +0.180% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:28:00 AM | BNB | UP | 2.0 min | -0.164% | 0¢ | ❌ Lost | $0.00 |
| 12/28 4:28:00 AM | ETH | UP | 2.0 min | -0.233% | 0¢ | ❌ Lost | $0.00 |
| 12/28 4:27:44 AM | GBPUSD | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:27:44 AM | SOL | UP | 2.3 min | -0.168% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:27:26 AM | USDMXN | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:26:54 AM | BRENT | DOWN | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:26:38 AM | AUDUSD | UP | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:26:38 AM | EURUSD | UP | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:26:17 AM | USDCAD | DOWN | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:26:17 AM | WTI | DOWN | 3.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:26:17 AM | ZEC | UP | 3.7 min | -0.369% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:26:01 AM | XRP | UP | 4.0 min | -0.312% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:25:45 AM | NATGAS | DOWN | 4.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:24:22 AM | PLATINUM | UP | 5.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:14:33 AM | PALLADIUM | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:14:33 AM | USDCAD | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:14:17 AM | PLATINUM | UP | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:14:01 AM | COPPER | DOWN | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:13:45 AM | NATGAS | DOWN | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:12:29 AM | XRP | DOWN | 2.5 min | +0.300% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:12:14 AM | DOGE | DOWN | 2.8 min | +0.196% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:11:56 AM | BTC | DOWN | 3.1 min | +0.241% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
