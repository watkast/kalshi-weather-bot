# 15-Minute 1¢ Study

*Updated Wed Dec 9, 1:10 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5524 finished bets | 1% | $201.75 | +34% | +3.65¢ | $78.80 / $122.95 |

*Expect about **76 buys a day** (~$11.42/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5270 | $100.90 | +18% |
| Volatility model ≥ 2%, hold to the close | 10389 | -$28.40 | -2% |
| Volatility model ≥ 5%, sell at 50¢ | 5524 | -$57.50 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 77366 | 77296 | 278 (0%) | 1.07% | -$5,446.85 (-58%) | Hold to the close: -$5,446.85 (-58%) |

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
| Volatility model | 45525 | 4.5% | 0.4% (181) | -654% | ❌ Worse |
| Momentum model | 45525 | 4.4% | 0.4% (181) | -678% | ❌ Worse |
| Mean-reversion model | 45525 | 7.9% | 0.4% (181) | -799% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45525 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10389 | 86 | -2% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5524 | 57 | +34% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3188 | 35 | +65% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8641 | 65 | -7% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5270 | 47 | +18% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3420 | 31 | +32% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18730 | 122 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13037 | 100 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8614 | 73 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45737 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 18361 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13198 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 77296 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 278 | 0% | -$5,446.85 | -58% | — |
| Sell at 2¢ | 3227 | 4% | -$8,177.83 | -88% | 47 sec |
| Sell at 3¢ | 2162 | 3% | -$8,173.67 | -88% | 49 sec |
| Sell at 5¢ | 1451 | 2% | -$8,045.70 | -86% | 63 sec |
| Sell at 10¢ | 874 | 1% | -$7,759.91 | -83% | 65 sec |
| Sell at 25¢ | 470 | 1% | -$7,167.15 | -77% | 80 sec |
| Sell at 50¢ | 298 | 0% | -$6,515.35 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4206 | 19 | 10% | 4% | -57% | -82% | -83% |
| 2–5 min | 25170 | 125 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19088 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28819 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5113 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5105 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5096 | 21 | 5% | 2% | -46% | -87% | -86% |
| DOGE | 5094 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5088 | 23 | 5% | 2% | -42% | -86% | -85% |
| ETH | 5083 | 21 | 7% | 3% | -48% | -82% | -82% |
| BTC | 5054 | 25 | 5% | 2% | -32% | -86% | -87% |
| XRP | 5053 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5051 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2691 | 9 | 4% | 2% | -59% | -86% | -87% |
| GOLD | 2679 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2627 | 11 | 5% | 2% | -49% | -83% | -84% |
| PLATINUM | 2386 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2344 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2291 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2253 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2242 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2226 | 11 | 3% | 1% | -54% | -79% | -78% |
| PALLADIUM | 2158 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1830 | 7 | 2% | 1% | -64% | -91% | -90% |
| USDCAD | 1719 | 1 | 3% | 1% | -95% | -96% | -95% |
| BRENT | 1341 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 622 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 601 | 0 | 2% | 1% | -100% | -96% | -94% |
| 5YRRATE | 582 | 2 | 3% | 2% | -68% | -94% | -95% |
| 2YRRATE | 568 | 4 | 4% | 2% | -34% | -61% | -60% |
| INX | 208 | 1 | 3% | 1% | -55% | -94% | -96% |
| USDMXN | 191 | 0 | 1% | 1% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39241 | 145 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 38055 | 133 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6344 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7017 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 11005 | 39 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 14551 | 62 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 6805 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19210 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18025 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 18828 | 80 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 21233 | 57 | 4% | 2% | -69% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,240 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/9 12:59:49 PM | USDMXN | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:59:49 PM | GBPUSD | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:59:49 PM | INX | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:59:49 PM | BRENT | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:59:49 PM | WTI | UP | 10 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:59:33 PM | AUDUSD | DOWN | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:59:33 PM | USDJPY | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:59:17 PM | HYPE | DOWN | 42 sec | +0.114% | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:59:17 PM | BTC | DOWN | 42 sec | +0.161% | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:58:44 PM | ETH | DOWN | 76 sec | +0.404% | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:58:44 PM | GOLD | DOWN | 76 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:58:28 PM | SOL | DOWN | 1.5 min | +0.439% | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:57:57 PM | DOGE | DOWN | 2.0 min | +0.323% | 2¢ | ❌ Lost | -$0.15 |
| 12/9 12:57:57 PM | SILVER | DOWN | 2.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:56:53 PM | ZEC | DOWN | 3.1 min | +1.070% | 2¢ | ❌ Lost | -$0.15 |
| 12/9 12:56:44 PM | EURUSD | DOWN | 3.2 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/9 12:56:44 PM | COPPER | DOWN | 3.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:56:44 PM | XRP | DOWN | 3.2 min | +0.661% | 2¢ | ❌ Lost | -$0.15 |
| 12/9 12:56:28 PM | PALLADIUM | DOWN | 3.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:56:28 PM | NEAR | DOWN | 3.5 min | +1.157% | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:56:28 PM | NATGAS | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:56:28 PM | PLATINUM | DOWN | 3.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:56:12 PM | BNB | DOWN | 3.8 min | +0.616% | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:44:49 PM | BRENT | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:44:33 PM | WTI | UP | 26 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:44:17 PM | NEAR | DOWN | 43 sec | +0.464% | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:44:17 PM | ZEC | DOWN | 43 sec | +0.152% | 1¢ | ❌ Lost | -$0.15 |
| 12/9 12:43:59 PM | 30YRRATE | UP | 61 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 12:43:59 PM | DOGE | DOWN | 61 sec | +0.345% | 0¢ | ❌ Lost | $0.00 |
| 12/9 12:43:59 PM | 5YRRATE | UP | 61 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
