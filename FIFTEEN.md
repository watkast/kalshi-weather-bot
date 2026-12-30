# 15-Minute 1¢ Study

*Updated Wed Dec 30, 11:36 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6815 finished bets | 1% | $145.65 | +20% | +2.14¢ | $109.60 / $36.05 |

*Expect about **73 buys a day** (~$10.94/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6431 | $64.15 | +9% |
| Momentum model ≥ 2%, hold to the close | 10570 | -$114.65 | -10% |
| Volatility model ≥ 2%, hold to the close | 12832 | -$120.10 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 97027 | 96938 | 367 (0%) | 1.07% | -$6,531.10 (-56%) | Hold to the close: -$6,531.10 (-56%) |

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
| Volatility model | 56550 | 4.5% | 0.4% (230) | -638% | ❌ Worse |
| Momentum model | 56550 | 4.4% | 0.4% (230) | -661% | ❌ Worse |
| Mean-reversion model | 56550 | 7.9% | 0.4% (230) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56550 | 230 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12832 | 100 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6815 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3949 | 39 | +48% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10570 | 77 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6431 | 53 | +9% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4179 | 35 | +22% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23354 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16315 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10768 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56809 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22897 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17232 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 96938 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 367 | 0% | -$6,531.10 | -56% | — |
| Sell at 2¢ | 4204 | 4% | -$10,128.06 | -87% | 47 sec |
| Sell at 3¢ | 2822 | 3% | -$10,106.52 | -87% | 49 sec |
| Sell at 5¢ | 1870 | 2% | -$9,935.60 | -85% | 63 sec |
| Sell at 10¢ | 1104 | 1% | -$9,536.86 | -82% | 66 sec |
| Sell at 25¢ | 599 | 1% | -$8,790.41 | -75% | 81 sec |
| Sell at 50¢ | 380 | 0% | -$7,914.10 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5741 | 24 | 11% | 4% | -61% | -81% | -83% |
| 2–5 min | 31890 | 162 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23367 | 88 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35924 | 93 | 1% | 0% | -62% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6343 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6337 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6333 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6323 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6320 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6316 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6284 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6280 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6273 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3330 | 12 | 4% | 2% | -55% | -79% | -80% |
| GOLD | 3265 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3203 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2933 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2867 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2840 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2783 | 12 | 3% | 1% | -60% | -78% | -78% |
| USDJPY | 2763 | 9 | 2% | 1% | -70% | -92% | -92% |
| COPPER | 2762 | 7 | 2% | 1% | -76% | -83% | -83% |
| PALLADIUM | 2674 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2399 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2258 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1947 | 6 | 3% | 1% | -71% | -86% | -86% |
| 30YRRATE | 835 | 2 | 3% | 1% | -78% | -96% | -94% |
| 10YRRATE | 801 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 798 | 3 | 3% | 2% | -65% | -95% | -96% |
| 2YRRATE | 716 | 4 | 3% | 2% | -48% | -68% | -67% |
| USDMXN | 595 | 2 | 2% | 1% | -69% | -81% | -81% |
| INX | 360 | 1 | 3% | 1% | -74% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49044 | 202 | 5% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47894 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7579 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8573 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13799 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18614 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8182 | 34 | 7% | 3% | -56% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22656 | 104 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23389 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26554 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,597 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 11:29:29 AM | 30YRRATE | DOWN | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:28:57 AM | AUDUSD | DOWN | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:28:57 AM | GOLD | DOWN | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:28:03 AM | SILVER | DOWN | 1.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:28:03 AM | USDJPY | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:27:47 AM | PLATINUM | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:27:27 AM | PALLADIUM | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:27:11 AM | INX | DOWN | 2.8 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/30 11:26:39 AM | COPPER | DOWN | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:25:57 AM | NEAR | DOWN | 4.0 min | +0.880% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:25:57 AM | ZEC | DOWN | 4.0 min | +0.756% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:25:41 AM | DOGE | DOWN | 4.3 min | +0.378% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:25:25 AM | BRENT | UP | 4.6 min | — | 78¢ | ✅ Won | $13.85 |
| 12/30 11:25:09 AM | HYPE | DOWN | 4.8 min | +0.474% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:24:49 AM | XRP | DOWN | 5.2 min | +0.351% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:24:33 AM | BTC | DOWN | 5.5 min | +0.432% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:23:27 AM | SOL | DOWN | 6.5 min | +0.542% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:22:56 AM | ETH | DOWN | 7.0 min | +0.481% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:22:19 AM | BNB | DOWN | 7.7 min | +0.304% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:14:56 AM | 5YRRATE | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:14:39 AM | NATGAS | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:13:48 AM | INX | UP | 72 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:13:48 AM | ZEC | UP | 72 sec | -0.508% | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:13:32 AM | USDMXN | DOWN | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:13:12 AM | AUDUSD | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:13:12 AM | COPPER | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:13:12 AM | EURUSD | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 11:12:40 AM | BNB | UP | 2.3 min | -0.224% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:12:40 AM | HYPE | UP | 2.3 min | -0.352% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 11:12:40 AM | WTI | UP | 2.3 min | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
