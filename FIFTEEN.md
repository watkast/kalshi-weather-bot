# 15-Minute 1¢ Study

*Updated Wed Dec 16, 11:08 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5743 finished bets | 1% | $178.20 | +29% | +3.10¢ | $81.85 / $96.35 |

*Expect about **72 buys a day** (~$10.78/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5479 | $79.45 | +14% |
| Volatility model ≥ 2%, hold to the close | 10813 | -$76.85 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5743 | -$81.05 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 81445 | 81365 | 295 (0%) | 1.07% | -$5,695.75 (-58%) | Hold to the close: -$5,695.75 (-58%) |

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
| Volatility model | 47673 | 4.5% | 0.4% (189) | -655% | ❌ Worse |
| Momentum model | 47673 | 4.4% | 0.4% (189) | -679% | ❌ Worse |
| Mean-reversion model | 47673 | 7.9% | 0.4% (189) | -800% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47673 | 189 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10813 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5743 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3318 | 35 | +59% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9010 | 65 | -10% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5479 | 47 | +14% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3566 | 31 | +27% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19594 | 124 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13645 | 102 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 9001 | 73 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47885 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19357 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14123 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 81365 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 295 | 0% | -$5,695.75 | -58% | — |
| Sell at 2¢ | 3423 | 4% | -$8,599.77 | -88% | 47 sec |
| Sell at 3¢ | 2291 | 3% | -$8,596.26 | -87% | 49 sec |
| Sell at 5¢ | 1538 | 2% | -$8,462.05 | -86% | 63 sec |
| Sell at 10¢ | 926 | 1% | -$8,164.69 | -83% | 66 sec |
| Sell at 25¢ | 499 | 1% | -$7,544.06 | -77% | 80 sec |
| Sell at 50¢ | 314 | 0% | -$6,852.25 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4494 | 19 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 26586 | 134 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19994 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30278 | 74 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5352 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5349 | 19 | 5% | 2% | -53% | -89% | -87% |
| SOL | 5337 | 22 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5333 | 16 | 5% | 2% | -61% | -86% | -86% |
| ETH | 5326 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5322 | 25 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5293 | 17 | 4% | 2% | -59% | -88% | -88% |
| BTC | 5287 | 26 | 5% | 2% | -32% | -86% | -87% |
| NEAR | 5286 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2814 | 10 | 4% | 1% | -56% | -82% | -83% |
| GOLD | 2814 | 9 | 6% | 2% | -61% | -82% | -83% |
| SILVER | 2764 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2514 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2453 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2426 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2371 | 7 | 2% | 1% | -72% | -81% | -81% |
| USDJPY | 2348 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2340 | 11 | 3% | 1% | -56% | -79% | -79% |
| PALLADIUM | 2280 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1961 | 9 | 2% | 1% | -57% | -91% | -90% |
| USDCAD | 1842 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1460 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 666 | 2 | 3% | 1% | -72% | -81% | -80% |
| 30YRRATE | 662 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 638 | 3 | 3% | 2% | -56% | -94% | -95% |
| 2YRRATE | 604 | 4 | 3% | 1% | -38% | -63% | -63% |
| USDMXN | 285 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 238 | 1 | 3% | 1% | -61% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41245 | 159 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40120 | 136 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6569 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7295 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11539 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15410 | 68 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7057 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20362 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18640 | 84 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19723 | 90 | 4% | 2% | -46% | -86% | -86% |
| Evening (6pm–12am) | 22640 | 60 | 4% | 2% | -69% | -90% | -89% |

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
| 12/16 10:59:45 PM | NATGAS | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:59:45 PM | BTC | DOWN | 15 sec | +0.005% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 10:59:45 PM | NEAR | DOWN | 15 sec | -0.121% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 10:59:45 PM | PALLADIUM | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:59:30 PM | SILVER | UP | 29 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/16 10:59:30 PM | PLATINUM | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:59:30 PM | GOLD | UP | 29 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/16 10:59:30 PM | DOGE | DOWN | 29 sec | +0.073% | 0¢ | ❌ Lost | $0.00 |
| 12/16 10:59:30 PM | HYPE | DOWN | 29 sec | +0.076% | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:59:10 PM | EURUSD | UP | 50 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:59:10 PM | BNB | UP | 50 sec | -0.092% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 10:58:38 PM | USDCAD | DOWN | 82 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:58:23 PM | XRP | DOWN | 1.6 min | +0.107% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 10:58:23 PM | ZEC | DOWN | 1.6 min | +0.178% | 0¢ | ❌ Lost | $0.00 |
| 12/16 10:58:23 PM | ETH | UP | 1.6 min | -0.185% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 10:57:15 PM | GBPUSD | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 10:55:00 PM | AUDUSD | UP | 5.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 9:29:56 PM | PALLADIUM | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:29:56 PM | PLATINUM | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:29:40 PM | USDJPY | DOWN | 19 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:29:07 PM | XRP | DOWN | 52 sec | +0.081% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 9:29:07 PM | EURUSD | UP | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:28:35 PM | NEAR | DOWN | 84 sec | +0.079% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 9:27:40 PM | AUDUSD | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:27:40 PM | USDMXN | DOWN | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:27:24 PM | HYPE | UP | 2.6 min | -0.405% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 9:26:33 PM | GBPUSD | UP | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:26:33 PM | USDCAD | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:26:17 PM | DOGE | DOWN | 3.7 min | +0.357% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 9:26:17 PM | BTC | DOWN | 3.7 min | +0.283% | 4¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
