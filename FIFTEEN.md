# 15-Minute 1¢ Study

*Updated Thu Dec 31, 4:08 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6881 finished bets | 1% | $138.75 | +19% | +2.02¢ | $119.55 / $19.20 |

*Expect about **73 buys a day** (~$10.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6495 | $71.55 | +10% |
| Momentum model ≥ 2%, hold to the close | 10685 | -$113.85 | -9% |
| Volatility model ≥ 2%, hold to the close | 12993 | -$126.35 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 98387 | 98296 | 378 (0%) | 1.07% | -$6,546.45 (-55%) | Hold to the close: -$6,546.45 (-55%) |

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
| Volatility model | 57192 | 4.4% | 0.4% (231) | -638% | ❌ Worse |
| Momentum model | 57192 | 4.3% | 0.4% (231) | -661% | ❌ Worse |
| Mean-reversion model | 57192 | 7.9% | 0.4% (231) | -784% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 57192 | 231 | -47% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12993 | 101 | -8% | -78% | -77% | -74% |
| Volatility model ≥ 5% | 6881 | 63 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3977 | 39 | +47% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10685 | 78 | -9% | -80% | -79% | -77% |
| Momentum model ≥ 5% | 6495 | 54 | +10% | -76% | -76% | -73% |
| Momentum model ≥ 10% | 4213 | 35 | +22% | -70% | -70% | -67% |
| Mean-reversion model ≥ 2% | 23663 | 146 | -32% | -81% | -82% | -80% |
| Mean-reversion model ≥ 5% | 16543 | 119 | -20% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10918 | 85 | -11% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 57451 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 23285 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17560 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 98296 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 378 | 0% | -$6,546.45 | -55% | — |
| Sell at 2¢ | 4275 | 4% | -$10,208.95 | -86% | 47 sec |
| Sell at 3¢ | 2865 | 3% | -$10,175.10 | -86% | 49 sec |
| Sell at 5¢ | 1898 | 2% | -$10,002.75 | -84% | 63 sec |
| Sell at 10¢ | 1122 | 1% | -$9,584.63 | -81% | 66 sec |
| Sell at 25¢ | 604 | 1% | -$8,831.21 | -75% | 82 sec |
| Sell at 50¢ | 384 | 0% | -$7,944.45 | -67% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5872 | 25 | 11% | 4% | -60% | -81% | -83% |
| 2–5 min | 32378 | 164 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23679 | 88 | 3% | 2% | -58% | -92% | -91% |
| Under 1 min | 36351 | 101 | 1% | 0% | -59% | -85% | -84% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6415 | 27 | 5% | 2% | -43% | -87% | -87% |
| HYPE | 6410 | 24 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6403 | 28 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6393 | 28 | 5% | 2% | -42% | -86% | -86% |
| SOL | 6391 | 25 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 6389 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6355 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6352 | 33 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 6343 | 24 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3375 | 13 | 4% | 2% | -51% | -75% | -76% |
| GOLD | 3312 | 13 | 6% | 2% | -51% | -79% | -80% |
| SILVER | 3256 | 16 | 6% | 3% | -40% | -83% | -80% |
| PLATINUM | 2987 | 5 | 3% | 2% | -84% | -94% | -94% |
| EURUSD | 2909 | 12 | 3% | 1% | -61% | -89% | -88% |
| GBPUSD | 2883 | 10 | 3% | 1% | -68% | -95% | -95% |
| NATGAS | 2831 | 12 | 3% | 1% | -60% | -79% | -78% |
| COPPER | 2811 | 10 | 2% | 1% | -67% | -76% | -73% |
| USDJPY | 2802 | 9 | 2% | 1% | -70% | -92% | -92% |
| PALLADIUM | 2720 | 5 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 2447 | 13 | 3% | 1% | -50% | -87% | -87% |
| USDCAD | 2301 | 5 | 3% | 1% | -80% | -91% | -91% |
| BRENT | 1993 | 7 | 3% | 1% | -67% | -86% | -86% |
| 30YRRATE | 854 | 2 | 2% | 1% | -78% | -96% | -95% |
| 5YRRATE | 816 | 3 | 3% | 1% | -66% | -95% | -96% |
| 10YRRATE | 815 | 2 | 3% | 1% | -77% | -83% | -82% |
| 2YRRATE | 732 | 4 | 3% | 2% | -49% | -69% | -68% |
| USDMXN | 629 | 3 | 2% | 1% | -55% | -82% | -81% |
| INX | 372 | 1 | 3% | 1% | -75% | -95% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 49690 | 208 | 5% | 2% | -51% | -86% | -86% |
| DOWN (bought NO) | 48606 | 170 | 4% | 2% | -59% | -86% | -86% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7622 | 27 | 1% | 1% | -32% | -82% | -82% |
| 0.05–0.1% | 8632 | 33 | 3% | 1% | -35% | -90% | -89% |
| 0.1–0.2% | 13939 | 51 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18889 | 88 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8307 | 34 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 24487 | 73 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 23114 | 109 | 5% | 2% | -46% | -85% | -84% |
| Afternoon (12–6pm) | 23701 | 113 | 5% | 2% | -44% | -83% | -83% |
| Evening (6pm–12am) | 26994 | 83 | 4% | 2% | -64% | -88% | -87% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,601 |
| Time from buy to best bounce (bounced bets) | 56 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/31 3:59:08 PM | DOGE | UP | 51 sec | -0.162% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:58:54 PM | BNB | UP | 66 sec | -0.181% | 0¢ | ❌ Lost | $0.00 |
| 12/31 3:58:54 PM | ETH | UP | 66 sec | -0.190% | 0¢ | ❌ Lost | $0.00 |
| 12/31 3:58:54 PM | NEAR | UP | 66 sec | -0.348% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:58:54 PM | XRP | UP | 66 sec | -0.162% | 0¢ | ❌ Lost | $0.00 |
| 12/31 3:57:56 PM | BTC | UP | 2.0 min | -0.145% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:57:40 PM | SOL | UP | 2.3 min | -0.207% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:57:40 PM | ZEC | UP | 2.3 min | -0.478% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:56:38 PM | HYPE | UP | 3.4 min | -0.478% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:44:55 PM | XRP | UP | 5 sec | -0.027% | 0¢ | ❌ Lost | $0.00 |
| 12/31 3:44:23 PM | DOGE | DOWN | 37 sec | +0.002% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:44:23 PM | HYPE | DOWN | 37 sec | +0.016% | 0¢ | ❌ Lost | -$0.15 |
| 12/31 3:43:56 PM | BTC | DOWN | 63 sec | +0.161% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:43:36 PM | BNB | DOWN | 83 sec | +0.011% | 0¢ | ❌ Lost | $0.00 |
| 12/31 3:43:04 PM | ETH | DOWN | 1.9 min | +0.152% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:42:40 PM | SOL | UP | 2.3 min | -0.224% | 13¢ | ❌ Lost | -$0.15 |
| 12/31 3:42:40 PM | ZEC | UP | 2.3 min | -0.811% | 0¢ | ❌ Lost | $0.00 |
| 12/31 3:29:19 PM | BTC | UP | 40 sec | -0.075% | 0¢ | ❌ Lost | $0.00 |
| 12/31 3:29:19 PM | SOL | DOWN | 40 sec | +0.064% | 0¢ | ❌ Lost | $0.00 |
| 12/31 3:29:05 PM | ZEC | UP | 54 sec | -0.477% | 0¢ | ❌ Lost | $0.00 |
| 12/31 3:28:47 PM | DOGE | DOWN | 72 sec | +0.093% | 0¢ | ❌ Lost | $0.00 |
| 12/31 3:27:11 PM | HYPE | UP | 2.8 min | -0.404% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:25:12 PM | NEAR | DOWN | 4.8 min | +0.596% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:13:38 PM | HYPE | DOWN | 82 sec | +0.181% | 0¢ | ❌ Lost | $0.00 |
| 12/31 3:13:38 PM | ZEC | DOWN | 82 sec | +0.238% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:13:01 PM | NEAR | DOWN | 2.0 min | +0.287% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:11:59 PM | SOL | DOWN | 3.0 min | +0.249% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:11:59 PM | XRP | DOWN | 3.0 min | +0.189% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:10:10 PM | DOGE | DOWN | 4.8 min | +0.387% | 1¢ | ❌ Lost | -$0.15 |
| 12/31 3:09:09 PM | BNB | DOWN | 5.8 min | +0.307% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
