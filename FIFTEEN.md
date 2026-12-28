# 15-Minute 1¢ Study

*Updated Mon Dec 28, 4:23 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6692 finished bets | 1% | $143.50 | +20% | +2.14¢ | $102.20 / $41.30 |

*Expect about **73 buys a day** (~$11.01/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6319 | $74.50 | +11% |
| Volatility model ≥ 2%, hold to the close | 12586 | -$105.60 | -7% |
| Momentum model ≥ 2%, hold to the close | 10373 | -$107.05 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94066 | 93977 | 353 (0%) | 1.07% | -$6,368.45 (-56%) | Hold to the close: -$6,368.45 (-56%) |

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
| Volatility model | 55232 | 4.5% | 0.4% (224) | -641% | ❌ Worse |
| Momentum model | 55232 | 4.4% | 0.4% (224) | -665% | ❌ Worse |
| Mean-reversion model | 55232 | 7.9% | 0.4% (224) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55232 | 224 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12586 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6692 | 62 | +20% | -74% | -73% | -69% |
| Volatility model ≥ 10% | 3871 | 39 | +50% | -66% | -66% | -62% |
| Momentum model ≥ 2% | 10373 | 76 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6319 | 53 | +11% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4108 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22835 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15941 | 118 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10531 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55491 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22032 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16454 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 93977 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 353 | 0% | -$6,368.45 | -56% | — |
| Sell at 2¢ | 4048 | 4% | -$9,809.97 | -87% | 47 sec |
| Sell at 3¢ | 2717 | 3% | -$9,802.82 | -87% | 49 sec |
| Sell at 5¢ | 1799 | 2% | -$9,665.10 | -85% | 63 sec |
| Sell at 10¢ | 1064 | 1% | -$9,314.61 | -82% | 66 sec |
| Sell at 25¢ | 579 | 1% | -$8,581.96 | -76% | 80 sec |
| Sell at 50¢ | 368 | 0% | -$7,734.45 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5463 | 22 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 30871 | 155 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22769 | 85 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 34859 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6196 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6192 | 22 | 5% | 2% | -53% | -88% | -87% |
| ETH | 6184 | 27 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6174 | 27 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6173 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6172 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6140 | 23 | 4% | 2% | -52% | -88% | -88% |
| BTC | 6133 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6127 | 23 | 5% | 2% | -50% | -86% | -87% |
| WTI | 3221 | 12 | 4% | 2% | -53% | -78% | -79% |
| GOLD | 3156 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3087 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2813 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2769 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2738 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2674 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2669 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2660 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2570 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2285 | 11 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 2147 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1842 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 520 | 1 | 2% | 1% | -82% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47490 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46487 | 160 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7429 | 27 | 2% | 1% | -30% | -82% | -81% |
| 0.05–0.1% | 8384 | 33 | 3% | 1% | -33% | -90% | -89% |
| 0.1–0.2% | 13468 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18107 | 84 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8041 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23591 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 21870 | 99 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22736 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25780 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,657 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 4:14:33 AM | PALLADIUM | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:14:33 AM | USDCAD | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:14:17 AM | PLATINUM | UP | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:14:01 AM | COPPER | DOWN | 58 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:13:45 AM | NATGAS | DOWN | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:12:29 AM | XRP | DOWN | 2.5 min | +0.300% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:12:14 AM | DOGE | DOWN | 2.8 min | +0.196% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:11:56 AM | BTC | DOWN | 3.1 min | +0.241% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:11:56 AM | SOL | DOWN | 3.1 min | +0.247% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:11:40 AM | AUDUSD | DOWN | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:11:40 AM | BNB | DOWN | 3.3 min | +0.070% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:11:40 AM | ETH | DOWN | 3.3 min | +0.241% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:11:24 AM | NEAR | DOWN | 3.6 min | +0.387% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:11:24 AM | ZEC | DOWN | 3.6 min | +0.411% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:11:09 AM | GBPUSD | DOWN | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 4:09:15 AM | HYPE | DOWN | 5.7 min | +0.366% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 4:08:59 AM | SILVER | DOWN | 6.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 3:59:52 AM | GBPUSD | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 3:59:52 AM | PALLADIUM | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 3:59:52 AM | PLATINUM | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 3:59:36 AM | DOGE | UP | 23 sec | -0.019% | 0¢ | ❌ Lost | $0.00 |
| 12/28 3:59:36 AM | GOLD | DOWN | 23 sec | — | 1¢ | ❌ Lost | $0.00 |
| 12/28 3:59:19 AM | SILVER | DOWN | 40 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 3:59:19 AM | USDCAD | DOWN | 40 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 3:59:19 AM | USDMXN | DOWN | 40 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 3:58:47 AM | BTC | DOWN | 72 sec | +0.096% | 0¢ | ❌ Lost | $0.00 |
| 12/28 3:58:31 AM | XRP | DOWN | 89 sec | +0.078% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 3:57:54 AM | EURUSD | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 3:57:20 AM | BNB | DOWN | 2.7 min | +0.051% | 1¢ | ❌ Lost | $0.00 |
| 12/28 3:57:20 AM | HYPE | DOWN | 2.7 min | +0.213% | 8¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
