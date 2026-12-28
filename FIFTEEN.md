# 15-Minute 1¢ Study

*Updated Mon Dec 28, 1:16 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6712 finished bets | 1% | $141.55 | +19% | +2.11¢ | $115.30 / $26.25 |

*Expect about **73 buys a day** (~$11.00/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6337 | $73.15 | +11% |
| Volatility model ≥ 2%, hold to the close | 12612 | -$108.45 | -7% |
| Momentum model ≥ 2%, hold to the close | 10401 | -$109.75 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94393 | 94304 | 354 (0%) | 1.07% | -$6,393.75 (-56%) | Hold to the close: -$6,393.75 (-56%) |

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
| Volatility model | 55371 | 4.5% | 0.4% (225) | -641% | ❌ Worse |
| Momentum model | 55371 | 4.4% | 0.4% (225) | -664% | ❌ Worse |
| Mean-reversion model | 55371 | 7.9% | 0.4% (225) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55371 | 225 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12612 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6712 | 62 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3883 | 39 | +50% | -67% | -66% | -62% |
| Momentum model ≥ 2% | 10401 | 76 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6337 | 53 | +11% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4120 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22885 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15977 | 118 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10557 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55630 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22124 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16550 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94304 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 354 | 0% | -$6,393.75 | -56% | — |
| Sell at 2¢ | 4065 | 4% | -$9,844.85 | -87% | 47 sec |
| Sell at 3¢ | 2729 | 3% | -$9,837.44 | -87% | 49 sec |
| Sell at 5¢ | 1807 | 2% | -$9,699.20 | -85% | 63 sec |
| Sell at 10¢ | 1069 | 1% | -$9,347.36 | -82% | 66 sec |
| Sell at 25¢ | 580 | 1% | -$8,617.95 | -76% | 80 sec |
| Sell at 50¢ | 369 | 0% | -$7,767.00 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5476 | 22 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 30984 | 156 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22835 | 85 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 34994 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6211 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6208 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6200 | 27 | 7% | 3% | -44% | -82% | -82% |
| SOL | 6189 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6189 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6187 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6156 | 23 | 4% | 2% | -52% | -88% | -88% |
| BTC | 6149 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6141 | 23 | 5% | 2% | -50% | -86% | -87% |
| WTI | 3233 | 12 | 4% | 2% | -53% | -78% | -79% |
| GOLD | 3166 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3099 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2824 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2775 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2751 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2689 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2680 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2669 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2581 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2298 | 11 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 2158 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1852 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 800 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 779 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 764 | 3 | 3% | 2% | -63% | -95% | -96% |
| 2YRRATE | 691 | 4 | 3% | 1% | -46% | -67% | -67% |
| USDMXN | 528 | 1 | 2% | 1% | -82% | -80% | -79% |
| INX | 337 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47634 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46670 | 161 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7449 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8413 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13510 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18152 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8044 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23629 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22835 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25780 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,649 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 1:14:53 PM | NATGAS | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:14:53 PM | PLATINUM | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:14:53 PM | USDCAD | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:14:25 PM | GOLD | DOWN | 35 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 1:14:09 PM | AUDUSD | DOWN | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:14:09 PM | HYPE | UP | 51 sec | -0.151% | 0¢ | ❌ Lost | $0.00 |
| 12/28 1:14:09 PM | SILVER | DOWN | 51 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 1:13:53 PM | 5YRRATE | DOWN | 67 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:12:21 PM | COPPER | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:11:47 PM | INX | DOWN | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:11:31 PM | BTC | DOWN | 3.5 min | +0.242% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:11:31 PM | NEAR | DOWN | 3.5 min | +0.513% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:11:15 PM | XRP | DOWN | 3.7 min | +0.262% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:10:59 PM | DOGE | DOWN | 4.0 min | +0.260% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:10:22 PM | USDJPY | DOWN | 4.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:09:50 PM | BRENT | DOWN | 5.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:09:50 PM | ETH | DOWN | 5.2 min | +0.311% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:08:38 PM | BNB | DOWN | 6.3 min | +0.288% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:07:14 PM | WTI | DOWN | 7.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:06:16 PM | SOL | DOWN | 8.7 min | +0.630% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:05:13 PM | ZEC | DOWN | 9.8 min | +1.861% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:59:55 PM | AUDUSD | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:59:55 PM | BNB | DOWN | 4 sec | -0.041% | 0¢ | ❌ Lost | $0.00 |
| 12/28 12:59:55 PM | PLATINUM | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:59:39 PM | HYPE | DOWN | 21 sec | +0.067% | 0¢ | ❌ Lost | $0.00 |
| 12/28 12:59:39 PM | PALLADIUM | DOWN | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:59:39 PM | SILVER | DOWN | 21 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:59:39 PM | SOL | DOWN | 21 sec | +0.043% | 0¢ | ❌ Lost | $0.00 |
| 12/28 12:59:02 PM | BTC | DOWN | 57 sec | +0.133% | 0¢ | ❌ Lost | $0.00 |
| 12/28 12:59:02 PM | ETH | DOWN | 57 sec | +0.090% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
