# 15-Minute 1¢ Study

*Updated Sat Dec 5, 11:55 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5372 finished bets | 1% | $215.25 | +37% | +4.01¢ | $86.60 / $128.65 |

*Expect about **78 buys a day** (~$11.68/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5111 | $101.15 | +19% |
| Volatility model ≥ 2%, hold to the close | 10062 | $7.75 | +1% |
| Volatility model ≥ 5%, sell at 50¢ | 5372 | -$44.00 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 74425 | 74373 | 271 (0%) | 1.07% | -$5,196.85 (-58%) | Hold to the close: -$5,196.85 (-58%) |

*In play or awaiting result: 7. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 44028 | 4.5% | 0.4% (175) | -657% | ❌ Worse |
| Momentum model | 44028 | 4.4% | 0.4% (175) | -681% | ❌ Worse |
| Mean-reversion model | 44028 | 7.9% | 0.4% (175) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44028 | 175 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10062 | 86 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5372 | 57 | +37% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3105 | 35 | +68% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8386 | 63 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5111 | 46 | +19% | -74% | -73% | -69% |
| Momentum model ≥ 10% | 3323 | 31 | +35% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18057 | 119 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12569 | 98 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8321 | 71 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44240 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 17615 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12518 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 74373 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 271 | 0% | -$5,196.85 | -58% | — |
| Sell at 2¢ | 3086 | 4% | -$7,866.49 | -87% | 47 sec |
| Sell at 3¢ | 2068 | 3% | -$7,862.33 | -87% | 49 sec |
| Sell at 5¢ | 1394 | 2% | -$7,734.75 | -86% | 63 sec |
| Sell at 10¢ | 842 | 1% | -$7,453.83 | -83% | 65 sec |
| Sell at 25¢ | 455 | 1% | -$6,882.80 | -77% | 80 sec |
| Sell at 50¢ | 290 | 0% | -$6,235.35 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3979 | 19 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 24188 | 120 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18406 | 61 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 27787 | 71 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4953 | 23 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 4935 | 17 | 4% | 2% | -55% | -89% | -88% |
| SOL | 4931 | 20 | 5% | 2% | -47% | -86% | -86% |
| DOGE | 4923 | 14 | 5% | 2% | -63% | -86% | -86% |
| BNB | 4922 | 22 | 5% | 2% | -43% | -86% | -86% |
| ETH | 4915 | 19 | 7% | 3% | -51% | -82% | -82% |
| BTC | 4889 | 25 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 4887 | 20 | 5% | 2% | -46% | -86% | -86% |
| XRP | 4885 | 17 | 4% | 2% | -56% | -88% | -88% |
| WTI | 2590 | 9 | 4% | 2% | -57% | -86% | -87% |
| GOLD | 2579 | 9 | 5% | 2% | -57% | -83% | -84% |
| SILVER | 2526 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2292 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2248 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2183 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2168 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2151 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2129 | 11 | 2% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2077 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1730 | 7 | 2% | 1% | -62% | -91% | -91% |
| USDCAD | 1619 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1254 | 2 | 2% | 1% | -85% | -96% | -96% |
| 10YRRATE | 606 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 553 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 549 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 174 | 1 | 3% | 1% | -46% | -94% | -96% |
| USDMXN | 139 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37849 | 140 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36524 | 131 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6251 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6877 | 29 | 3% | 1% | -31% | -89% | -88% |
| 0.1–0.2% | 10767 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13939 | 59 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6391 | 27 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18584 | 56 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17317 | 82 | 4% | 2% | -46% | -86% | -85% |
| Afternoon (12–6pm) | 18076 | 76 | 4% | 2% | -50% | -87% | -86% |
| Evening (6pm–12am) | 20396 | 57 | 4% | 2% | -68% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,241 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/5 11:55:23 PM | ZEC | DOWN | 4.6 min | +0.848% | — | In play | — |
| 12/5 11:44:28 PM | DOGE | UP | 32 sec | -0.053% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 11:42:48 PM | NEAR | UP | 2.2 min | -0.634% | 91¢ | ✅ Won | $13.85 |
| 12/5 11:42:16 PM | ETH | UP | 2.7 min | -0.377% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 11:42:01 PM | BTC | UP | 3.0 min | -0.545% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 11:42:01 PM | SOL | UP | 3.0 min | -0.430% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 11:40:56 PM | HYPE | UP | 4.0 min | -0.579% | 2¢ | ❌ Lost | -$0.15 |
| 12/5 11:40:37 PM | BNB | UP | 4.4 min | -0.436% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 11:40:37 PM | ZEC | UP | 4.4 min | -1.430% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 11:29:49 PM | HYPE | DOWN | 10 sec | +0.022% | 0¢ | ❌ Lost | $0.00 |
| 12/5 11:29:49 PM | NEAR | DOWN | 10 sec | -0.067% | 0¢ | ❌ Lost | $0.00 |
| 12/5 11:29:49 PM | BNB | UP | 10 sec | -0.057% | 0¢ | ❌ Lost | $0.00 |
| 12/5 11:29:49 PM | ZEC | UP | 10 sec | -0.159% | 0¢ | ❌ Lost | $0.00 |
| 12/5 11:29:17 PM | BTC | UP | 43 sec | -0.143% | 0¢ | ❌ Lost | $0.00 |
| 12/5 11:28:58 PM | SOL | UP | 62 sec | -0.235% | 0¢ | ❌ Lost | -$0.15 |
| 12/5 11:28:11 PM | ETH | DOWN | 1.8 min | +0.195% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 11:28:11 PM | XRP | DOWN | 1.8 min | +0.284% | 1¢ | ❌ Lost | $0.00 |
| 12/5 11:27:22 PM | DOGE | DOWN | 2.6 min | +0.336% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 11:14:40 PM | HYPE | DOWN | 20 sec | +0.170% | 0¢ | ❌ Lost | $0.00 |
| 12/5 11:14:40 PM | BNB | DOWN | 20 sec | +0.050% | 0¢ | ❌ Lost | $0.00 |
| 12/5 11:14:40 PM | BTC | DOWN | 20 sec | +0.053% | 0¢ | ❌ Lost | $0.00 |
| 12/5 11:14:40 PM | XRP | UP | 20 sec | -0.041% | 0¢ | ❌ Lost | -$0.15 |
| 12/5 11:14:25 PM | DOGE | DOWN | 34 sec | +0.128% | 0¢ | ❌ Lost | $0.00 |
| 12/5 11:14:25 PM | ETH | DOWN | 34 sec | +0.139% | 0¢ | ❌ Lost | $0.00 |
| 12/5 11:14:25 PM | SOL | DOWN | 34 sec | +0.189% | 0¢ | ❌ Lost | $0.00 |
| 12/5 11:12:52 PM | NEAR | UP | 2.1 min | -0.579% | 0¢ | ❌ Lost | $0.00 |
| 12/5 11:12:52 PM | ZEC | UP | 2.1 min | -0.481% | 1¢ | ❌ Lost | -$0.15 |
| 12/5 10:59:28 PM | BNB | UP | 31 sec | -0.073% | 0¢ | ❌ Lost | -$0.15 |
| 12/5 10:59:12 PM | SOL | UP | 48 sec | -0.178% | 0¢ | ❌ Lost | $0.00 |
| 12/5 10:59:12 PM | BTC | UP | 48 sec | -0.119% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
