# 15-Minute 1¢ Study

*Updated Fri Dec 4, 1:06 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5316 finished bets | 1% | $207.70 | +36% | +3.91¢ | $90.20 / $117.50 |

*Expect about **79 buys a day** (~$11.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5034 | $96.30 | +18% |
| Volatility model ≥ 2%, hold to the close | 9900 | $0.30 | +0% |
| Volatility model ≥ 5%, sell at 50¢ | 5316 | -$51.05 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 72911 | 72860 | 268 (0%) | 1.07% | -$5,059.90 (-57%) | Hold to the close: -$5,059.90 (-57%) |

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
| Volatility model | 42967 | 4.6% | 0.4% (172) | -666% | ❌ Worse |
| Momentum model | 42967 | 4.5% | 0.4% (172) | -689% | ❌ Worse |
| Mean-reversion model | 42967 | 7.9% | 0.4% (172) | -809% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42967 | 172 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9900 | 84 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5316 | 56 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3078 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8241 | 62 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5034 | 45 | +18% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3283 | 30 | +33% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17629 | 117 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12290 | 96 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8156 | 69 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43179 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17366 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12315 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 72860 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 268 | 0% | -$5,059.90 | -57% | — |
| Sell at 2¢ | 2995 | 4% | -$7,711.20 | -88% | 47 sec |
| Sell at 3¢ | 2021 | 3% | -$7,701.71 | -87% | 49 sec |
| Sell at 5¢ | 1364 | 2% | -$7,575.30 | -86% | 63 sec |
| Sell at 10¢ | 833 | 1% | -$7,286.67 | -83% | 65 sec |
| Sell at 25¢ | 448 | 1% | -$6,727.02 | -76% | 80 sec |
| Sell at 50¢ | 286 | 0% | -$6,083.40 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3854 | 18 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 23617 | 119 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 18076 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27300 | 70 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4836 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4816 | 16 | 5% | 2% | -57% | -89% | -88% |
| SOL | 4813 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4804 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4803 | 22 | 5% | 2% | -41% | -86% | -85% |
| ETH | 4798 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4774 | 25 | 5% | 2% | -28% | -86% | -88% |
| NEAR | 4769 | 19 | 5% | 2% | -48% | -86% | -86% |
| XRP | 4766 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2552 | 9 | 5% | 2% | -57% | -83% | -84% |
| WTI | 2543 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2497 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2264 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2224 | 7 | 2% | 1% | -71% | -92% | -91% |
| GBPUSD | 2159 | 8 | 3% | 1% | -65% | -96% | -95% |
| COPPER | 2143 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2123 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2099 | 11 | 3% | 1% | -51% | -78% | -77% |
| PALLADIUM | 2052 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1705 | 7 | 2% | 1% | -62% | -91% | -90% |
| USDCAD | 1592 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1216 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 592 | 2 | 3% | 1% | -68% | -79% | -77% |
| 30YRRATE | 555 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 542 | 4 | 4% | 2% | -31% | -59% | -58% |
| 5YRRATE | 538 | 2 | 4% | 2% | -65% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 124 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37066 | 139 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35794 | 129 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6227 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6833 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10683 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13629 | 59 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 5792 | 25 | 7% | 3% | -55% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18125 | 55 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20028 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,128 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/4 12:59:56 AM | NATGAS | DOWN | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:59:56 AM | PALLADIUM | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:59:56 AM | WTI | UP | 4 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/4 12:59:39 AM | SILVER | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:59:21 AM | 2YRRATE | UP | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:59:21 AM | BRENT | DOWN | 38 sec | — | 47¢ | ✅ Won | $13.85 |
| 12/4 12:59:05 AM | 5YRRATE | UP | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:59:05 AM | USDMXN | DOWN | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:59:05 AM | GOLD | UP | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:58:49 AM | ETH | UP | 70 sec | -0.195% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:58:49 AM | AUDUSD | UP | 70 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:58:33 AM | 10YRRATE | UP | 87 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:57:58 AM | ZEC | DOWN | 2.0 min | +0.925% | 2¢ | ❌ Lost | $0.00 |
| 12/4 12:57:58 AM | NEAR | DOWN | 2.0 min | +0.856% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:56:38 AM | HYPE | DOWN | 3.4 min | +1.378% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:55:44 AM | SOL | UP | 4.3 min | -0.831% | 11¢ | ❌ Lost | -$0.15 |
| 12/4 12:55:13 AM | DOGE | UP | 4.8 min | -1.240% | 4¢ | ❌ Lost | -$0.15 |
| 12/4 12:55:13 AM | COPPER | UP | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:54:39 AM | 30YRRATE | UP | 5.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:54:39 AM | BNB | UP | 5.3 min | -1.044% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:54:39 AM | BTC | UP | 5.3 min | -1.600% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:54:23 AM | XRP | UP | 5.6 min | -1.315% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:44:46 AM | WTI | UP | 13 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/4 12:44:46 AM | BRENT | UP | 13 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:44:30 AM | PLATINUM | DOWN | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:44:11 AM | GOLD | UP | 48 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:44:11 AM | EURUSD | DOWN | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:43:55 AM | XRP | UP | 64 sec | -0.357% | 0¢ | ❌ Lost | $0.00 |
| 12/4 12:43:55 AM | BNB | UP | 64 sec | -0.274% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:43:39 AM | BTC | UP | 80 sec | -0.422% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
