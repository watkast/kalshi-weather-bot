# 15-Minute 1¢ Study

*Updated Wed Dec 16, 1:37 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5727 finished bets | 1% | $180.30 | +29% | +3.15¢ | $82.45 / $97.85 |

*Expect about **72 buys a day** (~$10.80/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5457 | $82.00 | +14% |
| Volatility model ≥ 2%, hold to the close | 10774 | -$71.90 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5727 | -$78.95 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 81001 | 80921 | 289 (0%) | 1.07% | -$5,723.80 (-59%) | Hold to the close: -$5,723.80 (-59%) |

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
| Volatility model | 47461 | 4.5% | 0.4% (183) | -668% | ❌ Worse |
| Momentum model | 47461 | 4.4% | 0.4% (183) | -691% | ❌ Worse |
| Mean-reversion model | 47461 | 7.9% | 0.4% (183) | -816% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47461 | 183 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10774 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5727 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3309 | 35 | +59% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8971 | 65 | -10% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5457 | 47 | +14% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3553 | 31 | +28% | -67% | -67% | -62% |
| Mean-reversion model ≥ 2% | 19517 | 122 | -31% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13593 | 100 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 8969 | 73 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47673 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19228 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14020 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 80921 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 289 | 0% | -$5,723.80 | -59% | — |
| Sell at 2¢ | 3397 | 4% | -$8,550.58 | -88% | 47 sec |
| Sell at 3¢ | 2272 | 3% | -$8,547.72 | -87% | 49 sec |
| Sell at 5¢ | 1530 | 2% | -$8,411.30 | -86% | 63 sec |
| Sell at 10¢ | 918 | 1% | -$8,119.22 | -83% | 66 sec |
| Sell at 25¢ | 492 | 1% | -$7,511.28 | -77% | 80 sec |
| Sell at 50¢ | 307 | 0% | -$6,843.55 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4458 | 19 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 26437 | 129 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 19906 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30107 | 73 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5329 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5323 | 17 | 5% | 2% | -58% | -89% | -87% |
| SOL | 5313 | 21 | 4% | 2% | -48% | -87% | -87% |
| DOGE | 5308 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5303 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5300 | 24 | 5% | 2% | -41% | -86% | -86% |
| XRP | 5270 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5264 | 25 | 5% | 2% | -34% | -86% | -88% |
| NEAR | 5263 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2800 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2795 | 9 | 6% | 2% | -60% | -82% | -84% |
| SILVER | 2746 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2496 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2437 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2406 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2356 | 7 | 2% | 1% | -72% | -81% | -81% |
| USDJPY | 2336 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2322 | 11 | 3% | 1% | -56% | -79% | -79% |
| PALLADIUM | 2265 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1942 | 9 | 2% | 1% | -57% | -91% | -91% |
| USDCAD | 1825 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1448 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 665 | 2 | 3% | 1% | -72% | -80% | -80% |
| 30YRRATE | 661 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 637 | 3 | 3% | 2% | -56% | -94% | -95% |
| 2YRRATE | 603 | 4 | 3% | 1% | -38% | -63% | -63% |
| USDMXN | 271 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 237 | 1 | 3% | 1% | -61% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41046 | 154 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 39875 | 135 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6556 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7278 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11484 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15310 | 63 | 7% | 3% | -52% | -85% | -85% |
| Over 0.5% | 7030 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20362 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18640 | 84 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19565 | 85 | 4% | 2% | -49% | -86% | -86% |
| Evening (6pm–12am) | 22354 | 59 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,276 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/16 1:29:39 PM | BTC | DOWN | 20 sec | +0.114% | 0¢ | ❌ Lost | $0.00 |
| 12/16 1:29:39 PM | INX | DOWN | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:29:39 PM | 30YRRATE | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:29:21 PM | USDMXN | UP | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:29:21 PM | NEAR | UP | 38 sec | -0.234% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 1:29:21 PM | SOL | UP | 38 sec | -0.113% | 0¢ | ❌ Lost | $0.00 |
| 12/16 1:29:05 PM | BNB | UP | 54 sec | -0.124% | 0¢ | ❌ Lost | $0.00 |
| 12/16 1:28:33 PM | XRP | UP | 87 sec | -0.137% | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:28:33 PM | ZEC | UP | 87 sec | -0.402% | 0¢ | ❌ Lost | $0.00 |
| 12/16 1:28:15 PM | USDJPY | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:27:27 PM | PALLADIUM | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:27:27 PM | DOGE | UP | 2.5 min | -0.353% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 1:27:27 PM | USDCAD | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:27:07 PM | COPPER | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:27:07 PM | AUDUSD | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:25:44 PM | GBPUSD | DOWN | 4.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:25:44 PM | GOLD | DOWN | 4.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 1:25:12 PM | PLATINUM | DOWN | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:25:12 PM | SILVER | DOWN | 4.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 1:14:39 PM | 5YRRATE | DOWN | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:14:39 PM | NATGAS | DOWN | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:14:39 PM | 30YRRATE | DOWN | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:14:21 PM | 10YRRATE | DOWN | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:14:21 PM | HYPE | DOWN | 39 sec | +0.174% | 0¢ | ❌ Lost | $0.00 |
| 12/16 1:14:21 PM | XRP | DOWN | 39 sec | +0.082% | 0¢ | ❌ Lost | $0.00 |
| 12/16 1:14:05 PM | DOGE | DOWN | 55 sec | +0.252% | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:13:49 PM | PLATINUM | UP | 71 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 1:13:49 PM | GOLD | UP | 71 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 1:13:49 PM | ETH | DOWN | 71 sec | +0.115% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 1:13:13 PM | SOL | DOWN | 1.8 min | +0.235% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
