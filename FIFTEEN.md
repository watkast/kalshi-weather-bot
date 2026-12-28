# 15-Minute 1¢ Study

*Updated Sun Dec 27, 5:03 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6648 finished bets | 1% | $148.30 | +21% | +2.23¢ | $104.15 / $44.15 |

*Expect about **73 buys a day** (~$10.99/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6281 | $78.70 | +12% |
| Volatility model ≥ 2%, hold to the close | 12496 | -$95.25 | -6% |
| Momentum model ≥ 2%, hold to the close | 10306 | -$127.25 | -11% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 93220 | 93131 | 348 (0%) | 1.07% | -$6,333.00 (-57%) | Hold to the close: -$6,333.00 (-57%) |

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
| Volatility model | 54848 | 4.5% | 0.4% (222) | -644% | ❌ Worse |
| Momentum model | 54848 | 4.4% | 0.4% (222) | -668% | ❌ Worse |
| Mean-reversion model | 54848 | 7.9% | 0.4% (222) | -788% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 54848 | 222 | -47% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12496 | 99 | -6% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6648 | 62 | +21% | -73% | -73% | -69% |
| Volatility model ≥ 10% | 3846 | 39 | +51% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10306 | 74 | -11% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6281 | 53 | +12% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4084 | 35 | +25% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22675 | 145 | -29% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15829 | 118 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10461 | 85 | -7% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55106 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21763 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16262 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 93131 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 348 | 0% | -$6,333.00 | -57% | — |
| Sell at 2¢ | 4003 | 4% | -$9,716.22 | -87% | 47 sec |
| Sell at 3¢ | 2684 | 3% | -$9,710.24 | -87% | 49 sec |
| Sell at 5¢ | 1776 | 2% | -$9,574.60 | -85% | 63 sec |
| Sell at 10¢ | 1052 | 1% | -$9,224.88 | -82% | 65 sec |
| Sell at 25¢ | 571 | 1% | -$8,502.99 | -76% | 80 sec |
| Sell at 50¢ | 363 | 0% | -$7,676.75 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5385 | 21 | 10% | 4% | -63% | -82% | -83% |
| 2–5 min | 30516 | 153 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22606 | 83 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 34609 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6154 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6151 | 22 | 5% | 2% | -53% | -88% | -87% |
| ETH | 6142 | 27 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6133 | 27 | 5% | 2% | -42% | -86% | -86% |
| DOGE | 6128 | 19 | 5% | 2% | -60% | -86% | -86% |
| SOL | 6128 | 24 | 5% | 2% | -48% | -87% | -87% |
| XRP | 6096 | 22 | 4% | 2% | -54% | -88% | -88% |
| BTC | 6089 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6085 | 23 | 5% | 2% | -49% | -86% | -86% |
| WTI | 3186 | 11 | 4% | 2% | -57% | -78% | -79% |
| GOLD | 3123 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3052 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2779 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2737 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2704 | 10 | 3% | 1% | -65% | -95% | -95% |
| NATGAS | 2642 | 12 | 3% | 1% | -58% | -77% | -77% |
| COPPER | 2635 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2628 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2538 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2252 | 10 | 3% | 1% | -59% | -91% | -90% |
| USDCAD | 2117 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1808 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47039 | 191 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46092 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7391 | 27 | 2% | 1% | -30% | -82% | -81% |
| 0.05–0.1% | 8319 | 33 | 3% | 1% | -33% | -90% | -89% |
| 0.1–0.2% | 13385 | 47 | 4% | 2% | -52% | -89% | -88% |
| 0.2–0.5% | 17944 | 84 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8006 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23265 | 66 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21870 | 99 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22672 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25324 | 73 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,662 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/27 4:59:45 PM | NATGAS | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:59:30 PM | XRP | DOWN | 29 sec | +0.038% | 0¢ | ❌ Lost | $0.00 |
| 12/27 4:59:10 PM | GOLD | UP | 50 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/27 4:58:54 PM | PALLADIUM | UP | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:58:54 PM | SILVER | UP | 66 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/27 4:58:38 PM | ZEC | DOWN | 82 sec | +0.266% | 0¢ | ❌ Lost | $0.00 |
| 12/27 4:58:23 PM | USDCAD | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:57:33 PM | BTC | DOWN | 2.4 min | +0.211% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:57:17 PM | AUDUSD | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:57:17 PM | DOGE | DOWN | 2.7 min | +0.314% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:57:17 PM | EURUSD | UP | 2.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:57:17 PM | SOL | DOWN | 2.7 min | +0.244% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:56:41 PM | BRENT | UP | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:56:41 PM | ETH | DOWN | 3.3 min | +0.205% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:55:21 PM | GBPUSD | UP | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:54:44 PM | WTI | UP | 5.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:54:28 PM | COPPER | UP | 5.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:54:12 PM | NEAR | DOWN | 5.8 min | +0.650% | 4¢ | ❌ Lost | -$0.15 |
| 12/27 4:53:57 PM | BNB | DOWN | 6.0 min | +0.263% | 2¢ | ❌ Lost | -$0.15 |
| 12/27 4:44:51 PM | XRP | UP | 9 sec | -0.127% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:44:34 PM | DOGE | UP | 25 sec | -0.054% | 0¢ | ❌ Lost | $0.00 |
| 12/27 4:44:34 PM | ETH | DOWN | 25 sec | +0.046% | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:44:18 PM | AUDUSD | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/27 4:44:18 PM | BTC | DOWN | 41 sec | +0.073% | 0¢ | ❌ Lost | $0.00 |
| 12/27 4:44:02 PM | NEAR | DOWN | 57 sec | +0.128% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:43:46 PM | HYPE | DOWN | 74 sec | +0.156% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:43:46 PM | ZEC | UP | 74 sec | -0.366% | 0¢ | ❌ Lost | $0.00 |
| 12/27 4:43:30 PM | BNB | DOWN | 1.5 min | +0.078% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 4:43:30 PM | WTI | UP | 1.5 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/27 4:43:14 PM | EURUSD | DOWN | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
