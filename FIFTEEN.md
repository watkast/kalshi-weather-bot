# 15-Minute 1¢ Study

*Updated Tue Dec 1, 12:51 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5255 finished bets | 1% | $200.30 | +35% | +3.81¢ | $94.55 / $105.75 |

*Expect about **82 buys a day** (~$12.31/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4969 | $103.35 | +20% |
| Volatility model ≥ 2%, hold to the close | 9780 | $0.70 | +0% |
| Momentum model ≥ 2%, hold to the close | 8134 | -$51.80 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 71734 | 71697 | 263 (0%) | 1.07% | -$4,984.25 (-58%) | Hold to the close: -$4,984.25 (-58%) |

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
| Volatility model | 42465 | 4.6% | 0.4% (171) | -666% | ❌ Worse |
| Momentum model | 42465 | 4.5% | 0.4% (171) | -688% | ❌ Worse |
| Mean-reversion model | 42465 | 7.9% | 0.4% (171) | -808% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42465 | 171 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9780 | 83 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5255 | 55 | +35% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3046 | 34 | +66% | -61% | -60% | -56% |
| Momentum model ≥ 2% | 8134 | 62 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4969 | 45 | +20% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3244 | 30 | +34% | -65% | -64% | -60% |
| Mean-reversion model ≥ 2% | 17415 | 116 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12137 | 95 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8051 | 68 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42677 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17014 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12006 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 71697 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 263 | 0% | -$4,984.25 | -58% | — |
| Sell at 2¢ | 2939 | 4% | -$7,580.11 | -87% | 47 sec |
| Sell at 3¢ | 1981 | 3% | -$7,571.66 | -87% | 49 sec |
| Sell at 5¢ | 1336 | 2% | -$7,447.85 | -86% | 63 sec |
| Sell at 10¢ | 817 | 1% | -$7,161.98 | -83% | 65 sec |
| Sell at 25¢ | 442 | 1% | -$6,615.23 | -76% | 80 sec |
| Sell at 50¢ | 281 | 0% | -$5,999.50 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3762 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23236 | 117 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17793 | 60 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 26893 | 68 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4779 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4762 | 16 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4758 | 20 | 5% | 2% | -45% | -86% | -86% |
| BNB | 4748 | 22 | 5% | 2% | -41% | -86% | -86% |
| DOGE | 4747 | 14 | 5% | 2% | -62% | -86% | -86% |
| ETH | 4742 | 19 | 6% | 3% | -49% | -82% | -82% |
| BTC | 4720 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4712 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4709 | 16 | 4% | 2% | -57% | -88% | -88% |
| GOLD | 2507 | 8 | 5% | 2% | -61% | -83% | -84% |
| WTI | 2495 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2451 | 9 | 5% | 2% | -56% | -83% | -84% |
| PLATINUM | 2217 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2181 | 7 | 3% | 1% | -70% | -91% | -90% |
| GBPUSD | 2123 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2104 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2080 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2060 | 10 | 2% | 1% | -55% | -78% | -77% |
| PALLADIUM | 2009 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1658 | 7 | 2% | 1% | -61% | -91% | -90% |
| USDCAD | 1550 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1171 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 570 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 534 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 530 | 4 | 4% | 2% | -30% | -58% | -57% |
| 5YRRATE | 519 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 100 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36486 | 136 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35211 | 127 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6170 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6780 | 27 | 3% | 1% | -36% | -89% | -88% |
| 0.1–0.2% | 10587 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13456 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5669 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17076 | 52 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 19914 | 53 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,172 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/1 12:44:48 AM | PALLADIUM | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 12:44:28 AM | USDCAD | UP | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 12:44:28 AM | XRP | DOWN | 32 sec | +0.042% | 0¢ | ❌ Lost | $0.00 |
| 12/1 12:44:12 AM | NEAR | DOWN | 48 sec | -0.052% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 12:44:12 AM | DOGE | DOWN | 48 sec | +0.061% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 12:43:56 AM | ETH | DOWN | 64 sec | +0.105% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 12:43:56 AM | ZEC | DOWN | 64 sec | +0.290% | 0¢ | ❌ Lost | $0.00 |
| 12/1 12:43:41 AM | BNB | DOWN | 78 sec | +0.089% | 0¢ | ❌ Lost | -$0.15 |
| 12/1 12:43:25 AM | SOL | DOWN | 1.6 min | +0.109% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 12:43:25 AM | BTC | DOWN | 1.6 min | +0.132% | 0¢ | ❌ Lost | -$0.15 |
| 12/1 12:43:09 AM | WTI | UP | 1.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/1 12:43:09 AM | BRENT | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 12:42:53 AM | HYPE | DOWN | 2.1 min | +0.322% | 1¢ | ❌ Lost | -$0.15 |
| 12/1 12:42:21 AM | AUDUSD | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 12:42:21 AM | COPPER | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 12:42:21 AM | USDMXN | UP | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 12:42:05 AM | PLATINUM | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 12:41:10 AM | GBPUSD | DOWN | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 12:40:22 AM | SILVER | DOWN | 4.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/1 12:40:03 AM | GOLD | DOWN | 4.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/1 12:38:25 AM | EURUSD | DOWN | 6.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 12:29:49 AM | WTI | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 12:29:49 AM | HYPE | DOWN | 11 sec | +0.086% | 0¢ | ❌ Lost | $0.00 |
| 12/1 12:29:49 AM | ZEC | DOWN | 11 sec | +0.096% | 0¢ | ❌ Lost | $0.00 |
| 12/1 12:29:34 AM | SOL | UP | 25 sec | -0.067% | 0¢ | ❌ Lost | $0.00 |
| 12/1 12:29:34 AM | NEAR | DOWN | 25 sec | -0.012% | 0¢ | ❌ Lost | $0.00 |
| 12/1 12:29:00 AM | AUDUSD | DOWN | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/1 12:29:00 AM | XRP | DOWN | 59 sec | +0.105% | 0¢ | ❌ Lost | -$0.15 |
| 12/1 12:29:00 AM | ETH | UP | 59 sec | -0.110% | 0¢ | ❌ Lost | $0.00 |
| 12/1 12:28:28 AM | BTC | UP | 1.5 min | -0.171% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
