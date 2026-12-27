# 15-Minute 1¢ Study

*Updated Sun Dec 27, 3:31 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6582 finished bets | 1% | $156.40 | +22% | +2.38¢ | $93.75 / $62.65 |

*Expect about **73 buys a day** (~$10.95/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6225 | $85.00 | +13% |
| Volatility model ≥ 2%, hold to the close | 12383 | -$81.00 | -6% |
| Momentum model ≥ 2%, hold to the close | 10220 | -$117.05 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 92778 | 92689 | 348 (0%) | 1.07% | -$6,282.75 (-56%) | Hold to the close: -$6,282.75 (-56%) |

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
| Volatility model | 54439 | 4.5% | 0.4% (222) | -640% | ❌ Worse |
| Momentum model | 54439 | 4.4% | 0.4% (222) | -665% | ❌ Worse |
| Mean-reversion model | 54439 | 7.9% | 0.4% (222) | -784% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 54439 | 222 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12383 | 99 | -6% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6582 | 62 | +22% | -73% | -73% | -69% |
| Volatility model ≥ 10% | 3808 | 39 | +53% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10220 | 74 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6225 | 53 | +13% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4047 | 35 | +26% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22475 | 145 | -29% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15681 | 118 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10356 | 85 | -6% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 54697 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21748 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 92689 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 348 | 0% | -$6,282.75 | -56% | — |
| Sell at 2¢ | 3973 | 4% | -$9,673.77 | -87% | 47 sec |
| Sell at 3¢ | 2656 | 3% | -$9,670.91 | -87% | 49 sec |
| Sell at 5¢ | 1758 | 2% | -$9,536.05 | -85% | 63 sec |
| Sell at 10¢ | 1042 | 1% | -$9,187.73 | -82% | 66 sec |
| Sell at 25¢ | 567 | 1% | -$8,465.98 | -76% | 80 sec |
| Sell at 50¢ | 362 | 0% | -$7,633.25 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5340 | 21 | 10% | 4% | -63% | -82% | -83% |
| 2–5 min | 30336 | 153 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22519 | 83 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 34479 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 6109 | 22 | 5% | 2% | -53% | -88% | -87% |
| ZEC | 6108 | 27 | 5% | 2% | -40% | -87% | -87% |
| ETH | 6096 | 27 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6086 | 27 | 5% | 2% | -42% | -86% | -86% |
| DOGE | 6083 | 19 | 5% | 2% | -59% | -86% | -86% |
| SOL | 6083 | 24 | 5% | 2% | -48% | -87% | -87% |
| XRP | 6051 | 22 | 4% | 2% | -53% | -88% | -88% |
| BTC | 6043 | 33 | 5% | 2% | -24% | -86% | -87% |
| NEAR | 6038 | 23 | 5% | 2% | -49% | -86% | -87% |
| WTI | 3183 | 11 | 4% | 2% | -57% | -78% | -79% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| NATGAS | 2641 | 12 | 3% | 1% | -58% | -77% | -77% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1807 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 46816 | 191 | 4% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 45873 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7334 | 27 | 2% | 1% | -29% | -82% | -81% |
| 0.05–0.1% | 8267 | 33 | 3% | 1% | -33% | -90% | -89% |
| 0.1–0.2% | 13282 | 47 | 4% | 2% | -52% | -89% | -88% |
| 0.2–0.5% | 17804 | 84 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7949 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23230 | 66 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21670 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22465 | 110 | 5% | 2% | -42% | -83% | -83% |
| Evening (6pm–12am) | 25324 | 73 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,602 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/27 3:29:34 AM | HYPE | DOWN | 25 sec | +0.026% | 0¢ | ❌ Lost | $0.00 |
| 12/27 3:29:34 AM | ZEC | DOWN | 25 sec | +0.057% | 0¢ | ❌ Lost | $0.00 |
| 12/27 3:29:19 AM | NEAR | DOWN | 41 sec | +0.054% | 0¢ | ❌ Lost | $0.00 |
| 12/27 3:27:48 AM | XRP | DOWN | 2.2 min | +0.137% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 3:27:32 AM | SOL | DOWN | 2.5 min | +0.161% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 3:27:16 AM | ETH | DOWN | 2.7 min | +0.169% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 3:27:01 AM | BTC | DOWN | 3.0 min | +0.208% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 3:26:47 AM | DOGE | DOWN | 3.2 min | +0.113% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 3:26:15 AM | BNB | DOWN | 3.8 min | +0.098% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 3:14:43 AM | BTC | DOWN | 17 sec | +0.055% | 0¢ | ❌ Lost | -$0.15 |
| 12/27 3:14:18 AM | SOL | UP | 41 sec | -0.031% | 1¢ | ❌ Lost | $0.00 |
| 12/27 3:13:57 AM | NEAR | UP | 63 sec | -0.224% | 0¢ | ❌ Lost | -$0.15 |
| 12/27 3:13:43 AM | HYPE | DOWN | 77 sec | +0.149% | 0¢ | ❌ Lost | -$0.15 |
| 12/27 3:13:43 AM | XRP | UP | 77 sec | -0.124% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 3:13:12 AM | ZEC | UP | 1.8 min | -0.236% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 3:12:25 AM | ETH | UP | 2.6 min | -0.171% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 3:12:09 AM | DOGE | UP | 2.8 min | -0.211% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 3:10:36 AM | BNB | UP | 4.4 min | -0.211% | 3¢ | ❌ Lost | -$0.15 |
| 12/27 2:58:59 AM | BNB | UP | 60 sec | -0.115% | 0¢ | ❌ Lost | $0.00 |
| 12/27 2:58:59 AM | NEAR | UP | 60 sec | -0.219% | 0¢ | ❌ Lost | $0.00 |
| 12/27 2:58:43 AM | DOGE | UP | 76 sec | -0.135% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 2:58:15 AM | BTC | UP | 1.8 min | -0.141% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 2:57:28 AM | XRP | UP | 2.5 min | -0.149% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 2:57:12 AM | ETH | UP | 2.8 min | -0.136% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 2:57:12 AM | SOL | UP | 2.8 min | -0.181% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 2:56:27 AM | ZEC | UP | 3.5 min | -0.358% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 2:55:39 AM | HYPE | UP | 4.3 min | -0.230% | 1¢ | ❌ Lost | -$0.15 |
| 12/27 2:44:17 AM | XRP | UP | 42 sec | -0.099% | 0¢ | ❌ Lost | $0.00 |
| 12/27 2:43:15 AM | BTC | UP | 1.8 min | -0.148% | 2¢ | ❌ Lost | -$0.15 |
| 12/27 2:43:01 AM | NEAR | UP | 2.0 min | -0.259% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
