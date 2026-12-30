# 15-Minute 1¢ Study

*Updated Wed Dec 30, 3:47 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6805 finished bets | 1% | $146.70 | +20% | +2.16¢ | $110.20 / $36.50 |

*Expect about **73 buys a day** (~$10.96/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6421 | $65.35 | +10% |
| Momentum model ≥ 2%, hold to the close | 10548 | -$111.95 | -9% |
| Volatility model ≥ 2%, hold to the close | 12810 | -$117.40 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 96599 | 96510 | 364 (0%) | 1.07% | -$6,520.90 (-56%) | Hold to the close: -$6,520.90 (-56%) |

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
| Volatility model | 56364 | 4.5% | 0.4% (229) | -640% | ❌ Worse |
| Momentum model | 56364 | 4.4% | 0.4% (229) | -664% | ❌ Worse |
| Mean-reversion model | 56364 | 7.9% | 0.4% (229) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56364 | 229 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12810 | 100 | -8% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6805 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3947 | 39 | +48% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10548 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6421 | 53 | +10% | -76% | -75% | -73% |
| Momentum model ≥ 10% | 4176 | 35 | +23% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23292 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16275 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10741 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56623 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22777 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17110 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 96510 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 364 | 0% | -$6,520.90 | -56% | — |
| Sell at 2¢ | 4181 | 4% | -$10,081.84 | -87% | 47 sec |
| Sell at 3¢ | 2806 | 3% | -$10,060.56 | -87% | 49 sec |
| Sell at 5¢ | 1861 | 2% | -$9,903.25 | -85% | 63 sec |
| Sell at 10¢ | 1099 | 1% | -$9,505.21 | -82% | 66 sec |
| Sell at 25¢ | 595 | 1% | -$8,765.45 | -75% | 81 sec |
| Sell at 50¢ | 376 | 0% | -$7,902.90 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5705 | 24 | 11% | 4% | -60% | -82% | -83% |
| 2–5 min | 31727 | 160 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23265 | 87 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 35797 | 93 | 1% | 0% | -62% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6322 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6317 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6312 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6302 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6299 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6295 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6264 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6259 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6253 | 23 | 5% | 2% | -51% | -86% | -86% |
| WTI | 3314 | 12 | 4% | 2% | -54% | -79% | -80% |
| GOLD | 3248 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3186 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2917 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2852 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2825 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2770 | 12 | 3% | 1% | -60% | -78% | -78% |
| COPPER | 2749 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2748 | 8 | 2% | 1% | -73% | -92% | -92% |
| PALLADIUM | 2660 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2382 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2243 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1933 | 5 | 2% | 1% | -76% | -86% | -86% |
| 30YRRATE | 829 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 798 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 792 | 3 | 3% | 2% | -65% | -95% | -96% |
| 2YRRATE | 711 | 4 | 3% | 1% | -47% | -68% | -68% |
| USDMXN | 582 | 2 | 2% | 1% | -68% | -81% | -81% |
| INX | 348 | 1 | 3% | 1% | -73% | -96% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48783 | 199 | 4% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47727 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7572 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8548 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13766 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18525 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8150 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24266 | 70 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 22301 | 102 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23389 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26554 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,603 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 3:44:42 AM | COPPER | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:44:42 AM | DOGE | DOWN | 18 sec | -0.011% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:44:42 AM | EURUSD | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:44:42 AM | USDJPY | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:44:26 AM | ETH | DOWN | 34 sec | +0.100% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:44:26 AM | GBPUSD | UP | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:44:26 AM | SILVER | DOWN | 34 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:44:26 AM | ZEC | DOWN | 34 sec | +0.192% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:44:10 AM | AUDUSD | DOWN | 50 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:44:10 AM | BNB | DOWN | 50 sec | +0.017% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:44:10 AM | BTC | DOWN | 50 sec | +0.135% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:44:10 AM | GOLD | DOWN | 50 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:43:07 AM | 5YRRATE | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:42:51 AM | NATGAS | DOWN | 2.1 min | — | 46¢ | ❌ Lost | -$0.15 |
| 12/30 3:42:51 AM | PALLADIUM | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:42:14 AM | NEAR | DOWN | 2.8 min | +0.540% | 1¢ | ❌ Lost | $0.00 |
| 12/30 3:41:58 AM | 2YRRATE | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:41:26 AM | 10YRRATE | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:41:26 AM | 30YRRATE | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:40:13 AM | SOL | UP | 4.8 min | -0.217% | 65¢ | ❌ Lost | -$0.15 |
| 12/30 3:39:15 AM | WTI | DOWN | 5.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:37:42 AM | BRENT | DOWN | 7.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:36:42 AM | XRP | UP | 8.3 min | -0.304% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:29:45 AM | 5YRRATE | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:29:45 AM | BNB | UP | 15 sec | -0.076% | 0¢ | ❌ Lost | $0.00 |
| 12/30 3:29:45 AM | BRENT | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:29:45 AM | COPPER | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:29:45 AM | USDCAD | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 3:29:29 AM | ETH | UP | 31 sec | -0.035% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 3:29:29 AM | HYPE | DOWN | 31 sec | +0.027% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
