# 15-Minute 1¢ Study

*Updated Tue Dec 22, 5:21 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6226 finished bets | 1% | $181.55 | +27% | +2.92¢ | $84.65 / $96.90 |

*Expect about **73 buys a day** (~$10.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5913 | $103.25 | +17% |
| Volatility model ≥ 2%, hold to the close | 11697 | -$40.50 | -3% |
| Momentum model ≥ 2%, hold to the close | 9716 | -$73.60 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 88275 | 88186 | 334 (0%) | 1.07% | -$5,959.90 (-56%) | Hold to the close: -$5,959.90 (-56%) |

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
| Volatility model | 51373 | 4.5% | 0.4% (214) | -634% | ❌ Worse |
| Momentum model | 51373 | 4.4% | 0.4% (214) | -659% | ❌ Worse |
| Mean-reversion model | 51373 | 7.9% | 0.4% (214) | -773% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51373 | 214 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11697 | 96 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6226 | 61 | +27% | -72% | -71% | -68% |
| Volatility model ≥ 10% | 3600 | 38 | +58% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9716 | 73 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5913 | 52 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3842 | 34 | +29% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 21209 | 140 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14778 | 115 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9757 | 84 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 51630 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20914 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15642 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 88186 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 334 | 0% | -$5,959.90 | -56% | — |
| Sell at 2¢ | 3747 | 4% | -$9,283.68 | -87% | 47 sec |
| Sell at 3¢ | 2509 | 3% | -$9,279.39 | -87% | 49 sec |
| Sell at 5¢ | 1671 | 2% | -$9,143.75 | -86% | 63 sec |
| Sell at 10¢ | 1002 | 1% | -$8,805.28 | -83% | 66 sec |
| Sell at 25¢ | 548 | 1% | -$8,108.02 | -76% | 80 sec |
| Sell at 50¢ | 348 | 0% | -$7,306.90 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 5012 | 20 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 28875 | 149 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21464 | 78 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 32821 | 87 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5771 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5761 | 26 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5751 | 25 | 7% | 3% | -44% | -82% | -82% |
| SOL | 5749 | 24 | 5% | 2% | -45% | -86% | -87% |
| DOGE | 5746 | 19 | 5% | 2% | -57% | -86% | -86% |
| BNB | 5743 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5709 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5703 | 30 | 5% | 2% | -27% | -86% | -87% |
| NEAR | 5697 | 22 | 4% | 2% | -48% | -87% | -87% |
| WTI | 3031 | 11 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3029 | 10 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2959 | 12 | 5% | 2% | -51% | -84% | -85% |
| PLATINUM | 2699 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2650 | 10 | 3% | 1% | -65% | -91% | -91% |
| GBPUSD | 2615 | 10 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2551 | 7 | 2% | 1% | -74% | -82% | -82% |
| USDJPY | 2546 | 7 | 2% | 1% | -74% | -96% | -95% |
| NATGAS | 2523 | 11 | 3% | 1% | -59% | -81% | -80% |
| PALLADIUM | 2461 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2158 | 10 | 3% | 1% | -57% | -91% | -90% |
| USDCAD | 2037 | 5 | 3% | 1% | -77% | -90% | -90% |
| BRENT | 1661 | 3 | 2% | 1% | -83% | -91% | -91% |
| 30YRRATE | 762 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 749 | 2 | 3% | 1% | -75% | -82% | -81% |
| 5YRRATE | 725 | 3 | 3% | 2% | -61% | -95% | -96% |
| 2YRRATE | 666 | 4 | 3% | 2% | -44% | -66% | -65% |
| USDMXN | 423 | 0 | 1% | 0% | -100% | -99% | -99% |
| INX | 311 | 1 | 3% | 1% | -70% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 44593 | 181 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 43593 | 153 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6933 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7793 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12460 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16750 | 81 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7634 | 32 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22243 | 65 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 20673 | 98 | 5% | 2% | -45% | -86% | -86% |
| Afternoon (12–6pm) | 21340 | 104 | 4% | 2% | -42% | -85% | -85% |
| Evening (6pm–12am) | 23930 | 67 | 4% | 2% | -67% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,356 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/22 5:14:49 PM | USDCAD | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 5:14:49 PM | BRENT | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 5:14:49 PM | AUDUSD | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 5:14:33 PM | SOL | DOWN | 26 sec | +0.084% | 0¢ | ❌ Lost | $0.00 |
| 12/22 5:14:33 PM | EURUSD | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 5:14:17 PM | NATGAS | UP | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 5:14:17 PM | PALLADIUM | DOWN | 42 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 5:14:17 PM | WTI | UP | 42 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/22 5:13:41 PM | NEAR | UP | 78 sec | -0.340% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 5:13:25 PM | BNB | UP | 1.6 min | -0.169% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 5:13:09 PM | USDJPY | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 5:11:45 PM | ZEC | UP | 3.2 min | -1.943% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 5:10:37 PM | GBPUSD | UP | 4.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 5:10:22 PM | BTC | UP | 4.6 min | -0.523% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 5:10:22 PM | ETH | UP | 4.6 min | -0.479% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 5:10:02 PM | DOGE | UP | 5.0 min | -0.700% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 5:10:02 PM | HYPE | UP | 5.0 min | -0.922% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:59:39 PM | XRP | DOWN | 21 sec | +0.026% | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:59:39 PM | COPPER | DOWN | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:59:39 PM | PALLADIUM | DOWN | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:59:23 PM | SOL | UP | 37 sec | -0.077% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:59:23 PM | NEAR | DOWN | 37 sec | +0.179% | 0¢ | ❌ Lost | $0.00 |
| 12/22 4:58:52 PM | AUDUSD | UP | 67 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:58:14 PM | SILVER | DOWN | 1.8 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/22 4:57:22 PM | GOLD | DOWN | 2.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:57:06 PM | DOGE | DOWN | 2.9 min | +0.450% | 1¢ | ❌ Lost | -$0.15 |
| 12/22 4:56:50 PM | PLATINUM | DOWN | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:56:35 PM | HYPE | DOWN | 3.4 min | +0.687% | 4¢ | ❌ Lost | -$0.15 |
| 12/22 4:56:15 PM | USDCAD | DOWN | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/22 4:56:15 PM | BTC | DOWN | 3.7 min | +0.411% | 3¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
