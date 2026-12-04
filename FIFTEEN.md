# 15-Minute 1¢ Study

*Updated Fri Dec 4, 12:17 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5327 finished bets | 1% | $206.50 | +36% | +3.88¢ | $89.60 / $116.90 |

*Expect about **79 buys a day** (~$11.84/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5048 | $94.65 | +18% |
| Volatility model ≥ 2%, hold to the close | 9940 | $9.20 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5327 | -$52.25 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 73452 | 73401 | 269 (0%) | 1.07% | -$5,114.45 (-58%) | Hold to the close: -$5,114.45 (-58%) |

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
| Volatility model | 43202 | 4.6% | 0.4% (173) | -663% | ❌ Worse |
| Momentum model | 43202 | 4.5% | 0.4% (173) | -687% | ❌ Worse |
| Mean-reversion model | 43202 | 7.9% | 0.4% (173) | -806% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 43202 | 173 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9940 | 85 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5327 | 56 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3084 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8273 | 62 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5048 | 45 | +18% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3291 | 30 | +33% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17719 | 118 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12357 | 97 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8196 | 70 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43414 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17519 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12468 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 73401 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 269 | 0% | -$5,114.45 | -58% | — |
| Sell at 2¢ | 3022 | 4% | -$7,772.73 | -88% | 47 sec |
| Sell at 3¢ | 2035 | 3% | -$7,764.80 | -87% | 49 sec |
| Sell at 5¢ | 1374 | 2% | -$7,637.35 | -86% | 63 sec |
| Sell at 10¢ | 835 | 1% | -$7,352.60 | -83% | 65 sec |
| Sell at 25¢ | 449 | 1% | -$6,792.26 | -76% | 80 sec |
| Sell at 50¢ | 287 | 0% | -$6,145.20 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3917 | 19 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 23782 | 119 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18189 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27500 | 70 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4862 | 22 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 4843 | 17 | 5% | 2% | -54% | -89% | -88% |
| SOL | 4838 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4831 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4830 | 22 | 5% | 2% | -42% | -86% | -86% |
| ETH | 4824 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4798 | 25 | 5% | 2% | -28% | -86% | -88% |
| NEAR | 4795 | 19 | 5% | 2% | -48% | -86% | -86% |
| XRP | 4793 | 17 | 4% | 2% | -55% | -88% | -88% |
| GOLD | 2572 | 9 | 5% | 2% | -57% | -83% | -84% |
| WTI | 2565 | 9 | 4% | 2% | -57% | -86% | -87% |
| SILVER | 2517 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2284 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2244 | 7 | 2% | 1% | -71% | -92% | -91% |
| GBPUSD | 2178 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2162 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2144 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2114 | 11 | 3% | 1% | -51% | -78% | -78% |
| PALLADIUM | 2069 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1726 | 7 | 2% | 1% | -62% | -91% | -91% |
| USDCAD | 1611 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1236 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 603 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 563 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 551 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 546 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 168 | 1 | 2% | 1% | -44% | -96% | -97% |
| USDMXN | 134 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37332 | 139 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36069 | 130 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6230 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6846 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10711 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13708 | 59 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 5904 | 26 | 7% | 3% | -54% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18494 | 56 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17211 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17668 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20028 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,110 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/4 12:14:51 PM | USDCAD | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:14:17 PM | 5YRRATE | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:14:17 PM | 2YRRATE | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:14:17 PM | AUDUSD | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:13:45 PM | INX | DOWN | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:13:45 PM | 10YRRATE | DOWN | 75 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:13:11 PM | COPPER | DOWN | 1.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:04 PM | XRP | DOWN | 2.9 min | +0.707% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:04 PM | USDJPY | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:11:16 PM | SOL | DOWN | 3.7 min | +0.735% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:10:58 PM | BTC | DOWN | 4.0 min | +1.067% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:10:10 PM | PALLADIUM | DOWN | 4.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:10:10 PM | DOGE | DOWN | 4.8 min | +0.654% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:10:10 PM | SILVER | DOWN | 4.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:10:10 PM | PLATINUM | DOWN | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:09:54 PM | ZEC | DOWN | 5.1 min | +2.243% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:09:54 PM | GOLD | DOWN | 5.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:09:38 PM | BNB | DOWN | 5.4 min | +1.000% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:09:08 PM | NEAR | DOWN | 5.9 min | +1.747% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:08:53 PM | HYPE | DOWN | 6.1 min | +1.616% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:08:53 PM | ETH | DOWN | 6.1 min | +0.977% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 11:59:49 AM | BRENT | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 11:59:49 AM | ZEC | DOWN | 10 sec | +0.239% | 0¢ | ❌ Lost | $0.00 |
| 12/4 11:59:49 AM | 30YRRATE | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 11:59:49 AM | PLATINUM | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 11:59:33 AM | WTI | DOWN | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 11:59:15 AM | NATGAS | DOWN | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 11:58:59 AM | ETH | UP | 61 sec | -0.429% | 0¢ | ❌ Lost | $0.00 |
| 12/4 11:58:59 AM | NEAR | UP | 61 sec | -0.611% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 11:58:43 AM | AUDUSD | DOWN | 77 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
