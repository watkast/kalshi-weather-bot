# 15-Minute 1¢ Study

*Updated Tue Dec 8, 4:19 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5475 finished bets | 1% | $206.25 | +35% | +3.77¢ | $81.05 / $125.20 |

*Expect about **76 buys a day** (~$11.46/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5229 | $104.20 | +19% |
| Volatility model ≥ 2%, hold to the close | 10305 | -$19.25 | -2% |
| Volatility model ≥ 5%, sell at 50¢ | 5475 | -$53.00 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 76710 | 76659 | 277 (0%) | 1.07% | -$5,383.15 (-58%) | Hold to the close: -$5,383.15 (-58%) |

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
| Volatility model | 45247 | 4.5% | 0.4% (181) | -652% | ❌ Worse |
| Momentum model | 45247 | 4.4% | 0.4% (181) | -676% | ❌ Worse |
| Mean-reversion model | 45247 | 7.9% | 0.4% (181) | -795% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45247 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10305 | 86 | -2% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5475 | 57 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3162 | 35 | +66% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8582 | 65 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5229 | 47 | +19% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3394 | 31 | +33% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18570 | 122 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12911 | 100 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8529 | 73 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45459 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 18174 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13026 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 76659 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 277 | 0% | -$5,383.15 | -58% | — |
| Sell at 2¢ | 3192 | 4% | -$8,109.23 | -88% | 47 sec |
| Sell at 3¢ | 2139 | 3% | -$8,104.94 | -88% | 49 sec |
| Sell at 5¢ | 1434 | 2% | -$7,979.05 | -86% | 63 sec |
| Sell at 10¢ | 865 | 1% | -$7,694.00 | -83% | 65 sec |
| Sell at 25¢ | 468 | 1% | -$7,110.07 | -77% | 80 sec |
| Sell at 50¢ | 298 | 0% | -$6,451.65 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4135 | 19 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 24953 | 124 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18951 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28607 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5085 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5073 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 5066 | 21 | 5% | 2% | -46% | -87% | -86% |
| DOGE | 5062 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5057 | 23 | 5% | 2% | -41% | -86% | -85% |
| ETH | 5051 | 21 | 7% | 3% | -47% | -82% | -82% |
| BTC | 5023 | 25 | 5% | 2% | -31% | -86% | -88% |
| XRP | 5022 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5020 | 20 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2667 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2655 | 9 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 2599 | 10 | 5% | 2% | -54% | -83% | -84% |
| PLATINUM | 2362 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2320 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2266 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2232 | 6 | 2% | 1% | -75% | -80% | -80% |
| USDJPY | 2216 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2203 | 11 | 2% | 1% | -53% | -79% | -78% |
| PALLADIUM | 2136 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1808 | 7 | 2% | 1% | -64% | -91% | -91% |
| USDCAD | 1694 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1320 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 616 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 596 | 0 | 3% | 1% | -100% | -96% | -94% |
| 5YRRATE | 573 | 2 | 3% | 2% | -67% | -94% | -95% |
| 2YRRATE | 563 | 4 | 4% | 2% | -34% | -61% | -60% |
| INX | 201 | 1 | 3% | 1% | -54% | -95% | -96% |
| USDMXN | 173 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38957 | 145 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 37702 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6326 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 6982 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10953 | 39 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 14438 | 62 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6745 | 28 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19055 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17922 | 82 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 18697 | 80 | 4% | 2% | -49% | -87% | -87% |
| Evening (6pm–12am) | 20985 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,250 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/8 4:14:52 PM | WTI | DOWN | 7 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/8 4:14:52 PM | ETH | UP | 7 sec | -0.040% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 4:14:52 PM | BTC | UP | 7 sec | -0.063% | 0¢ | ❌ Lost | $0.00 |
| 12/8 4:14:33 PM | XRP | UP | 26 sec | -0.063% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 4:14:17 PM | SOL | DOWN | 42 sec | +0.048% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 4:14:01 PM | DOGE | DOWN | 58 sec | +0.105% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 4:13:45 PM | NEAR | DOWN | 75 sec | +0.125% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 4:13:09 PM | BNB | UP | 1.8 min | -0.141% | 7¢ | ❌ Lost | -$0.15 |
| 12/8 4:12:53 PM | ZEC | DOWN | 2.1 min | +0.583% | 0¢ | ❌ Lost | $0.00 |
| 12/8 4:12:53 PM | NATGAS | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 4:12:37 PM | HYPE | DOWN | 2.4 min | +0.300% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 4:12:18 PM | BRENT | UP | 2.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 3:59:51 PM | BNB | DOWN | 8 sec | -0.029% | 0¢ | ❌ Lost | $0.00 |
| 12/8 3:59:51 PM | SOL | DOWN | 8 sec | -0.017% | 0¢ | ❌ Lost | $0.00 |
| 12/8 3:59:51 PM | USDJPY | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 3:59:31 PM | EURUSD | UP | 29 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 3:59:31 PM | USDCAD | DOWN | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 3:59:31 PM | AUDUSD | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 3:59:15 PM | DOGE | DOWN | 45 sec | +0.029% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 3:59:15 PM | NEAR | DOWN | 45 sec | +0.061% | 0¢ | ❌ Lost | $0.00 |
| 12/8 3:59:15 PM | ETH | UP | 45 sec | -0.077% | 0¢ | ❌ Lost | $0.00 |
| 12/8 3:58:59 PM | ZEC | DOWN | 61 sec | +0.236% | 0¢ | ❌ Lost | $0.00 |
| 12/8 3:58:44 PM | HYPE | DOWN | 75 sec | +0.135% | 0¢ | ❌ Lost | $0.00 |
| 12/8 3:57:44 PM | XRP | UP | 2.3 min | -0.114% | 4¢ | ❌ Lost | $0.00 |
| 12/8 3:44:44 PM | USDCAD | DOWN | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/8 3:44:25 PM | BNB | DOWN | 34 sec | -0.009% | 0¢ | ❌ Lost | $0.00 |
| 12/8 3:44:25 PM | NEAR | DOWN | 34 sec | -0.034% | 1¢ | ❌ Lost | -$0.15 |
| 12/8 3:43:53 PM | AUDUSD | UP | 67 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/8 3:43:17 PM | DOGE | DOWN | 1.7 min | +0.171% | 0¢ | ❌ Lost | -$0.15 |
| 12/8 3:43:01 PM | ZEC | DOWN | 2.0 min | +0.277% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
