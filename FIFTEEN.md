# 15-Minute 1¢ Study

*Updated Sat Dec 26, 1:06 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6460 finished bets | 1% | $169.60 | +24% | +2.63¢ | $87.40 / $82.20 |

*Expect about **73 buys a day** (~$10.88/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6124 | $95.35 | +15% |
| Volatility model ≥ 2%, hold to the close | 12189 | -$58.35 | -4% |
| Momentum model ≥ 2%, hold to the close | 10070 | -$100.55 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 91898 | 91809 | 346 (0%) | 1.07% | -$6,216.85 (-56%) | Hold to the close: -$6,216.85 (-56%) |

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
| Volatility model | 53559 | 4.5% | 0.4% (220) | -635% | ❌ Worse |
| Momentum model | 53559 | 4.4% | 0.4% (220) | -660% | ❌ Worse |
| Mean-reversion model | 53559 | 7.9% | 0.4% (220) | -777% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 53559 | 220 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12189 | 99 | -4% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6460 | 62 | +24% | -73% | -72% | -69% |
| Volatility model ≥ 10% | 3737 | 39 | +56% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10070 | 74 | -9% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6124 | 53 | +15% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3980 | 35 | +28% | -68% | -69% | -65% |
| Mean-reversion model ≥ 2% | 22113 | 144 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15419 | 118 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10172 | 85 | -5% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 53817 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21748 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 91809 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 346 | 0% | -$6,216.85 | -56% | — |
| Sell at 2¢ | 3924 | 4% | -$9,592.61 | -87% | 47 sec |
| Sell at 3¢ | 2621 | 3% | -$9,590.66 | -87% | 49 sec |
| Sell at 5¢ | 1741 | 2% | -$9,453.20 | -85% | 63 sec |
| Sell at 10¢ | 1036 | 1% | -$9,101.69 | -82% | 66 sec |
| Sell at 25¢ | 565 | 1% | -$8,392.70 | -76% | 80 sec |
| Sell at 50¢ | 360 | 0% | -$7,566.85 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5274 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 30060 | 153 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22283 | 81 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34177 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 6010 | 22 | 5% | 2% | -52% | -88% | -87% |
| ZEC | 6009 | 27 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5998 | 27 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5993 | 24 | 5% | 2% | -47% | -87% | -87% |
| BNB | 5986 | 27 | 5% | 2% | -41% | -86% | -86% |
| DOGE | 5984 | 19 | 5% | 2% | -59% | -86% | -86% |
| XRP | 5949 | 21 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5948 | 32 | 5% | 2% | -25% | -86% | -88% |
| NEAR | 5940 | 23 | 5% | 2% | -48% | -86% | -87% |
| WTI | 3183 | 11 | 4% | 2% | -57% | -78% | -79% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| NATGAS | 2641 | 12 | 3% | 1% | -58% | -77% | -77% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1807 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 46389 | 189 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45420 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7184 | 27 | 2% | 1% | -28% | -81% | -81% |
| 0.05–0.1% | 8064 | 33 | 3% | 1% | -31% | -90% | -89% |
| 0.1–0.2% | 12991 | 45 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 17588 | 84 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7929 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22947 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21479 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22264 | 110 | 5% | 2% | -42% | -83% | -83% |
| Evening (6pm–12am) | 25119 | 72 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,478 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/26 12:59:42 AM | NEAR | DOWN | 17 sec | +0.202% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:58:56 AM | XRP | DOWN | 63 sec | +0.149% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:58:11 AM | DOGE | DOWN | 1.8 min | +0.071% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:57:55 AM | SOL | DOWN | 2.1 min | +0.201% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:57:41 AM | BNB | DOWN | 2.3 min | +0.106% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:56:43 AM | BTC | DOWN | 3.3 min | +0.292% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:53:57 AM | HYPE | DOWN | 6.0 min | +0.418% | 27¢ | ❌ Lost | -$0.15 |
| 12/26 12:53:21 AM | ZEC | DOWN | 6.6 min | +0.890% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:53:05 AM | ETH | DOWN | 6.9 min | +0.382% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:44:31 AM | BTC | DOWN | 28 sec | +0.043% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:44:31 AM | SOL | UP | 28 sec | -0.029% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:44:17 AM | BNB | UP | 42 sec | -0.097% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:44:17 AM | ETH | DOWN | 42 sec | +0.050% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 12:44:17 AM | XRP | DOWN | 42 sec | +0.037% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:44:01 AM | ZEC | DOWN | 58 sec | +0.138% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:43:16 AM | DOGE | UP | 1.7 min | -0.181% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:42:30 AM | NEAR | UP | 2.5 min | -0.440% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:41:16 AM | HYPE | UP | 3.7 min | -0.335% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:29:47 AM | HYPE | UP | 13 sec | -0.039% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:29:47 AM | XRP | DOWN | 13 sec | +0.000% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:29:45 AM | BTC | DOWN | 15 sec | +0.058% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:29:45 AM | ETH | UP | 15 sec | -0.031% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:29:16 AM | SOL | UP | 44 sec | -0.074% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:29:00 AM | NEAR | UP | 60 sec | -0.142% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:29:00 AM | ZEC | UP | 60 sec | -0.166% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:28:46 AM | BNB | DOWN | 74 sec | +0.091% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 12:14:32 AM | HYPE | UP | 27 sec | -0.045% | 0¢ | ❌ Lost | -$0.15 |
| 12/26 12:14:13 AM | BTC | DOWN | 47 sec | +0.072% | 1¢ | ❌ Lost | -$0.15 |
| 12/26 12:14:13 AM | DOGE | DOWN | 47 sec | +0.130% | 0¢ | ❌ Lost | $0.00 |
| 12/26 12:14:13 AM | XRP | DOWN | 47 sec | +0.087% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
