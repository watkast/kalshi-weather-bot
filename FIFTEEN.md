# 15-Minute 1¢ Study

*Updated Fri Dec 25, 10:21 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6393 finished bets | 1% | $177.55 | +26% | +2.78¢ | $91.00 / $86.55 |

*Expect about **72 buys a day** (~$10.85/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6072 | $100.90 | +16% |
| Volatility model ≥ 2%, hold to the close | 12063 | -$56.75 | -4% |
| Momentum model ≥ 2%, hold to the close | 9976 | -$89.30 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 91354 | 91265 | 342 (0%) | 1.07% | -$6,213.60 (-56%) | Hold to the close: -$6,213.60 (-56%) |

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
| Volatility model | 53075 | 4.5% | 0.4% (217) | -638% | ❌ Worse |
| Momentum model | 53075 | 4.4% | 0.4% (217) | -663% | ❌ Worse |
| Mean-reversion model | 53075 | 7.9% | 0.4% (217) | -781% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 53075 | 217 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12063 | 98 | -4% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6393 | 62 | +26% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3702 | 39 | +58% | -65% | -65% | -61% |
| Momentum model ≥ 2% | 9976 | 74 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6072 | 53 | +16% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3945 | 35 | +30% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21912 | 143 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15279 | 117 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10081 | 85 | -4% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 53333 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21688 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 91265 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 342 | 0% | -$6,213.60 | -56% | — |
| Sell at 2¢ | 3897 | 4% | -$9,554.38 | -87% | 47 sec |
| Sell at 3¢ | 2601 | 3% | -$9,553.21 | -87% | 49 sec |
| Sell at 5¢ | 1727 | 2% | -$9,417.05 | -86% | 63 sec |
| Sell at 10¢ | 1026 | 1% | -$9,069.54 | -82% | 66 sec |
| Sell at 25¢ | 558 | 1% | -$8,370.62 | -76% | 80 sec |
| Sell at 50¢ | 354 | 0% | -$7,562.10 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5232 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29869 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22170 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33979 | 90 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5957 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5955 | 26 | 5% | 2% | -41% | -87% | -87% |
| ETH | 5945 | 27 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5938 | 24 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5932 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5932 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5896 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5893 | 30 | 5% | 2% | -29% | -86% | -88% |
| NEAR | 5885 | 23 | 5% | 2% | -48% | -86% | -87% |
| WTI | 3160 | 11 | 4% | 2% | -56% | -79% | -80% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| NATGAS | 2630 | 11 | 3% | 1% | -61% | -81% | -80% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1781 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 46115 | 186 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45150 | 156 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7102 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 8006 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12865 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17412 | 82 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7887 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22913 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21404 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22056 | 107 | 5% | 2% | -43% | -84% | -84% |
| Evening (6pm–12am) | 24892 | 71 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,406 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/25 10:14:52 AM | WTI | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 10:13:44 AM | BTC | UP | 75 sec | -0.092% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:13:10 AM | BNB | UP | 1.8 min | -0.180% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:13:10 AM | HYPE | UP | 1.8 min | -0.161% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:12:54 AM | NEAR | UP | 2.1 min | -0.332% | 0¢ | ❌ Lost | $0.00 |
| 12/25 10:12:54 AM | SOL | UP | 2.1 min | -0.230% | 0¢ | ❌ Lost | $0.00 |
| 12/25 10:12:38 AM | BRENT | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 10:12:38 AM | ZEC | UP | 2.4 min | -0.436% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:12:02 AM | XRP | UP | 3.0 min | -0.270% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:11:46 AM | DOGE | UP | 3.2 min | -0.325% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:11:30 AM | ETH | UP | 3.5 min | -0.280% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:59:14 AM | NATGAS | DOWN | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 9:58:23 AM | HYPE | DOWN | 1.6 min | +0.172% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:58:07 AM | ETH | DOWN | 1.9 min | +0.200% | 0¢ | ❌ Lost | $0.00 |
| 12/25 9:58:07 AM | NEAR | DOWN | 1.9 min | +0.248% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:58:07 AM | SOL | DOWN | 1.9 min | +0.182% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:57:51 AM | DOGE | DOWN | 2.1 min | +0.164% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:57:17 AM | BTC | DOWN | 2.7 min | +0.207% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:57:01 AM | BNB | DOWN | 3.0 min | +0.138% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:56:28 AM | XRP | DOWN | 3.5 min | +0.271% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:56:28 AM | ZEC | DOWN | 3.5 min | +0.573% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:44:49 AM | NEAR | UP | 11 sec | -0.004% | 0¢ | ❌ Lost | $0.00 |
| 12/25 9:44:49 AM | WTI | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 9:44:11 AM | BTC | UP | 49 sec | -0.069% | 0¢ | ❌ Lost | $0.00 |
| 12/25 9:44:11 AM | ETH | UP | 49 sec | -0.064% | 0¢ | ❌ Lost | $0.00 |
| 12/25 9:43:55 AM | BNB | UP | 65 sec | -0.135% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:43:55 AM | XRP | DOWN | 65 sec | +0.111% | 0¢ | ❌ Lost | $0.00 |
| 12/25 9:43:40 AM | ZEC | DOWN | 79 sec | +0.226% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 9:43:17 AM | HYPE | UP | 1.7 min | -0.186% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 9:43:01 AM | DOGE | UP | 2.0 min | -0.210% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
