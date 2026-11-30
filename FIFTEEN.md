# 15-Minute 1¢ Study

*Updated Mon Nov 30, 12:21 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5244 finished bets | 1% | $201.20 | +35% | +3.84¢ | $94.85 / $106.35 |

*Expect about **83 buys a day** (~$12.38/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4960 | $104.10 | +20% |
| Volatility model ≥ 2%, hold to the close | 9764 | $2.35 | +0% |
| Momentum model ≥ 2%, hold to the close | 8116 | -$50.15 | -5% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 71542 | 71505 | 263 (0%) | 1.07% | -$4,961.15 (-57%) | Hold to the close: -$4,961.15 (-57%) |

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
| Volatility model | 42377 | 4.6% | 0.4% (171) | -664% | ❌ Worse |
| Momentum model | 42377 | 4.5% | 0.4% (171) | -686% | ❌ Worse |
| Mean-reversion model | 42377 | 7.9% | 0.4% (171) | -806% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42377 | 171 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9764 | 83 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5244 | 55 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3039 | 34 | +67% | -61% | -60% | -57% |
| Momentum model ≥ 2% | 8116 | 62 | -5% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4960 | 45 | +20% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3237 | 30 | +35% | -65% | -65% | -60% |
| Mean-reversion model ≥ 2% | 17381 | 116 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12113 | 95 | -12% | -79% | -78% | -76% |
| Mean-reversion model ≥ 10% | 8035 | 68 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42589 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 16961 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 11955 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 71505 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 263 | 0% | -$4,961.15 | -57% | — |
| Sell at 2¢ | 2933 | 4% | -$7,558.57 | -87% | 47 sec |
| Sell at 3¢ | 1978 | 3% | -$7,549.73 | -87% | 48 sec |
| Sell at 5¢ | 1335 | 2% | -$7,425.40 | -86% | 63 sec |
| Sell at 10¢ | 817 | 1% | -$7,138.88 | -83% | 65 sec |
| Sell at 25¢ | 442 | 1% | -$6,592.13 | -76% | 80 sec |
| Sell at 50¢ | 281 | 0% | -$5,976.40 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3748 | 18 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 23186 | 117 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17749 | 60 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 26809 | 68 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4770 | 22 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 4752 | 16 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4748 | 20 | 5% | 2% | -45% | -86% | -86% |
| DOGE | 4738 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4738 | 22 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4732 | 19 | 6% | 3% | -49% | -82% | -82% |
| BTC | 4710 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4702 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4699 | 16 | 4% | 2% | -56% | -88% | -88% |
| GOLD | 2500 | 8 | 5% | 2% | -61% | -83% | -84% |
| WTI | 2486 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2444 | 9 | 5% | 2% | -56% | -83% | -84% |
| PLATINUM | 2210 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2174 | 7 | 3% | 1% | -70% | -91% | -90% |
| GBPUSD | 2117 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2099 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2073 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2057 | 10 | 2% | 1% | -55% | -78% | -77% |
| PALLADIUM | 2001 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1649 | 7 | 2% | 1% | -60% | -91% | -91% |
| USDCAD | 1542 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1164 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 568 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 532 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 528 | 4 | 4% | 2% | -29% | -58% | -57% |
| 5YRRATE | 518 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 157 | 1 | 2% | 1% | -41% | -97% | -97% |
| USDMXN | 97 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36394 | 136 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35111 | 127 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6161 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6763 | 27 | 3% | 1% | -35% | -89% | -88% |
| 0.1–0.2% | 10559 | 37 | 5% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13432 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5659 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17018 | 52 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17533 | 76 | 4% | 2% | -49% | -86% | -86% |
| Evening (6pm–12am) | 19894 | 53 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,174 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 11/30 12:14:56 PM | DOGE | DOWN | 3 sec | -0.004% | 0¢ | ❌ Lost | $0.00 |
| 11/30 12:14:56 PM | GOLD | UP | 3 sec | — | 0¢ | ❌ Lost | $0.00 |
| 11/30 12:14:56 PM | BTC | DOWN | 3 sec | +0.004% | 0¢ | ❌ Lost | $0.00 |
| 11/30 12:14:56 PM | ETH | DOWN | 3 sec | +0.005% | 0¢ | ❌ Lost | $0.00 |
| 11/30 12:14:56 PM | PLATINUM | DOWN | 3 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:14:40 PM | NEAR | DOWN | 19 sec | +0.030% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 12:14:40 PM | HYPE | DOWN | 19 sec | +0.116% | 0¢ | ❌ Lost | $0.00 |
| 11/30 12:14:24 PM | SILVER | DOWN | 35 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 11/30 12:14:24 PM | NATGAS | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:14:24 PM | ZEC | DOWN | 35 sec | +0.185% | 0¢ | ❌ Lost | $0.00 |
| 11/30 12:14:24 PM | SOL | UP | 35 sec | -0.049% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 12:14:09 PM | INX | DOWN | 50 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:13:53 PM | COPPER | DOWN | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:13:53 PM | WTI | UP | 66 sec | — | 0¢ | ❌ Lost | $0.00 |
| 11/30 12:13:53 PM | XRP | DOWN | 66 sec | +0.108% | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:13:37 PM | BNB | UP | 82 sec | -0.173% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 12:13:37 PM | USDJPY | UP | 82 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:13:21 PM | GBPUSD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:13:21 PM | USDMXN | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 12:12:33 PM | PALLADIUM | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 11:59:43 AM | NATGAS | DOWN | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 11:59:27 AM | NEAR | UP | 33 sec | -0.182% | 0¢ | ❌ Lost | $0.00 |
| 11/30 11:59:27 AM | GOLD | UP | 33 sec | — | 0¢ | ❌ Lost | $0.00 |
| 11/30 11:59:27 AM | SILVER | UP | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 11:59:27 AM | 10YRRATE | UP | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 11:59:27 AM | HYPE | UP | 33 sec | -0.108% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 11:59:27 AM | ZEC | UP | 33 sec | -0.213% | 0¢ | ❌ Lost | $0.00 |
| 11/30 11:59:27 AM | INX | UP | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 11:59:08 AM | 30YRRATE | UP | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 11:59:08 AM | XRP | UP | 51 sec | -0.140% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
