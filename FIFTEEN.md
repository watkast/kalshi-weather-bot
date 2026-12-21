# 15-Minute 1¢ Study

*Updated Sun Dec 20, 5:25 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6098 finished bets | 1% | $194.90 | +30% | +3.20¢ | $91.40 / $103.50 |

*Expect about **73 buys a day** (~$10.93/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5805 | $113.60 | +18% |
| Volatility model ≥ 2%, hold to the close | 11453 | -$26.45 | -2% |
| Momentum model ≥ 2%, hold to the close | 9525 | -$53.20 | -5% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 85558 | 85476 | 322 (0%) | 1.07% | -$5,794.30 (-56%) | Hold to the close: -$5,794.30 (-56%) |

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
| Volatility model | 50203 | 4.5% | 0.4% (206) | -644% | ❌ Worse |
| Momentum model | 50203 | 4.4% | 0.4% (206) | -667% | ❌ Worse |
| Mean-reversion model | 50203 | 7.9% | 0.4% (206) | -787% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50203 | 206 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11453 | 95 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6098 | 61 | +30% | -72% | -72% | -68% |
| Volatility model ≥ 10% | 3532 | 38 | +60% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9525 | 73 | -5% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5805 | 52 | +18% | -75% | -74% | -71% |
| Momentum model ≥ 10% | 3777 | 34 | +31% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20709 | 134 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14432 | 110 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9534 | 80 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50459 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20123 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14894 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 85476 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 322 | 0% | -$5,794.30 | -56% | — |
| Sell at 2¢ | 3610 | 4% | -$8,985.70 | -87% | 47 sec |
| Sell at 3¢ | 2418 | 3% | -$8,981.28 | -87% | 49 sec |
| Sell at 5¢ | 1620 | 2% | -$8,843.30 | -86% | 63 sec |
| Sell at 10¢ | 971 | 1% | -$8,526.29 | -83% | 65 sec |
| Sell at 25¢ | 529 | 1% | -$7,865.31 | -76% | 80 sec |
| Sell at 50¢ | 336 | 0% | -$7,096.30 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4849 | 20 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 27919 | 144 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20853 | 74 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31841 | 84 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5638 | 21 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5636 | 26 | 5% | 2% | -38% | -87% | -87% |
| ETH | 5620 | 25 | 7% | 3% | -43% | -82% | -82% |
| SOL | 5617 | 22 | 5% | 2% | -49% | -87% | -87% |
| DOGE | 5616 | 18 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5611 | 26 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5584 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5572 | 28 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 5565 | 22 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2925 | 11 | 4% | 1% | -53% | -78% | -79% |
| GOLD | 2918 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2862 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2599 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2552 | 9 | 3% | 1% | -67% | -91% | -91% |
| GBPUSD | 2524 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2459 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2446 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2436 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2365 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2058 | 10 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 1940 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1559 | 3 | 2% | 1% | -82% | -90% | -90% |
| 30YRRATE | 708 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 707 | 2 | 3% | 1% | -74% | -81% | -80% |
| 5YRRATE | 683 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 636 | 4 | 3% | 1% | -41% | -65% | -65% |
| USDMXN | 365 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 43228 | 176 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 42248 | 146 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6825 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7647 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12184 | 43 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16311 | 76 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 7433 | 30 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21350 | 64 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19921 | 92 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20765 | 101 | 4% | 2% | -42% | -85% | -84% |
| Evening (6pm–12am) | 23440 | 65 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,412 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/20 5:23:50 PM | GOLD | DOWN | 6.2 min | — | — | In play | — |
| 12/20 5:14:38 PM | WTI | DOWN | 22 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/20 5:14:38 PM | PALLADIUM | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:14:38 PM | BRENT | DOWN | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:14:14 PM | SILVER | UP | 46 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/20 5:12:55 PM | BTC | UP | 2.1 min | -0.402% | 0¢ | ❌ Lost | $0.00 |
| 12/20 5:12:39 PM | COPPER | UP | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:12:23 PM | DOGE | UP | 2.6 min | -0.303% | 0¢ | ❌ Lost | $0.00 |
| 12/20 5:12:23 PM | ZEC | UP | 2.6 min | -0.474% | 0¢ | ❌ Lost | $0.00 |
| 12/20 5:12:23 PM | BNB | UP | 2.6 min | -0.224% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 5:12:23 PM | ETH | UP | 2.6 min | -0.336% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:11:35 PM | SOL | UP | 3.4 min | -0.312% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 5:11:17 PM | HYPE | UP | 3.7 min | -0.508% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 5:11:17 PM | XRP | UP | 3.7 min | -0.321% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 5:10:29 PM | NEAR | UP | 4.5 min | -0.720% | 0¢ | ❌ Lost | $0.00 |
| 12/20 5:09:22 PM | USDCAD | UP | 5.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 5:09:08 PM | AUDUSD | DOWN | 5.8 min | — | 4¢ | ❌ Lost | -$0.15 |
| 12/20 4:59:46 PM | SILVER | DOWN | 14 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/20 4:59:46 PM | PLATINUM | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 4:59:25 PM | COPPER | DOWN | 35 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 4:59:09 PM | AUDUSD | UP | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 4:58:53 PM | EURUSD | DOWN | 67 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 4:57:48 PM | BNB | DOWN | 2.2 min | +0.127% | 0¢ | ❌ Lost | $0.00 |
| 12/20 4:57:48 PM | USDCAD | DOWN | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 4:57:32 PM | DOGE | DOWN | 2.5 min | +0.222% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 4:57:32 PM | SOL | DOWN | 2.5 min | +0.235% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 4:57:32 PM | ETH | DOWN | 2.5 min | +0.179% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 4:57:15 PM | XRP | DOWN | 2.7 min | +0.193% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 4:57:15 PM | BTC | DOWN | 2.7 min | +0.198% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 4:55:20 PM | ZEC | DOWN | 4.7 min | +0.535% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
