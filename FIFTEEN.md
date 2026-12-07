# 15-Minute 1¢ Study

*Updated Mon Dec 7, 1:21 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5425 finished bets | 1% | $210.15 | +36% | +3.87¢ | $84.20 / $125.95 |

*Expect about **77 buys a day** (~$11.62/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5169 | $95.30 | +17% |
| Volatility model ≥ 2%, hold to the close | 10182 | -$6.65 | -1% |
| Volatility model ≥ 5%, sell at 50¢ | 5425 | -$49.10 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 75413 | 75362 | 274 (0%) | 1.07% | -$5,269.75 (-58%) | Hold to the close: -$5,269.75 (-58%) |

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
| Volatility model | 44661 | 4.5% | 0.4% (178) | -654% | ❌ Worse |
| Momentum model | 44661 | 4.4% | 0.4% (178) | -677% | ❌ Worse |
| Mean-reversion model | 44661 | 7.9% | 0.4% (178) | -798% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44661 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10182 | 86 | -1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5425 | 57 | +36% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3130 | 35 | +68% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8489 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5169 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3356 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18309 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12732 | 99 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8420 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44873 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17831 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12658 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 75362 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,269.75 | -58% | — |
| Sell at 2¢ | 3125 | 4% | -$7,971.25 | -88% | 47 sec |
| Sell at 3¢ | 2090 | 3% | -$7,968.65 | -88% | 49 sec |
| Sell at 5¢ | 1406 | 2% | -$7,841.85 | -86% | 63 sec |
| Sell at 10¢ | 850 | 1% | -$7,558.25 | -83% | 65 sec |
| Sell at 25¢ | 462 | 1% | -$6,974.53 | -77% | 80 sec |
| Sell at 50¢ | 295 | 0% | -$6,316.50 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4046 | 19 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 24552 | 121 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18633 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 28118 | 71 | 1% | 0% | -63% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5020 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5007 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5001 | 20 | 4% | 2% | -48% | -86% | -86% |
| DOGE | 4995 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 4993 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4986 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4960 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 4956 | 17 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 4955 | 20 | 5% | 2% | -47% | -86% | -86% |
| WTI | 2617 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2605 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2553 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2321 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2273 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2212 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2192 | 6 | 2% | 1% | -74% | -80% | -80% |
| USDJPY | 2171 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2159 | 11 | 3% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2104 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1756 | 7 | 2% | 1% | -63% | -91% | -91% |
| USDCAD | 1645 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1280 | 2 | 2% | 1% | -85% | -96% | -97% |
| 10YRRATE | 606 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 554 | 4 | 4% | 2% | -33% | -60% | -59% |
| 5YRRATE | 549 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 174 | 1 | 3% | 1% | -46% | -94% | -96% |
| USDMXN | 152 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38326 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37036 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6286 | 25 | 2% | 1% | -26% | -79% | -79% |
| 0.05–0.1% | 6920 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10853 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14189 | 61 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6610 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18735 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17509 | 82 | 4% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 18273 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20845 | 57 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,290 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/7 1:14:49 AM | USDJPY | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 1:14:49 AM | 2YRRATE | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 1:14:15 AM | NATGAS | UP | 44 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/7 1:13:23 AM | NEAR | DOWN | 1.6 min | +0.422% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 1:12:51 AM | HYPE | DOWN | 2.1 min | +0.397% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 1:12:36 AM | PALLADIUM | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 1:12:36 AM | BNB | DOWN | 2.4 min | +0.313% | 0¢ | ❌ Lost | $0.00 |
| 12/7 1:12:02 AM | DOGE | DOWN | 3.0 min | +0.312% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 1:11:30 AM | ETH | DOWN | 3.5 min | +0.402% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 1:11:30 AM | XRP | DOWN | 3.5 min | +0.418% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 1:11:30 AM | AUDUSD | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 1:10:45 AM | BTC | DOWN | 4.2 min | +0.496% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 1:10:09 AM | COPPER | DOWN | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 1:10:09 AM | SOL | DOWN | 4.8 min | +0.563% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 1:09:02 AM | GBPUSD | DOWN | 6.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 1:09:02 AM | PLATINUM | DOWN | 6.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 1:09:02 AM | SILVER | DOWN | 6.0 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/7 1:08:28 AM | ZEC | DOWN | 6.5 min | +1.554% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 1:08:12 AM | EURUSD | DOWN | 6.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 1:07:27 AM | GOLD | DOWN | 7.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/7 1:06:29 AM | USDCAD | UP | 8.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:59:35 AM | NEAR | DOWN | 25 sec | +0.161% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:59:15 AM | PLATINUM | UP | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:59:15 AM | XRP | UP | 45 sec | -0.076% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:58:59 AM | USDJPY | UP | 61 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:58:59 AM | GOLD | UP | 61 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:58:59 AM | SOL | DOWN | 61 sec | +0.135% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:58:43 AM | BTC | DOWN | 77 sec | +0.169% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:58:28 AM | HYPE | DOWN | 1.5 min | +0.273% | 79¢ | ❌ Lost | $0.00 |
| 12/7 12:58:08 AM | PALLADIUM | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
