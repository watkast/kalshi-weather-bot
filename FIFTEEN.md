# 15-Minute 1¢ Study

*Updated Tue Dec 29, 2:25 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6760 finished bets | 1% | $150.90 | +21% | +2.23¢ | $112.60 / $38.30 |

*Expect about **73 buys a day** (~$10.95/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6385 | $68.65 | +10% |
| Momentum model ≥ 2%, hold to the close | 10488 | -$105.35 | -9% |
| Volatility model ≥ 2%, hold to the close | 12727 | -$107.80 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 95665 | 95576 | 360 (0%) | 1.07% | -$6,462.45 (-56%) | Hold to the close: -$6,462.45 (-56%) |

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
| Volatility model | 55928 | 4.5% | 0.4% (226) | -642% | ❌ Worse |
| Momentum model | 55928 | 4.4% | 0.4% (226) | -666% | ❌ Worse |
| Mean-reversion model | 55928 | 7.9% | 0.4% (226) | -788% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55928 | 226 | -47% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12727 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6760 | 63 | +21% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3913 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10488 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6385 | 53 | +10% | -76% | -75% | -73% |
| Momentum model ≥ 10% | 4148 | 35 | +23% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23098 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16121 | 119 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10634 | 85 | -9% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56187 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22501 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16888 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 95576 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 360 | 0% | -$6,462.45 | -56% | — |
| Sell at 2¢ | 4141 | 4% | -$9,977.79 | -87% | 47 sec |
| Sell at 3¢ | 2777 | 3% | -$9,957.42 | -87% | 49 sec |
| Sell at 5¢ | 1839 | 2% | -$9,817.10 | -85% | 63 sec |
| Sell at 10¢ | 1085 | 1% | -$9,423.10 | -82% | 66 sec |
| Sell at 25¢ | 586 | 1% | -$8,694.79 | -76% | 80 sec |
| Sell at 50¢ | 372 | 0% | -$7,843.45 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5594 | 23 | 11% | 4% | -61% | -81% | -83% |
| 2–5 min | 31408 | 157 | 8% | 3% | -51% | -85% | -85% |
| 1–2 min | 23101 | 87 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35458 | 93 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6274 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6269 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6263 | 28 | 7% | 3% | -43% | -82% | -82% |
| SOL | 6252 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6252 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6247 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6217 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6209 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6204 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3279 | 12 | 4% | 2% | -54% | -79% | -79% |
| GOLD | 3212 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3152 | 14 | 6% | 3% | -46% | -83% | -80% |
| PLATINUM | 2877 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2818 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2795 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2735 | 12 | 3% | 1% | -59% | -78% | -78% |
| COPPER | 2721 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2713 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2629 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2346 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2208 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1896 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 822 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 793 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 784 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 704 | 4 | 3% | 1% | -47% | -68% | -67% |
| USDMXN | 557 | 2 | 2% | 1% | -66% | -80% | -80% |
| INX | 348 | 1 | 3% | 1% | -73% | -96% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48330 | 198 | 4% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47246 | 162 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7517 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8496 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13668 | 50 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18359 | 85 | 7% | 3% | -47% | -85% | -85% |
| Over 0.5% | 8085 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23948 | 70 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22301 | 102 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23153 | 110 | 5% | 2% | -44% | -83% | -83% |
| Evening (6pm–12am) | 26174 | 78 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,602 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/29 2:14:59 PM | AUDUSD | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:14:59 PM | PLATINUM | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:14:59 PM | WTI | UP | 1 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 2:14:26 PM | BNB | DOWN | 34 sec | +0.140% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:14:26 PM | BRENT | UP | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:14:26 PM | HYPE | DOWN | 34 sec | +0.121% | 0¢ | ❌ Lost | $0.00 |
| 12/29 2:14:26 PM | NEAR | DOWN | 34 sec | +0.137% | 0¢ | ❌ Lost | $0.00 |
| 12/29 2:14:26 PM | SILVER | UP | 34 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:14:05 PM | GOLD | UP | 55 sec | — | 2¢ | ❌ Lost | -$0.15 |
| 12/29 2:13:16 PM | ZEC | DOWN | 1.7 min | +0.345% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:12:11 PM | NATGAS | DOWN | 2.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:10:59 PM | USDCAD | UP | 4.0 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/29 2:09:59 PM | DOGE | DOWN | 5.0 min | +0.332% | 3¢ | ❌ Lost | -$0.15 |
| 12/29 2:09:21 PM | BTC | DOWN | 5.7 min | +0.374% | 2¢ | ❌ Lost | -$0.15 |
| 12/29 2:09:21 PM | SOL | DOWN | 5.7 min | +0.453% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:09:05 PM | ETH | DOWN | 5.9 min | +0.347% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:08:49 PM | XRP | DOWN | 6.2 min | +0.335% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 1:59:40 PM | BTC | UP | 19 sec | -0.042% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 1:59:40 PM | SILVER | UP | 19 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 1:59:24 PM | SOL | DOWN | 35 sec | +0.052% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 1:59:24 PM | USDCAD | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 1:59:24 PM | WTI | DOWN | 35 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 1:58:52 PM | DOGE | DOWN | 68 sec | +0.109% | 0¢ | ❌ Lost | $0.00 |
| 12/29 1:58:52 PM | PLATINUM | UP | 68 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 1:58:52 PM | USDJPY | UP | 68 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 1:58:26 PM | GOLD | UP | 1.6 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 1:58:26 PM | XRP | UP | 1.6 min | -0.134% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 1:57:38 PM | HYPE | DOWN | 2.4 min | +0.320% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 1:57:12 PM | PALLADIUM | UP | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 1:56:56 PM | BNB | DOWN | 3.0 min | +0.122% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
