# 15-Minute 1¢ Study

*Updated Fri Dec 25, 7:09 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6429 finished bets | 1% | $173.35 | +25% | +2.70¢ | $89.20 / $84.15 |

*Expect about **72 buys a day** (~$10.86/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6100 | $98.05 | +15% |
| Volatility model ≥ 2%, hold to the close | 12135 | -$51.75 | -4% |
| Momentum model ≥ 2%, hold to the close | 10028 | -$95.45 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 91680 | 91591 | 345 (0%) | 1.07% | -$6,207.30 (-56%) | Hold to the close: -$6,207.30 (-56%) |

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
| Volatility model | 53356 | 4.5% | 0.4% (219) | -635% | ❌ Worse |
| Momentum model | 53356 | 4.4% | 0.4% (219) | -660% | ❌ Worse |
| Mean-reversion model | 53356 | 7.9% | 0.4% (219) | -777% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 53356 | 219 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12135 | 99 | -4% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6429 | 62 | +25% | -73% | -72% | -69% |
| Volatility model ≥ 10% | 3718 | 39 | +57% | -66% | -65% | -61% |
| Momentum model ≥ 2% | 10028 | 74 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6100 | 53 | +15% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3963 | 35 | +29% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 22031 | 144 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15361 | 118 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10135 | 85 | -4% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 53614 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21733 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 91591 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 345 | 0% | -$6,207.30 | -56% | — |
| Sell at 2¢ | 3918 | 4% | -$9,570.62 | -87% | 47 sec |
| Sell at 3¢ | 2615 | 3% | -$9,569.45 | -87% | 49 sec |
| Sell at 5¢ | 1738 | 2% | -$9,431.60 | -85% | 63 sec |
| Sell at 10¢ | 1034 | 1% | -$9,080.76 | -82% | 66 sec |
| Sell at 25¢ | 563 | 1% | -$8,375.77 | -76% | 80 sec |
| Sell at 50¢ | 359 | 0% | -$7,550.05 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5257 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29989 | 152 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22235 | 81 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34095 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5987 | 22 | 5% | 2% | -52% | -88% | -87% |
| ZEC | 5985 | 26 | 5% | 2% | -41% | -87% | -87% |
| ETH | 5976 | 27 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5971 | 24 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5963 | 19 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5963 | 27 | 5% | 2% | -41% | -86% | -86% |
| XRP | 5927 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5925 | 32 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 5917 | 23 | 5% | 2% | -48% | -86% | -87% |
| WTI | 3175 | 11 | 4% | 2% | -56% | -78% | -79% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| NATGAS | 2640 | 12 | 3% | 1% | -58% | -77% | -77% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1801 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 46281 | 188 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45310 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7157 | 27 | 2% | 1% | -28% | -81% | -81% |
| 0.05–0.1% | 8029 | 33 | 3% | 1% | -31% | -89% | -89% |
| 0.1–0.2% | 12936 | 45 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 17521 | 83 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7910 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22913 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21479 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22264 | 110 | 5% | 2% | -42% | -83% | -83% |
| Evening (6pm–12am) | 24935 | 71 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,447 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/25 6:59:58 PM | BTC | UP | 2 sec | -0.005% | 0¢ | ❌ Lost | $0.00 |
| 12/25 6:59:42 PM | HYPE | DOWN | 18 sec | +0.006% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 6:59:27 PM | BRENT | UP | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 6:59:27 PM | ETH | UP | 32 sec | -0.102% | 0¢ | ❌ Lost | $0.00 |
| 12/25 6:59:27 PM | XRP | UP | 32 sec | -0.208% | 0¢ | ❌ Lost | $0.00 |
| 12/25 6:59:27 PM | ZEC | DOWN | 32 sec | +0.105% | 0¢ | ❌ Lost | $0.00 |
| 12/25 6:58:22 PM | BNB | UP | 1.6 min | -0.109% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 6:58:22 PM | SOL | UP | 1.6 min | -0.131% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 6:57:50 PM | WTI | UP | 2.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/25 6:57:27 PM | DOGE | UP | 2.5 min | -0.193% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 6:57:11 PM | NEAR | UP | 2.8 min | -0.272% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 6:44:54 PM | BTC | DOWN | 6 sec | -0.002% | 0¢ | ❌ Lost | $0.00 |
| 12/25 6:44:54 PM | SOL | UP | 6 sec | -0.021% | 0¢ | ❌ Lost | $0.00 |
| 12/25 6:44:54 PM | XRP | UP | 6 sec | -0.024% | 0¢ | ❌ Lost | $0.00 |
| 12/25 6:44:33 PM | BRENT | UP | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 6:44:33 PM | WTI | UP | 26 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/25 6:44:17 PM | ETH | DOWN | 42 sec | +0.033% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 6:44:01 PM | DOGE | UP | 58 sec | -0.117% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 6:43:45 PM | ZEC | DOWN | 74 sec | +0.169% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 6:43:29 PM | NEAR | UP | 1.5 min | -0.289% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 6:43:13 PM | BNB | UP | 1.8 min | -0.141% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 6:42:40 PM | HYPE | DOWN | 2.3 min | +0.182% | 2¢ | ❌ Lost | -$0.15 |
| 12/25 6:29:54 PM | WTI | UP | 6 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/25 6:28:26 PM | ZEC | DOWN | 1.6 min | +0.161% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 6:28:10 PM | BRENT | UP | 1.8 min | — | 54¢ | ❌ Lost | -$0.15 |
| 12/25 6:28:10 PM | HYPE | DOWN | 1.8 min | +0.228% | 0¢ | ❌ Lost | $0.00 |
| 12/25 6:27:39 PM | BNB | DOWN | 2.3 min | +0.315% | 0¢ | ❌ Lost | $0.00 |
| 12/25 6:27:39 PM | BTC | DOWN | 2.3 min | +0.261% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 6:27:39 PM | DOGE | DOWN | 2.3 min | +0.455% | 0¢ | ❌ Lost | $0.00 |
| 12/25 6:27:39 PM | ETH | DOWN | 2.3 min | +0.322% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
