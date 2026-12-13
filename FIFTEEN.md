# 15-Minute 1¢ Study

*Updated Sun Dec 13, 1:51 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5652 finished bets | 1% | $187.50 | +31% | +3.32¢ | $72.35 / $115.15 |

*Expect about **74 buys a day** (~$11.07/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5379 | $89.80 | +16% |
| Volatility model ≥ 2%, hold to the close | 10627 | -$55.25 | -4% |
| Volatility model ≥ 5%, sell at 50¢ | 5652 | -$71.75 | -12% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 79231 | 79161 | 284 (0%) | 1.07% | -$5,578.10 (-58%) | Hold to the close: -$5,578.10 (-58%) |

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
| Volatility model | 46690 | 4.5% | 0.4% (181) | -664% | ❌ Worse |
| Momentum model | 46690 | 4.4% | 0.4% (181) | -687% | ❌ Worse |
| Mean-reversion model | 46690 | 7.9% | 0.4% (181) | -812% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46690 | 181 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10627 | 86 | -4% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5652 | 57 | +31% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3262 | 35 | +61% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8835 | 65 | -9% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5379 | 47 | +16% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3501 | 31 | +29% | -66% | -66% | -62% |
| Mean-reversion model ≥ 2% | 19178 | 122 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13351 | 100 | -16% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8811 | 73 | -5% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46902 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18717 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13542 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 79161 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 284 | 0% | -$5,578.10 | -58% | — |
| Sell at 2¢ | 3305 | 4% | -$8,358.80 | -87% | 47 sec |
| Sell at 3¢ | 2209 | 3% | -$8,356.59 | -87% | 49 sec |
| Sell at 5¢ | 1486 | 2% | -$8,224.20 | -86% | 63 sec |
| Sell at 10¢ | 893 | 1% | -$7,936.27 | -83% | 65 sec |
| Sell at 25¢ | 478 | 1% | -$7,341.92 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,675.60 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4300 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25849 | 129 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 19523 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29476 | 72 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5244 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5236 | 17 | 5% | 2% | -57% | -89% | -88% |
| SOL | 5226 | 21 | 4% | 2% | -47% | -87% | -87% |
| DOGE | 5221 | 15 | 5% | 2% | -63% | -86% | -86% |
| BNB | 5216 | 23 | 5% | 2% | -43% | -86% | -86% |
| ETH | 5215 | 21 | 7% | 3% | -49% | -82% | -82% |
| XRP | 5183 | 17 | 4% | 2% | -58% | -88% | -88% |
| NEAR | 5181 | 20 | 5% | 2% | -49% | -86% | -87% |
| BTC | 5180 | 25 | 5% | 2% | -33% | -86% | -88% |
| WTI | 2738 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2726 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2676 | 11 | 5% | 2% | -50% | -83% | -84% |
| PLATINUM | 2432 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2384 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2339 | 9 | 3% | 1% | -64% | -95% | -95% |
| COPPER | 2290 | 7 | 2% | 1% | -71% | -80% | -80% |
| USDJPY | 2280 | 6 | 2% | 1% | -75% | -97% | -96% |
| NATGAS | 2265 | 11 | 3% | 1% | -55% | -79% | -79% |
| PALLADIUM | 2203 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1876 | 8 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1763 | 1 | 3% | 1% | -95% | -95% | -95% |
| BRENT | 1387 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 637 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 630 | 1 | 3% | 1% | -85% | -96% | -94% |
| 5YRRATE | 608 | 3 | 3% | 2% | -54% | -94% | -95% |
| 2YRRATE | 582 | 4 | 3% | 2% | -36% | -62% | -61% |
| INX | 222 | 1 | 3% | 1% | -58% | -95% | -96% |
| USDMXN | 221 | 0 | 0% | 0% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40164 | 150 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 38997 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6486 | 25 | 2% | 1% | -27% | -80% | -80% |
| 0.05–0.1% | 7193 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11327 | 39 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14984 | 62 | 7% | 3% | -52% | -86% | -86% |
| Over 0.5% | 6897 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19650 | 59 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18289 | 83 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19412 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 21810 | 57 | 4% | 2% | -70% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,315 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/13 1:44:35 PM | SOL | UP | 25 sec | -0.019% | 0¢ | ❌ Lost | -$0.15 |
| 12/13 1:44:35 PM | DOGE | DOWN | 25 sec | +0.075% | 0¢ | ❌ Lost | $0.00 |
| 12/13 1:44:20 PM | BNB | UP | 39 sec | -0.038% | 0¢ | ❌ Lost | -$0.15 |
| 12/13 1:43:32 PM | ETH | DOWN | 88 sec | +0.058% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:42:42 PM | XRP | DOWN | 2.3 min | +0.152% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:41:07 PM | HYPE | DOWN | 3.9 min | +0.268% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:40:33 PM | NEAR | DOWN | 4.4 min | +0.282% | 6¢ | ❌ Lost | -$0.15 |
| 12/13 1:27:46 PM | HYPE | DOWN | 2.2 min | +0.163% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:26:27 PM | ZEC | DOWN | 3.5 min | +0.411% | 0¢ | ❌ Lost | $0.00 |
| 12/13 1:26:27 PM | BTC | DOWN | 3.5 min | +0.210% | 2¢ | ❌ Lost | -$0.15 |
| 12/13 1:25:24 PM | XRP | DOWN | 4.6 min | +0.228% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:23:17 PM | NEAR | DOWN | 6.7 min | +0.303% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:23:17 PM | BNB | DOWN | 6.7 min | +0.182% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:22:45 PM | ETH | DOWN | 7.2 min | +0.285% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:22:45 PM | DOGE | DOWN | 7.2 min | +0.321% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:22:13 PM | SOL | DOWN | 7.8 min | +0.471% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:13:39 PM | HYPE | UP | 81 sec | -0.131% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:13:07 PM | ZEC | UP | 1.9 min | -0.229% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:12:52 PM | XRP | UP | 2.1 min | -0.101% | 2¢ | ❌ Lost | -$0.15 |
| 12/13 1:12:20 PM | BTC | UP | 2.6 min | -0.159% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:10:43 PM | BNB | UP | 4.3 min | -0.167% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:10:11 PM | ETH | UP | 4.8 min | -0.236% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:09:55 PM | SOL | UP | 5.1 min | -0.263% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:09:55 PM | NEAR | UP | 5.1 min | -0.401% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 1:09:39 PM | DOGE | UP | 5.3 min | -0.339% | 1¢ | ❌ Lost | -$0.15 |
| 12/13 12:59:51 PM | NEAR | UP | 9 sec | -0.119% | 0¢ | ❌ Lost | $0.00 |
| 12/13 12:59:51 PM | BTC | DOWN | 9 sec | +0.017% | 0¢ | ❌ Lost | $0.00 |
| 12/13 12:59:08 PM | DOGE | DOWN | 51 sec | +0.121% | 0¢ | ❌ Lost | -$0.15 |
| 12/13 12:59:08 PM | XRP | UP | 51 sec | -0.114% | 0¢ | ❌ Lost | $0.00 |
| 12/13 12:59:08 PM | BNB | UP | 51 sec | -0.067% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
