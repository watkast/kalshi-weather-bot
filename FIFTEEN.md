# 15-Minute 1¢ Study

*Updated Mon Dec 7, 12:37 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5436 finished bets | 1% | $208.80 | +35% | +3.84¢ | $83.45 / $125.35 |

*Expect about **77 buys a day** (~$11.56/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5180 | $94.25 | +17% |
| Volatility model ≥ 2%, hold to the close | 10220 | -$11.45 | -1% |
| Volatility model ≥ 5%, sell at 50¢ | 5436 | -$50.45 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 75849 | 75798 | 274 (0%) | 1.07% | -$5,324.05 (-58%) | Hold to the close: -$5,324.05 (-58%) |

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
| Volatility model | 44841 | 4.5% | 0.4% (178) | -654% | ❌ Worse |
| Momentum model | 44841 | 4.4% | 0.4% (178) | -677% | ❌ Worse |
| Mean-reversion model | 44841 | 7.9% | 0.4% (178) | -798% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44841 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10220 | 86 | -1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5436 | 57 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3135 | 35 | +67% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8514 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5180 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3361 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18397 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12788 | 99 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8450 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45053 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17952 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12793 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 75798 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,324.05 | -58% | — |
| Sell at 2¢ | 3145 | 4% | -$8,020.35 | -88% | 47 sec |
| Sell at 3¢ | 2103 | 3% | -$8,017.88 | -88% | 49 sec |
| Sell at 5¢ | 1415 | 2% | -$7,890.30 | -86% | 63 sec |
| Sell at 10¢ | 856 | 1% | -$7,604.69 | -83% | 65 sec |
| Sell at 25¢ | 463 | 1% | -$7,025.52 | -77% | 80 sec |
| Sell at 50¢ | 295 | 0% | -$6,370.80 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4084 | 19 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 24702 | 121 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 18752 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 28247 | 71 | 1% | 0% | -63% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5039 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 5028 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5021 | 20 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 5015 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 5013 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 5005 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4979 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 4977 | 17 | 4% | 2% | -56% | -88% | -88% |
| NEAR | 4976 | 20 | 5% | 2% | -47% | -86% | -86% |
| WTI | 2636 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2622 | 9 | 5% | 2% | -58% | -83% | -84% |
| SILVER | 2570 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2334 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2290 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2230 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2207 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2186 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2173 | 11 | 3% | 1% | -53% | -78% | -78% |
| PALLADIUM | 2115 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1773 | 7 | 2% | 1% | -63% | -91% | -91% |
| USDCAD | 1662 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1295 | 2 | 2% | 1% | -86% | -97% | -97% |
| 10YRRATE | 613 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 578 | 0 | 3% | 1% | -100% | -96% | -94% |
| 2YRRATE | 559 | 4 | 4% | 2% | -33% | -60% | -60% |
| 5YRRATE | 558 | 2 | 3% | 2% | -67% | -94% | -95% |
| INX | 188 | 1 | 3% | 1% | -50% | -94% | -96% |
| USDMXN | 156 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38542 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37256 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6293 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 6925 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10869 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14268 | 61 | 7% | 3% | -51% | -86% | -86% |
| Over 0.5% | 6683 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18787 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17848 | 82 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 18318 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20845 | 57 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,267 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/7 12:29:53 PM | COPPER | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:29:53 PM | SILVER | UP | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:29:53 PM | USDCAD | DOWN | 6 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:29:37 PM | DOGE | DOWN | 22 sec | +0.055% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:29:37 PM | XRP | DOWN | 22 sec | +0.038% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:29:37 PM | SOL | DOWN | 22 sec | +0.025% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:29:21 PM | BNB | DOWN | 39 sec | -0.038% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:29:21 PM | ZEC | DOWN | 39 sec | +0.283% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:29:21 PM | GBPUSD | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:29:21 PM | HYPE | DOWN | 39 sec | +0.025% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:29:21 PM | 5YRRATE | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:29:21 PM | 30YRRATE | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:28:44 PM | USDJPY | UP | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:28:44 PM | NATGAS | UP | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:28:28 PM | INX | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:27:06 PM | WTI | UP | 2.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:27:06 PM | AUDUSD | UP | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:27:06 PM | BRENT | UP | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:26:19 PM | ETH | UP | 3.7 min | -0.497% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:25:32 PM | NEAR | DOWN | 4.5 min | +1.095% | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:14:56 PM | HYPE | DOWN | 4 sec | -0.022% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:14:21 PM | XRP | DOWN | 38 sec | +0.114% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:14:21 PM | BNB | UP | 38 sec | -0.053% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:14:21 PM | GBPUSD | UP | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:14:21 PM | BRENT | DOWN | 38 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:14:05 PM | ZEC | DOWN | 54 sec | +0.305% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:14:05 PM | PALLADIUM | DOWN | 54 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/7 12:14:05 PM | ETH | DOWN | 54 sec | +0.180% | 0¢ | ❌ Lost | $0.00 |
| 12/7 12:13:48 PM | DOGE | DOWN | 71 sec | +0.209% | 1¢ | ❌ Lost | -$0.15 |
| 12/7 12:13:48 PM | SOL | UP | 71 sec | -0.245% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
