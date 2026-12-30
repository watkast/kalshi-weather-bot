# 15-Minute 1¢ Study

*Updated Tue Dec 29, 11:45 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6789 finished bets | 1% | $148.35 | +20% | +2.19¢ | $111.10 / $37.25 |

*Expect about **73 buys a day** (~$10.95/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6407 | $66.85 | +10% |
| Momentum model ≥ 2%, hold to the close | 10527 | -$109.40 | -9% |
| Volatility model ≥ 2%, hold to the close | 12781 | -$113.95 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 96265 | 96176 | 364 (0%) | 1.07% | -$6,480.85 (-56%) | Hold to the close: -$6,480.85 (-56%) |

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
| Volatility model | 56228 | 4.5% | 0.4% (229) | -639% | ❌ Worse |
| Momentum model | 56228 | 4.4% | 0.4% (229) | -662% | ❌ Worse |
| Mean-reversion model | 56228 | 7.9% | 0.4% (229) | -784% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 56228 | 229 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 12781 | 100 | -8% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6789 | 63 | +20% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3934 | 39 | +48% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10527 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6407 | 53 | +10% | -76% | -75% | -73% |
| Momentum model ≥ 10% | 4166 | 35 | +23% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23234 | 146 | -31% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16225 | 119 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10706 | 85 | -9% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56487 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22673 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 17016 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 96176 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 364 | 0% | -$6,480.85 | -56% | — |
| Sell at 2¢ | 4169 | 4% | -$10,044.91 | -87% | 47 sec |
| Sell at 3¢ | 2797 | 3% | -$10,024.02 | -87% | 49 sec |
| Sell at 5¢ | 1855 | 2% | -$9,867.10 | -85% | 63 sec |
| Sell at 10¢ | 1096 | 1% | -$9,469.09 | -82% | 66 sec |
| Sell at 25¢ | 592 | 1% | -$8,735.33 | -75% | 81 sec |
| Sell at 50¢ | 375 | 0% | -$7,869.60 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 16 | 0 | 25% | 19% | -100% | -57% | -35% |
| 5–10 min | 5680 | 24 | 11% | 4% | -60% | -82% | -83% |
| 2–5 min | 31622 | 160 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 23200 | 87 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 35658 | 93 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6307 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6302 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6297 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6287 | 28 | 5% | 2% | -41% | -86% | -86% |
| SOL | 6284 | 25 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 6281 | 20 | 5% | 2% | -59% | -86% | -86% |
| XRP | 6249 | 24 | 4% | 2% | -51% | -88% | -87% |
| BTC | 6243 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6237 | 23 | 5% | 2% | -51% | -86% | -86% |
| WTI | 3300 | 12 | 4% | 2% | -54% | -79% | -80% |
| GOLD | 3233 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3174 | 15 | 6% | 3% | -43% | -83% | -80% |
| PLATINUM | 2903 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2839 | 12 | 3% | 1% | -61% | -88% | -88% |
| GBPUSD | 2815 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2755 | 12 | 3% | 1% | -59% | -78% | -78% |
| COPPER | 2739 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2738 | 8 | 2% | 1% | -73% | -92% | -92% |
| PALLADIUM | 2651 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2369 | 12 | 3% | 1% | -53% | -91% | -90% |
| USDCAD | 2229 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1918 | 5 | 2% | 1% | -76% | -86% | -86% |
| 30YRRATE | 823 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 793 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 784 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 705 | 4 | 3% | 1% | -47% | -68% | -67% |
| USDMXN | 573 | 2 | 2% | 1% | -67% | -81% | -81% |
| INX | 348 | 1 | 3% | 1% | -73% | -96% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48608 | 199 | 4% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47568 | 165 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7554 | 27 | 1% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8524 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13734 | 51 | 4% | 2% | -49% | -89% | -88% |
| 0.2–0.5% | 18479 | 87 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8134 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23948 | 70 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22301 | 102 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23389 | 113 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26538 | 79 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,613 |
| Time from buy to best bounce (bounced bets) | 55 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/29 11:44:53 PM | USDCAD | DOWN | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:44:38 PM | COPPER | UP | 21 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:44:38 PM | WTI | DOWN | 21 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 11:44:13 PM | EURUSD | UP | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:43:41 PM | BRENT | DOWN | 78 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 11:43:41 PM | NEAR | UP | 78 sec | -0.450% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:43:41 PM | USDJPY | UP | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:43:25 PM | HYPE | UP | 1.6 min | -0.337% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 11:43:25 PM | ZEC | UP | 1.6 min | -0.388% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:41:46 PM | GOLD | UP | 3.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 11:41:46 PM | PALLADIUM | UP | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:41:46 PM | SILVER | UP | 3.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 11:40:59 PM | PLATINUM | UP | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:39:18 PM | SOL | UP | 5.7 min | -0.374% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 11:39:02 PM | BNB | UP | 6.0 min | -0.285% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 11:38:46 PM | BTC | UP | 6.2 min | -0.337% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 11:38:46 PM | ETH | UP | 6.2 min | -0.439% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 11:38:29 PM | XRP | UP | 6.5 min | -0.449% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 11:38:02 PM | DOGE | UP | 7.0 min | -0.568% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 11:29:41 PM | PALLADIUM | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:29:25 PM | GOLD | DOWN | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:29:09 PM | BNB | DOWN | 50 sec | -0.033% | 0¢ | ❌ Lost | $0.00 |
| 12/29 11:29:09 PM | BTC | DOWN | 50 sec | +0.126% | 0¢ | ❌ Lost | $0.00 |
| 12/29 11:29:09 PM | ZEC | DOWN | 50 sec | +0.285% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:28:53 PM | AUDUSD | DOWN | 67 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:28:53 PM | DOGE | DOWN | 67 sec | +0.060% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 11:28:53 PM | HYPE | DOWN | 67 sec | +0.126% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 11:28:53 PM | SOL | DOWN | 67 sec | +0.149% | 0¢ | ❌ Lost | $0.00 |
| 12/29 11:28:53 PM | XRP | DOWN | 67 sec | +0.145% | 0¢ | ❌ Lost | $0.00 |
| 12/29 11:28:15 PM | SILVER | DOWN | 1.8 min | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
