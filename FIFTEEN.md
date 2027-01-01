# 15-Minute 1¢ Study

*Updated Fri Jan 1, 11:16 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6938 finished bets | 1% | $132.15 | +18% | +1.90¢ | $130.25 / $1.90 |

*Expect about **73 buys a day** (~$10.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6547 | $66.00 | +10% |
| Momentum model ≥ 2%, hold to the close | 10775 | -$110.05 | -9% |
| Volatility model ≥ 2%, hold to the close | 13112 | -$140.45 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 98954 | 98863 | 381 (0%) | 1.07% | -$6,560.10 (-55%) | Hold to the close: -$6,560.10 (-55%) |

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
| Volatility model | 57701 | 4.4% | 0.4% (233) | -639% | ❌ Worse |
| Momentum model | 57701 | 4.3% | 0.4% (233) | -663% | ❌ Worse |
| Mean-reversion model | 57701 | 7.9% | 0.4% (233) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 57701 | 233 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 13112 | 101 | -9% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6938 | 63 | +18% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 4010 | 39 | +46% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10775 | 79 | -9% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6547 | 54 | +10% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4247 | 35 | +21% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23867 | 147 | -32% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16681 | 120 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 11015 | 85 | -12% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57960 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23343 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17560 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 98863 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 381 | 0% | -$6,560.10 | -55% | — |
| Sell at 2¢ | 4314 | 4% | -$10,254.46 | -86% | 47 sec |
| Sell at 3¢ | 2889 | 3% | -$10,221.39 | -86% | 49 sec |
| Sell at 5¢ | 1913 | 2% | -$10,048.65 | -84% | 63 sec |
| Sell at 10¢ | 1130 | 1% | -$9,629.80 | -81% | 66 sec |
| Sell at 25¢ | 607 | 1% | -$8,862.93 | -75% | 81 sec |
| Sell at 50¢ | 387 | 0% | -$7,965.85 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5929 | 26 | 11% | 4% | -59% | -81% | -82% |
| 2–5 min | 32557 | 165 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23782 | 88 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 36579 | 102 | 1% | 0% | -59% | -85% | -84% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6469 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6466 | 25 | 5% | 2% | -49% | -88% | -87% |
| ETH | 6461 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6450 | 28 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6447 | 25 | 5% | 2% | -49% | -86% | -86% |
| DOGE | 6446 | 20 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6413 | 24 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6407 | 33 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 6401 | 25 | 5% | 2% | -48% | -86% | -86% |
| WTI | 3408 | 14 | 4% | 2% | -48% | -75% | -76% |
| GOLD | 3312 | 13 | 6% | 2% | -51% | -79% | -80% |
| SILVER | 3256 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2987 | 5 | 3% | 2% | -84% | -94% | -94% |
| EURUSD | 2909 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2883 | 10 | 3% | 1% | -68% | -95% | -95% |
| NATGAS | 2835 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2811 | 10 | 2% | 1% | -67% | -76% | -73% |
| USDJPY | 2802 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2720 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2447 | 13 | 3% | 1% | -50% | -87% | -87% |
| USDCAD | 2301 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 2014 | 7 | 3% | 1% | -68% | -86% | -86% |
| 30YRRATE | 854 | 2 | 2% | 1% | -78% | -96% | -95% |
| 5YRRATE | 816 | 3 | 3% | 1% | -66% | -95% | -96% |
| 10YRRATE | 815 | 2 | 3% | 1% | -77% | -83% | -82% |
| 2YRRATE | 732 | 4 | 3% | 2% | -49% | -69% | -68% |
| USDMXN | 629 | 3 | 2% | 1% | -55% | -82% | -81% |
| INX | 372 | 1 | 3% | 1% | -75% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49979 | 208 | 5% | 2% | -51% | -86% | -86% |
| DOWN (bought NO) | 48884 | 173 | 4% | 2% | -59% | -86% | -86% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7686 | 27 | 1% | 1% | -32% | -82% | -82% |
| 0.05–0.1% | 8709 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 14104 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 19048 | 89 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8351 | 35 | 8% | 3% | -56% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24543 | 74 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 23327 | 111 | 5% | 2% | -45% | -85% | -84% |
| Afternoon (12–6pm) | 23782 | 113 | 5% | 2% | -44% | -83% | -83% |
| Evening (6pm–12am) | 27211 | 83 | 4% | 2% | -64% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,677 |
| Time from buy to best bounce (bounced bets) | 56 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 1/1 11:14:53 AM | BRENT | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 1/1 11:13:47 AM | HYPE | UP | 73 sec | -0.298% | 0¢ | ❌ Lost | $0.00 |
| 1/1 11:13:47 AM | WTI | UP | 73 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 1/1 11:13:15 AM | NEAR | UP | 1.8 min | -0.436% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 11:13:15 AM | XRP | UP | 1.8 min | -0.186% | 0¢ | ❌ Lost | -$0.15 |
| 1/1 11:12:40 AM | BTC | UP | 2.3 min | -0.197% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 11:12:08 AM | BNB | UP | 2.9 min | -0.230% | 0¢ | ❌ Lost | $0.00 |
| 1/1 11:12:08 AM | SOL | UP | 2.9 min | -0.242% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 11:11:53 AM | DOGE | UP | 3.1 min | -0.322% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 11:11:53 AM | ETH | UP | 3.1 min | -0.193% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:59:16 AM | HYPE | UP | 43 sec | -0.133% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:59:00 AM | BRENT | DOWN | 60 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 1/1 10:57:54 AM | ZEC | UP | 2.1 min | -0.374% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:57:34 AM | BTC | UP | 2.4 min | -0.186% | 0¢ | ❌ Lost | -$0.15 |
| 1/1 10:57:34 AM | ETH | UP | 2.4 min | -0.178% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:56:26 AM | WTI | DOWN | 3.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:56:10 AM | NEAR | UP | 3.8 min | -0.827% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:55:37 AM | SOL | UP | 4.4 min | -0.304% | 2¢ | ❌ Lost | -$0.15 |
| 1/1 10:55:37 AM | XRP | UP | 4.4 min | -0.305% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:54:48 AM | BNB | UP | 5.2 min | -0.245% | 3¢ | ❌ Lost | -$0.15 |
| 1/1 10:54:48 AM | DOGE | UP | 5.2 min | -0.420% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:43:58 AM | NEAR | UP | 61 sec | -0.315% | 0¢ | ❌ Lost | $0.00 |
| 1/1 10:43:41 AM | BNB | DOWN | 78 sec | +0.045% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:43:41 AM | ETH | UP | 78 sec | -0.124% | 0¢ | ❌ Lost | $0.00 |
| 1/1 10:43:19 AM | DOGE | UP | 1.7 min | -0.127% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:43:03 AM | XRP | DOWN | 1.9 min | +0.093% | 3¢ | ❌ Lost | -$0.15 |
| 1/1 10:42:12 AM | ZEC | DOWN | 2.8 min | +0.542% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:41:56 AM | HYPE | UP | 3.0 min | -0.431% | 1¢ | ❌ Lost | -$0.15 |
| 1/1 10:29:46 AM | WTI | DOWN | 14 sec | — | 0¢ | ❌ Lost | $0.00 |
| 1/1 10:29:27 AM | HYPE | UP | 33 sec | -0.162% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
