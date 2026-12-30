# 15-Minute 1¢ Study

*Updated Wed Dec 30, 8:02 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6809 finished bets | 1% | $146.25 | +20% | +2.15¢ | $109.90 / $36.35 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6422 | $65.20 | +10% |
| Momentum model ≥ 2%, hold to the close | 10550 | -$112.25 | -9% |
| Volatility model ≥ 2%, hold to the close | 12815 | -$118.00 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 96732 | 96643 | 365 (0%) | 1.07% | -$6,524.00 (-56%) | Hold to the close: -$6,524.00 (-56%) |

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
| Volatility model | 56425 | 4.5% | 0.4% (229) | -640% | ❌ Worse |
| Momentum model | 56425 | 4.4% | 0.4% (229) | -663% | ❌ Worse |
| Mean-reversion model | 56425 | 7.9% | 0.4% (229) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56425 | 229 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12815 | 100 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6809 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3948 | 39 | +48% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10550 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6422 | 53 | +10% | -76% | -75% | -73% |
| Momentum model ≥ 10% | 4177 | 35 | +23% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23314 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16292 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10755 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56684 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22813 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17146 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 96643 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 365 | 0% | -$6,524.00 | -56% | — |
| Sell at 2¢ | 4191 | 4% | -$10,096.34 | -87% | 47 sec |
| Sell at 3¢ | 2814 | 3% | -$10,074.54 | -87% | 49 sec |
| Sell at 5¢ | 1865 | 2% | -$9,903.75 | -85% | 63 sec |
| Sell at 10¢ | 1101 | 1% | -$9,505.69 | -82% | 66 sec |
| Sell at 25¢ | 597 | 1% | -$8,761.93 | -75% | 81 sec |
| Sell at 50¢ | 378 | 0% | -$7,892.50 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5726 | 24 | 11% | 4% | -60% | -82% | -83% |
| 2–5 min | 31780 | 160 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23293 | 88 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35828 | 93 | 1% | 0% | -62% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6329 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6323 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6319 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6309 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6306 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6302 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6271 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6266 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6259 | 23 | 5% | 2% | -51% | -86% | -86% |
| WTI | 3319 | 12 | 4% | 2% | -54% | -79% | -80% |
| GOLD | 3254 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3191 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2921 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2856 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2830 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2772 | 12 | 3% | 1% | -60% | -78% | -78% |
| COPPER | 2753 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2751 | 9 | 2% | 1% | -69% | -92% | -92% |
| PALLADIUM | 2666 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2388 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2247 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1937 | 5 | 2% | 1% | -76% | -86% | -86% |
| 30YRRATE | 831 | 2 | 2% | 1% | -78% | -96% | -94% |
| 10YRRATE | 800 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 794 | 3 | 3% | 2% | -65% | -95% | -96% |
| 2YRRATE | 713 | 4 | 3% | 1% | -48% | -68% | -68% |
| USDMXN | 587 | 2 | 2% | 1% | -68% | -81% | -81% |
| INX | 349 | 1 | 3% | 1% | -73% | -96% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48856 | 200 | 5% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47787 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7577 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8555 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13780 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18546 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8164 | 33 | 7% | 3% | -58% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22361 | 102 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23389 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26554 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,602 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 7:59:50 AM | SOL | DOWN | 9 sec | +0.031% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:59:50 AM | XRP | UP | 9 sec | -0.066% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:59:34 AM | EURUSD | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:59:34 AM | HYPE | UP | 26 sec | -0.170% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:59:12 AM | DOGE | DOWN | 48 sec | +0.130% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:59:12 AM | ETH | DOWN | 48 sec | +0.111% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:59:12 AM | INX | UP | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:58:56 AM | GBPUSD | UP | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:58:56 AM | PALLADIUM | DOWN | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:58:56 AM | ZEC | UP | 64 sec | -0.483% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:58:40 AM | COPPER | DOWN | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:58:25 AM | AUDUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:57:51 AM | BNB | DOWN | 2.1 min | +0.174% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:57:19 AM | PLATINUM | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:56:29 AM | BTC | DOWN | 3.5 min | +0.484% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:56:29 AM | SILVER | DOWN | 3.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:56:13 AM | GOLD | DOWN | 3.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 7:55:07 AM | USDMXN | DOWN | 4.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:44:58 AM | SILVER | DOWN | 1 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:44:24 AM | NEAR | UP | 35 sec | -0.451% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:44:24 AM | PALLADIUM | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:44:08 AM | ZEC | UP | 51 sec | -0.506% | 0¢ | ❌ Lost | $0.00 |
| 12/30 7:43:04 AM | GOLD | DOWN | 1.9 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/30 7:42:48 AM | COPPER | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:42:16 AM | BNB | UP | 2.7 min | -0.321% | 57¢ | ❌ Lost | -$0.15 |
| 12/30 7:42:16 AM | DOGE | UP | 2.7 min | -0.467% | 10¢ | ❌ Lost | -$0.15 |
| 12/30 7:42:16 AM | PLATINUM | DOWN | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:42:00 AM | USDMXN | UP | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:41:23 AM | 2YRRATE | UP | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 7:41:23 AM | AUDUSD | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
