# 15-Minute 1¢ Study

*Updated Tue Dec 29, 8:21 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6777 finished bets | 1% | $149.40 | +20% | +2.20¢ | $111.70 / $37.70 |

*Expect about **73 buys a day** (~$10.95/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6398 | $67.60 | +10% |
| Momentum model ≥ 2%, hold to the close | 10511 | -$107.75 | -9% |
| Volatility model ≥ 2%, hold to the close | 12759 | -$111.55 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 96075 | 95986 | 364 (0%) | 1.07% | -$6,456.85 (-56%) | Hold to the close: -$6,456.85 (-56%) |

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
| Volatility model | 56136 | 4.5% | 0.4% (229) | -639% | ❌ Worse |
| Momentum model | 56136 | 4.4% | 0.4% (229) | -662% | ❌ Worse |
| Mean-reversion model | 56136 | 7.9% | 0.4% (229) | -783% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56136 | 229 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12759 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6777 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3926 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10511 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6398 | 53 | +10% | -76% | -75% | -73% |
| Momentum model ≥ 10% | 4159 | 35 | +23% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23181 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16182 | 119 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10676 | 85 | -9% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56395 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22612 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16979 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 95986 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 364 | 0% | -$6,456.85 | -56% | — |
| Sell at 2¢ | 4165 | 4% | -$10,021.95 | -87% | 47 sec |
| Sell at 3¢ | 2794 | 3% | -$10,001.19 | -87% | 49 sec |
| Sell at 5¢ | 1852 | 2% | -$9,845.05 | -85% | 63 sec |
| Sell at 10¢ | 1095 | 1% | -$9,446.40 | -82% | 66 sec |
| Sell at 25¢ | 592 | 1% | -$8,711.33 | -75% | 81 sec |
| Sell at 50¢ | 375 | 0% | -$7,845.60 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5645 | 24 | 11% | 4% | -60% | -81% | -83% |
| 2–5 min | 31570 | 160 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23173 | 87 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 35582 | 93 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6296 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6292 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6287 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6276 | 28 | 5% | 2% | -41% | -86% | -86% |
| SOL | 6274 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6271 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6240 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6232 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6227 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3292 | 12 | 4% | 2% | -54% | -79% | -80% |
| GOLD | 3226 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3169 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2893 | 5 | 3% | 2% | -84% | -94% | -94% |
| EURUSD | 2833 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2810 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2747 | 12 | 3% | 1% | -59% | -78% | -78% |
| COPPER | 2732 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2731 | 8 | 2% | 1% | -73% | -92% | -92% |
| PALLADIUM | 2644 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2362 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2223 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1909 | 5 | 2% | 1% | -76% | -86% | -86% |
| 30YRRATE | 823 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 793 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 784 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 705 | 4 | 3% | 1% | -47% | -68% | -67% |
| USDMXN | 567 | 2 | 2% | 1% | -67% | -80% | -80% |
| INX | 348 | 1 | 3% | 1% | -73% | -96% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48501 | 199 | 4% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47485 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7544 | 27 | 1% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8514 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13717 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18438 | 87 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 8120 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23948 | 70 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22301 | 102 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23389 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26348 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,612 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/29 8:14:21 PM | NATGAS | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 8:14:21 PM | PLATINUM | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 8:14:05 PM | BNB | DOWN | 55 sec | +0.044% | 0¢ | ❌ Lost | $0.00 |
| 12/29 8:13:50 PM | NEAR | UP | 69 sec | -0.431% | 0¢ | ❌ Lost | $0.00 |
| 12/29 8:13:50 PM | PALLADIUM | UP | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 8:13:09 PM | BRENT | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 8:13:09 PM | SILVER | UP | 1.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 8:13:09 PM | USDJPY | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 8:13:09 PM | WTI | UP | 1.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 8:12:37 PM | BTC | DOWN | 2.4 min | +0.276% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 8:12:12 PM | DOGE | DOWN | 2.8 min | +0.228% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 8:12:12 PM | ETH | DOWN | 2.8 min | +0.338% | 0¢ | ❌ Lost | $0.00 |
| 12/29 8:12:12 PM | SOL | DOWN | 2.8 min | +0.291% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 8:12:12 PM | XRP | DOWN | 2.8 min | +0.253% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 8:11:23 PM | HYPE | UP | 3.6 min | -0.320% | 6¢ | ❌ Lost | -$0.15 |
| 12/29 8:10:10 PM | COPPER | UP | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 8:10:10 PM | USDCAD | DOWN | 4.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 8:09:09 PM | AUDUSD | UP | 5.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 8:08:33 PM | GBPUSD | UP | 6.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 8:08:17 PM | EURUSD | UP | 6.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:59:55 PM | USDCAD | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:59:55 PM | USDJPY | DOWN | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:59:38 PM | NATGAS | DOWN | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:59:38 PM | USDMXN | UP | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 7:59:10 PM | EURUSD | DOWN | 49 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:58:22 PM | BTC | DOWN | 1.6 min | +0.239% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:58:22 PM | GBPUSD | DOWN | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 7:58:22 PM | NEAR | DOWN | 1.6 min | +0.441% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:58:22 PM | XRP | DOWN | 1.6 min | +0.200% | 0¢ | ❌ Lost | $0.00 |
| 12/29 7:57:58 PM | DOGE | DOWN | 2.0 min | +0.148% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
