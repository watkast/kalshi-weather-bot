# 15-Minute 1¢ Study

*Updated Wed Dec 16, 7:26 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5734 finished bets | 1% | $179.40 | +29% | +3.13¢ | $82.15 / $97.25 |

*Expect about **72 buys a day** (~$10.78/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5472 | $80.35 | +14% |
| Volatility model ≥ 2%, hold to the close | 10800 | -$75.20 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5734 | -$79.85 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 81261 | 81179 | 294 (0%) | 1.07% | -$5,685.45 (-58%) | Hold to the close: -$5,685.45 (-58%) |

*In play or awaiting result: 8. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 47586 | 4.5% | 0.4% (188) | -656% | ❌ Worse |
| Momentum model | 47586 | 4.4% | 0.4% (188) | -680% | ❌ Worse |
| Mean-reversion model | 47586 | 7.9% | 0.4% (188) | -801% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47586 | 188 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10800 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5734 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3312 | 35 | +59% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8999 | 65 | -10% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5472 | 47 | +14% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3562 | 31 | +27% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19561 | 124 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13619 | 102 | -16% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8984 | 73 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47798 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19300 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14081 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 81179 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 294 | 0% | -$5,685.45 | -58% | — |
| Sell at 2¢ | 3414 | 4% | -$8,577.81 | -88% | 47 sec |
| Sell at 3¢ | 2284 | 3% | -$8,574.69 | -87% | 49 sec |
| Sell at 5¢ | 1536 | 2% | -$8,439.05 | -86% | 63 sec |
| Sell at 10¢ | 924 | 1% | -$8,143.01 | -83% | 66 sec |
| Sell at 25¢ | 498 | 1% | -$7,523.07 | -77% | 80 sec |
| Sell at 50¢ | 313 | 0% | -$6,834.70 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4485 | 19 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 26514 | 134 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19962 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30205 | 73 | 1% | 0% | -65% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5342 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5338 | 18 | 5% | 2% | -56% | -89% | -87% |
| SOL | 5328 | 22 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5323 | 16 | 5% | 2% | -61% | -86% | -86% |
| ETH | 5316 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5313 | 25 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5283 | 17 | 4% | 2% | -59% | -88% | -88% |
| BTC | 5278 | 26 | 5% | 2% | -32% | -86% | -88% |
| NEAR | 5277 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2808 | 10 | 4% | 1% | -56% | -82% | -83% |
| GOLD | 2807 | 9 | 6% | 2% | -60% | -82% | -83% |
| SILVER | 2757 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2505 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2448 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2416 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2364 | 7 | 2% | 1% | -72% | -81% | -81% |
| USDJPY | 2342 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2333 | 11 | 3% | 1% | -56% | -79% | -79% |
| PALLADIUM | 2271 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1953 | 9 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 1835 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1455 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 666 | 2 | 3% | 1% | -72% | -81% | -80% |
| 30YRRATE | 662 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 638 | 3 | 3% | 2% | -56% | -94% | -95% |
| 2YRRATE | 604 | 4 | 3% | 1% | -38% | -63% | -63% |
| USDMXN | 279 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 238 | 1 | 3% | 1% | -61% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41163 | 159 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40016 | 135 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6565 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7286 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11512 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15368 | 68 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7052 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20362 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18640 | 84 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19723 | 90 | 4% | 2% | -46% | -86% | -86% |
| Evening (6pm–12am) | 22454 | 59 | 4% | 2% | -70% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,277 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/16 7:26:01 PM | BRENT | DOWN | 4.0 min | — | — | In play | — |
| 12/16 7:23:49 PM | WTI | DOWN | 6.2 min | — | — | In play | — |
| 12/16 7:14:54 PM | SOL | UP | 6 sec | +0.003% | 0¢ | ❌ Lost | $0.00 |
| 12/16 7:14:35 PM | ZEC | UP | 25 sec | -0.106% | 0¢ | ❌ Lost | $0.00 |
| 12/16 7:14:35 PM | NATGAS | UP | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 7:14:19 PM | HYPE | DOWN | 41 sec | +0.250% | 0¢ | ❌ Lost | -$0.15 |
| 12/16 7:13:48 PM | DOGE | UP | 71 sec | -0.221% | 0¢ | ❌ Lost | $0.00 |
| 12/16 7:13:48 PM | ETH | UP | 71 sec | -0.195% | 0¢ | ❌ Lost | $0.00 |
| 12/16 7:12:59 PM | PLATINUM | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 7:12:43 PM | BTC | UP | 2.3 min | -0.294% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 7:12:43 PM | SILVER | DOWN | 2.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 7:12:43 PM | NEAR | DOWN | 2.3 min | +0.307% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 7:12:43 PM | BNB | UP | 2.3 min | -0.290% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 7:12:24 PM | USDMXN | UP | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 7:12:24 PM | COPPER | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 7:12:24 PM | AUDUSD | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 7:11:52 PM | GOLD | DOWN | 3.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 7:11:52 PM | USDJPY | UP | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 7:09:26 PM | GBPUSD | DOWN | 5.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 7:09:26 PM | USDCAD | UP | 5.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 7:07:47 PM | EURUSD | DOWN | 7.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 6:59:52 PM | BRENT | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 6:59:36 PM | PLATINUM | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 6:59:36 PM | AUDUSD | DOWN | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 6:59:36 PM | USDCAD | UP | 24 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 6:59:20 PM | NATGAS | DOWN | 40 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 6:59:20 PM | GBPUSD | UP | 40 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 6:58:46 PM | COPPER | UP | 73 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 6:58:46 PM | USDJPY | DOWN | 73 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 6:58:46 PM | SOL | UP | 73 sec | -0.205% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
