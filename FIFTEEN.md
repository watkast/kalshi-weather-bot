# 15-Minute 1¢ Study

*Updated Thu Dec 17, 5:48 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5792 finished bets | 1% | $187.10 | +30% | +3.23¢ | $93.45 / $93.65 |

*Expect about **72 buys a day** (~$10.76/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5524 | $102.35 | +18% |
| Volatility model ≥ 2%, hold to the close | 10911 | -$45.80 | -4% |
| Momentum model ≥ 2%, hold to the close | 9087 | -$72.95 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 82604 | 82524 | 302 (0%) | 1.07% | -$5,741.75 (-58%) | Hold to the close: -$5,741.75 (-58%) |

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
| Volatility model | 48186 | 4.5% | 0.4% (193) | -647% | ❌ Worse |
| Momentum model | 48186 | 4.4% | 0.4% (193) | -670% | ❌ Worse |
| Mean-reversion model | 48186 | 7.9% | 0.4% (193) | -792% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48186 | 193 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10911 | 89 | -4% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5792 | 58 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3344 | 36 | +62% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9087 | 68 | -7% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5524 | 49 | +18% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3597 | 32 | +30% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19812 | 126 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13802 | 104 | -16% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 9099 | 75 | -6% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48398 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19649 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14477 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 82524 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 302 | 0% | -$5,741.75 | -58% | — |
| Sell at 2¢ | 3482 | 4% | -$8,714.43 | -87% | 47 sec |
| Sell at 3¢ | 2331 | 3% | -$8,710.66 | -87% | 49 sec |
| Sell at 5¢ | 1565 | 2% | -$8,574.50 | -86% | 63 sec |
| Sell at 10¢ | 938 | 1% | -$8,264.97 | -83% | 65 sec |
| Sell at 25¢ | 506 | 1% | -$7,636.89 | -77% | 80 sec |
| Sell at 50¢ | 319 | 0% | -$6,934.50 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4614 | 19 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 26931 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20229 | 71 | 3% | 2% | -61% | -92% | -92% |
| Under 1 min | 30737 | 78 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5411 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5405 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5395 | 22 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5389 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5383 | 22 | 7% | 3% | -48% | -82% | -82% |
| BNB | 5378 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5351 | 18 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5343 | 21 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5343 | 26 | 5% | 2% | -33% | -86% | -88% |
| GOLD | 2859 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2853 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2808 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2543 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2493 | 7 | 3% | 1% | -74% | -92% | -91% |
| GBPUSD | 2469 | 9 | 3% | 1% | -66% | -95% | -95% |
| COPPER | 2406 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2388 | 6 | 2% | 1% | -77% | -96% | -95% |
| NATGAS | 2376 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2310 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2003 | 10 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 1883 | 4 | 3% | 1% | -80% | -90% | -90% |
| BRENT | 1494 | 2 | 2% | 1% | -88% | -96% | -96% |
| 10YRRATE | 689 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 685 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 664 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 622 | 4 | 3% | 1% | -40% | -64% | -64% |
| USDMXN | 324 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 257 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41789 | 163 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40735 | 139 | 4% | 2% | -61% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6616 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7361 | 32 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 11654 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15590 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7162 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20149 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 22712 | 60 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,252 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 5:44:49 PM | XRP | DOWN | 10 sec | -0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/17 5:44:33 PM | GOLD | DOWN | 26 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 5:44:33 PM | DOGE | UP | 26 sec | -0.141% | 0¢ | ❌ Lost | $0.00 |
| 12/17 5:44:17 PM | NATGAS | DOWN | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:44:17 PM | HYPE | UP | 42 sec | -0.198% | 0¢ | ❌ Lost | $0.00 |
| 12/17 5:44:17 PM | COPPER | DOWN | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:44:01 PM | BNB | UP | 59 sec | -0.244% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:44:01 PM | ETH | UP | 59 sec | -0.141% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:44:01 PM | BTC | UP | 59 sec | -0.164% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:43:43 PM | USDMXN | UP | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:43:27 PM | SOL | UP | 1.5 min | -0.189% | 2¢ | ❌ Lost | -$0.15 |
| 12/17 5:43:27 PM | NEAR | UP | 1.5 min | -0.332% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:43:11 PM | EURUSD | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:41:49 PM | WTI | DOWN | 3.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 5:41:49 PM | USDJPY | UP | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:41:32 PM | AUDUSD | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:41:16 PM | GBPUSD | DOWN | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:41:16 PM | ZEC | UP | 3.7 min | -0.689% | 2¢ | ❌ Lost | -$0.15 |
| 12/17 5:38:33 PM | USDCAD | UP | 6.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:29:55 PM | BTC | DOWN | 4 sec | +0.104% | 0¢ | ❌ Lost | $0.00 |
| 12/17 5:29:55 PM | HYPE | UP | 4 sec | -0.000% | 0¢ | ❌ Lost | $0.00 |
| 12/17 5:29:37 PM | XRP | DOWN | 23 sec | +0.052% | 0¢ | ❌ Lost | $0.00 |
| 12/17 5:29:37 PM | WTI | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:29:37 PM | EURUSD | UP | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:29:37 PM | BNB | UP | 23 sec | -0.093% | 0¢ | ❌ Lost | $0.00 |
| 12/17 5:29:21 PM | ETH | UP | 39 sec | -0.137% | 0¢ | ❌ Lost | $0.00 |
| 12/17 5:29:21 PM | ZEC | DOWN | 39 sec | +0.127% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:29:21 PM | USDMXN | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 5:29:05 PM | DOGE | DOWN | 55 sec | +0.169% | 0¢ | ❌ Lost | $0.00 |
| 12/17 5:29:05 PM | SOL | UP | 55 sec | -0.202% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
