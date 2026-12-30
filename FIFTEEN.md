# 15-Minute 1¢ Study

*Updated Wed Dec 30, 9:06 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6813 finished bets | 1% | $145.65 | +20% | +2.14¢ | $109.75 / $35.90 |

*Expect about **73 buys a day** (~$10.95/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6426 | $64.60 | +10% |
| Momentum model ≥ 2%, hold to the close | 10560 | -$113.60 | -10% |
| Volatility model ≥ 2%, hold to the close | 12824 | -$119.35 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 96815 | 96726 | 365 (0%) | 1.07% | -$6,534.65 (-56%) | Hold to the close: -$6,534.65 (-56%) |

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
| Volatility model | 56461 | 4.5% | 0.4% (229) | -640% | ❌ Worse |
| Momentum model | 56461 | 4.4% | 0.4% (229) | -663% | ❌ Worse |
| Mean-reversion model | 56461 | 7.9% | 0.4% (229) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56461 | 229 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12824 | 100 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6813 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3948 | 39 | +48% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10560 | 77 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6426 | 53 | +10% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4178 | 35 | +23% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23325 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16299 | 119 | -19% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10759 | 85 | -10% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56720 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22833 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17173 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 96726 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 365 | 0% | -$6,534.65 | -56% | — |
| Sell at 2¢ | 4194 | 4% | -$10,106.21 | -87% | 47 sec |
| Sell at 3¢ | 2816 | 3% | -$10,084.41 | -87% | 49 sec |
| Sell at 5¢ | 1867 | 2% | -$9,913.10 | -85% | 63 sec |
| Sell at 10¢ | 1101 | 1% | -$9,516.34 | -82% | 66 sec |
| Sell at 25¢ | 597 | 1% | -$8,772.58 | -75% | 81 sec |
| Sell at 50¢ | 378 | 0% | -$7,903.15 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5729 | 24 | 11% | 4% | -60% | -82% | -83% |
| 2–5 min | 31810 | 160 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23314 | 88 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35857 | 93 | 1% | 0% | -62% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6333 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6327 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6323 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6313 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6310 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6306 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6275 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6270 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6263 | 23 | 5% | 2% | -51% | -86% | -86% |
| WTI | 3322 | 12 | 4% | 2% | -54% | -79% | -80% |
| GOLD | 3258 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3194 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2923 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2860 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2834 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2775 | 12 | 3% | 1% | -60% | -78% | -78% |
| COPPER | 2755 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2755 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2667 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2391 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2250 | 5 | 3% | 1% | -79% | -91% | -91% |
| BRENT | 1939 | 5 | 2% | 1% | -76% | -86% | -86% |
| 30YRRATE | 831 | 2 | 2% | 1% | -78% | -96% | -94% |
| 10YRRATE | 800 | 2 | 3% | 1% | -77% | -83% | -82% |
| 5YRRATE | 795 | 3 | 3% | 2% | -65% | -95% | -96% |
| 2YRRATE | 714 | 4 | 3% | 1% | -48% | -69% | -68% |
| USDMXN | 590 | 2 | 2% | 1% | -68% | -81% | -81% |
| INX | 353 | 1 | 3% | 1% | -74% | -96% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48910 | 200 | 5% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47816 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7577 | 27 | 1% | 1% | -31% | -82% | -82% |
| 0.05–0.1% | 8559 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13782 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18569 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8171 | 33 | 7% | 3% | -58% | -85% | -86% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24339 | 71 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22444 | 102 | 5% | 2% | -48% | -87% | -86% |
| Afternoon (12–6pm) | 23389 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26554 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,601 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/30 8:59:45 AM | GBPUSD | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 8:59:45 AM | INX | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 8:59:45 AM | NATGAS | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 8:59:45 AM | USDJPY | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 8:59:45 AM | WTI | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 8:59:13 AM | AUDUSD | DOWN | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 8:58:51 AM | EURUSD | DOWN | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 8:58:51 AM | USDCAD | UP | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 8:58:19 AM | XRP | DOWN | 1.7 min | +0.227% | 2¢ | ❌ Lost | $0.00 |
| 12/30 8:58:04 AM | USDMXN | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 8:57:28 AM | NEAR | DOWN | 2.5 min | +0.623% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 8:57:12 AM | ZEC | DOWN | 2.8 min | +0.644% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 8:56:56 AM | GOLD | UP | 3.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/30 8:55:59 AM | BNB | DOWN | 4.0 min | +0.229% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 8:55:59 AM | BTC | DOWN | 4.0 min | +0.428% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 8:55:59 AM | DOGE | DOWN | 4.0 min | +0.315% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 8:55:59 AM | ETH | DOWN | 4.0 min | +0.420% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 8:55:59 AM | SOL | DOWN | 4.0 min | +0.433% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 8:51:53 AM | HYPE | DOWN | 8.1 min | +0.827% | 1¢ | ❌ Lost | -$0.15 |
| 12/30 8:44:57 AM | 5YRRATE | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 8:44:57 AM | EURUSD | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 8:44:57 AM | PLATINUM | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 8:44:07 AM | 2YRRATE | UP | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 8:43:51 AM | NEAR | UP | 68 sec | -0.811% | 0¢ | ❌ Lost | $0.00 |
| 12/30 8:43:35 AM | BTC | UP | 85 sec | -0.316% | 0¢ | ❌ Lost | $0.00 |
| 12/30 8:43:35 AM | USDJPY | DOWN | 85 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 8:43:17 AM | COPPER | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/30 8:43:17 AM | HYPE | UP | 1.7 min | -0.446% | 0¢ | ❌ Lost | $0.00 |
| 12/30 8:43:01 AM | GBPUSD | DOWN | 2.0 min | — | 5¢ | ❌ Lost | -$0.15 |
| 12/30 8:43:01 AM | GOLD | UP | 2.0 min | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
