# 15-Minute 1¢ Study

*Updated Wed Dec 9, 1:11 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5509 finished bets | 1% | $203.85 | +34% | +3.70¢ | $79.40 / $124.45 |

*Expect about **76 buys a day** (~$11.47/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5261 | $102.10 | +18% |
| Volatility model ≥ 2%, hold to the close | 10360 | -$24.35 | -2% |
| Volatility model ≥ 5%, sell at 50¢ | 5509 | -$55.40 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 77082 | 77023 | 277 (0%) | 1.07% | -$5,425.75 (-58%) | Hold to the close: -$5,425.75 (-58%) |

*In play or awaiting result: 14. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 45412 | 4.5% | 0.4% (181) | -655% | ❌ Worse |
| Momentum model | 45412 | 4.4% | 0.4% (181) | -679% | ❌ Worse |
| Mean-reversion model | 45412 | 7.9% | 0.4% (181) | -798% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45412 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10360 | 86 | -2% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5509 | 57 | +34% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3183 | 35 | +65% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8623 | 65 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5261 | 47 | +18% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3417 | 31 | +32% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18666 | 122 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12988 | 100 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8583 | 73 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45624 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 18284 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13115 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 77023 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 277 | 0% | -$5,425.75 | -58% | — |
| Sell at 2¢ | 3212 | 4% | -$8,146.63 | -88% | 47 sec |
| Sell at 3¢ | 2153 | 3% | -$8,142.08 | -88% | 49 sec |
| Sell at 5¢ | 1446 | 2% | -$8,013.85 | -86% | 63 sec |
| Sell at 10¢ | 872 | 1% | -$7,727.43 | -83% | 65 sec |
| Sell at 25¢ | 470 | 1% | -$7,146.05 | -77% | 80 sec |
| Sell at 50¢ | 298 | 0% | -$6,494.25 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4165 | 19 | 10% | 4% | -57% | -82% | -83% |
| 2–5 min | 25077 | 124 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19033 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28735 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5103 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5092 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5083 | 21 | 5% | 2% | -46% | -87% | -86% |
| DOGE | 5081 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5075 | 23 | 5% | 2% | -41% | -86% | -85% |
| ETH | 5070 | 21 | 7% | 3% | -47% | -82% | -82% |
| BTC | 5041 | 25 | 5% | 2% | -32% | -86% | -87% |
| XRP | 5040 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5039 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2682 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2668 | 9 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 2617 | 10 | 5% | 2% | -54% | -83% | -84% |
| PLATINUM | 2376 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2336 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2282 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2243 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2230 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2219 | 11 | 3% | 1% | -54% | -79% | -78% |
| PALLADIUM | 2147 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1821 | 7 | 2% | 1% | -64% | -91% | -90% |
| USDCAD | 1711 | 1 | 2% | 1% | -95% | -96% | -96% |
| BRENT | 1332 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 616 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 597 | 0 | 3% | 1% | -100% | -96% | -94% |
| 5YRRATE | 574 | 2 | 3% | 2% | -67% | -94% | -95% |
| 2YRRATE | 563 | 4 | 4% | 2% | -34% | -61% | -60% |
| INX | 201 | 1 | 3% | 1% | -54% | -95% | -96% |
| USDMXN | 184 | 0 | 1% | 1% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39113 | 145 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37910 | 132 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6339 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7008 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10990 | 39 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 14506 | 62 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 6766 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19139 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17922 | 82 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 18729 | 80 | 4% | 2% | -49% | -87% | -87% |
| Evening (6pm–12am) | 21233 | 57 | 4% | 2% | -69% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,246 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/9 1:11:35 AM | PALLADIUM | UP | 3.4 min | — | — | In play | — |
| 12/9 1:11:17 AM | SOL | UP | 3.7 min | -0.469% | — | In play | — |
| 12/9 1:11:17 AM | ZEC | UP | 3.7 min | -0.894% | — | In play | — |
| 12/9 1:11:17 AM | ETH | UP | 3.7 min | -0.447% | — | In play | — |
| 12/9 1:10:45 AM | GOLD | UP | 4.2 min | — | — | In play | — |
| 12/9 1:10:45 AM | DOGE | UP | 4.2 min | -0.403% | — | In play | — |
| 12/9 1:10:29 AM | NEAR | UP | 4.5 min | -0.856% | — | In play | — |
| 12/9 1:10:09 AM | SILVER | UP | 4.8 min | — | — | In play | — |
| 12/9 12:59:57 AM | 30YRRATE | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:59:57 AM | 5YRRATE | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:59:57 AM | WTI | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:59:57 AM | PALLADIUM | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:59:57 AM | USDCAD | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:59:39 AM | SILVER | DOWN | 20 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:59:23 AM | HYPE | UP | 36 sec | -0.186% | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:59:23 AM | BTC | UP | 36 sec | -0.077% | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:59:23 AM | ETH | UP | 36 sec | -0.099% | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:59:07 AM | SOL | UP | 52 sec | -0.098% | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:58:51 AM | BNB | UP | 69 sec | -0.266% | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:58:51 AM | AUDUSD | DOWN | 69 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:58:51 AM | NEAR | UP | 69 sec | -0.414% | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:58:51 AM | DOGE | UP | 69 sec | -0.203% | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:58:17 AM | ZEC | UP | 1.7 min | -0.390% | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:58:17 AM | XRP | UP | 1.7 min | -0.238% | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:58:01 AM | BRENT | UP | 2.0 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/9 12:57:25 AM | NATGAS | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:56:38 AM | EURUSD | DOWN | 3.4 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/9 12:56:18 AM | USDJPY | UP | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:55:32 AM | GBPUSD | DOWN | 4.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:55:32 AM | GOLD | DOWN | 4.5 min | — | 2¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
