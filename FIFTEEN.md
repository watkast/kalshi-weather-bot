# 15-Minute 1¢ Study

*Updated Fri Dec 4, 1:41 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5327 finished bets | 1% | $206.50 | +36% | +3.88¢ | $89.60 / $116.90 |

*Expect about **79 buys a day** (~$11.83/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5048 | $94.65 | +18% |
| Volatility model ≥ 2%, hold to the close | 9945 | $8.45 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5327 | -$52.25 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 73559 | 73498 | 269 (0%) | 1.07% | -$5,127.35 (-58%) | Hold to the close: -$5,127.35 (-58%) |

*In play or awaiting result: 16. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 43245 | 4.6% | 0.4% (173) | -663% | ❌ Worse |
| Momentum model | 43245 | 4.5% | 0.4% (173) | -686% | ❌ Worse |
| Mean-reversion model | 43245 | 7.9% | 0.4% (173) | -806% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 43245 | 173 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9945 | 85 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5327 | 56 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3084 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8278 | 62 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5048 | 45 | +18% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3291 | 30 | +33% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17737 | 118 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12368 | 97 | -12% | -79% | -78% | -76% |
| Mean-reversion model ≥ 10% | 8204 | 70 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43457 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17549 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12492 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 73498 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 269 | 0% | -$5,127.35 | -58% | — |
| Sell at 2¢ | 3029 | 4% | -$7,783.81 | -88% | 47 sec |
| Sell at 3¢ | 2039 | 3% | -$7,776.14 | -87% | 49 sec |
| Sell at 5¢ | 1377 | 2% | -$7,648.30 | -86% | 63 sec |
| Sell at 10¢ | 835 | 1% | -$7,365.50 | -83% | 65 sec |
| Sell at 25¢ | 449 | 1% | -$6,805.16 | -77% | 80 sec |
| Sell at 50¢ | 287 | 0% | -$6,158.10 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3923 | 19 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 23817 | 119 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18218 | 61 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 27527 | 70 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4866 | 22 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 4848 | 17 | 5% | 2% | -54% | -89% | -88% |
| SOL | 4843 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4836 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4835 | 22 | 5% | 2% | -42% | -86% | -86% |
| ETH | 4829 | 19 | 7% | 3% | -50% | -82% | -82% |
| BTC | 4803 | 25 | 5% | 2% | -28% | -86% | -88% |
| NEAR | 4799 | 19 | 5% | 2% | -48% | -86% | -86% |
| XRP | 4798 | 17 | 4% | 2% | -55% | -88% | -88% |
| GOLD | 2574 | 9 | 5% | 2% | -57% | -83% | -84% |
| WTI | 2570 | 9 | 4% | 2% | -57% | -86% | -87% |
| SILVER | 2521 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2289 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2245 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2181 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2165 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2147 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2118 | 11 | 3% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2073 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1727 | 7 | 2% | 1% | -62% | -91% | -91% |
| USDCAD | 1614 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1239 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 605 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 552 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 548 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 172 | 1 | 2% | 1% | -46% | -96% | -97% |
| USDMXN | 135 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37408 | 139 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36090 | 130 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6230 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6846 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10712 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13725 | 59 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 5929 | 26 | 7% | 3% | -54% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18494 | 56 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17211 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17765 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20028 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,110 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/4 1:40:38 PM | INX | DOWN | 4.3 min | — | — | In play | — |
| 12/4 1:40:38 PM | BTC | DOWN | 4.3 min | +1.440% | — | In play | — |
| 12/4 1:39:50 PM | DOGE | DOWN | 5.2 min | +1.368% | — | In play | — |
| 12/4 1:39:34 PM | PLATINUM | DOWN | 5.4 min | — | — | In play | — |
| 12/4 1:39:07 PM | XRP | DOWN | 5.9 min | +1.377% | — | In play | — |
| 12/4 1:37:10 PM | HYPE | DOWN | 7.8 min | +2.597% | — | In play | — |
| 12/4 1:36:48 PM | SOL | DOWN | 8.2 min | +2.075% | — | In play | — |
| 12/4 1:36:32 PM | NEAR | DOWN | 8.5 min | +2.713% | — | In play | — |
| 12/4 1:36:18 PM | ETH | DOWN | 8.7 min | +1.581% | — | In play | — |
| 12/4 1:35:47 PM | ZEC | DOWN | 9.2 min | +4.125% | — | In play | — |
| 12/4 1:29:55 PM | WTI | DOWN | 5 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/4 1:29:39 PM | GOLD | UP | 20 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/4 1:29:23 PM | NATGAS | UP | 36 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:29:07 PM | PLATINUM | UP | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:28:35 PM | GBPUSD | UP | 84 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:28:19 PM | INX | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:28:19 PM | EURUSD | DOWN | 1.7 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/4 1:28:05 PM | XRP | UP | 1.9 min | -0.572% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:28:05 PM | ZEC | UP | 1.9 min | -1.194% | 0¢ | ❌ Lost | $0.00 |
| 12/4 1:28:05 PM | SILVER | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:27:49 PM | PALLADIUM | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:27:49 PM | HYPE | UP | 2.2 min | -1.155% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:27:34 PM | BNB | UP | 2.4 min | -0.808% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:27:34 PM | BTC | UP | 2.4 min | -0.692% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:26:35 PM | ETH | UP | 3.4 min | -0.960% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:26:16 PM | NEAR | UP | 3.7 min | -1.477% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 1:25:28 PM | COPPER | UP | 4.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:24:37 PM | DOGE | UP | 5.4 min | -1.174% | 2¢ | ❌ Lost | -$0.15 |
| 12/4 1:24:21 PM | USDJPY | UP | 5.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 1:24:21 PM | SOL | UP | 5.7 min | -1.470% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
