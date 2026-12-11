# 15-Minute 1¢ Study

*Updated Fri Dec 11, 3:41 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5580 finished bets | 1% | $196.05 | +33% | +3.51¢ | $76.25 / $119.80 |

*Expect about **75 buys a day** (~$11.21/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5318 | $96.40 | +17% |
| Volatility model ≥ 2%, hold to the close | 10506 | -$41.00 | -3% |
| Volatility model ≥ 5%, sell at 50¢ | 5580 | -$63.20 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 78646 | 78576 | 284 (0%) | 1.07% | -$5,518.10 (-58%) | Hold to the close: -$5,518.10 (-58%) |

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
| Volatility model | 46106 | 4.5% | 0.4% (181) | -656% | ❌ Worse |
| Momentum model | 46106 | 4.4% | 0.4% (181) | -680% | ❌ Worse |
| Mean-reversion model | 46106 | 7.9% | 0.4% (181) | -802% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 46106 | 181 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10506 | 86 | -3% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5580 | 57 | +33% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3215 | 35 | +64% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8738 | 65 | -8% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5318 | 47 | +17% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3449 | 31 | +31% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18955 | 122 | -29% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13194 | 100 | -15% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8712 | 73 | -4% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 46318 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 18716 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13542 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 78576 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 284 | 0% | -$5,518.10 | -58% | — |
| Sell at 2¢ | 3281 | 4% | -$8,305.04 | -87% | 47 sec |
| Sell at 3¢ | 2196 | 3% | -$8,301.66 | -87% | 49 sec |
| Sell at 5¢ | 1476 | 2% | -$8,170.70 | -86% | 63 sec |
| Sell at 10¢ | 891 | 1% | -$7,878.89 | -83% | 65 sec |
| Sell at 25¢ | 478 | 1% | -$7,281.92 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,615.60 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4270 | 19 | 10% | 4% | -58% | -82% | -83% |
| 2–5 min | 25652 | 129 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19383 | 64 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 29258 | 72 | 1% | 0% | -64% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5178 | 24 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5169 | 17 | 5% | 2% | -57% | -89% | -88% |
| SOL | 5163 | 21 | 4% | 2% | -47% | -87% | -87% |
| DOGE | 5157 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5151 | 23 | 5% | 2% | -42% | -86% | -86% |
| ETH | 5148 | 21 | 7% | 3% | -48% | -82% | -82% |
| BTC | 5118 | 25 | 5% | 2% | -33% | -86% | -88% |
| XRP | 5118 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5116 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2737 | 10 | 4% | 2% | -55% | -82% | -83% |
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
| UP (bought YES) | 39892 | 150 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38684 | 134 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6400 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7079 | 29 | 3% | 1% | -33% | -89% | -88% |
| 0.1–0.2% | 11145 | 39 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 14806 | 62 | 7% | 3% | -52% | -86% | -85% |
| Over 0.5% | 6873 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19510 | 59 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18107 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 19318 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 21641 | 57 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,223 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/11 3:28:09 PM | XRP | DOWN | 1.9 min | +0.207% | 0¢ | ❌ Lost | $0.00 |
| 12/11 3:27:53 PM | HYPE | DOWN | 2.1 min | +0.166% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 3:27:03 PM | ZEC | DOWN | 2.9 min | +0.430% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 3:26:47 PM | NEAR | DOWN | 3.2 min | +0.439% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 3:26:13 PM | DOGE | DOWN | 3.8 min | +0.245% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 3:25:57 PM | BTC | DOWN | 4.0 min | +0.289% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 3:25:24 PM | SOL | DOWN | 4.6 min | +0.368% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 3:25:24 PM | BNB | DOWN | 4.6 min | +0.170% | 0¢ | ❌ Lost | -$0.15 |
| 12/11 3:25:24 PM | ETH | DOWN | 4.6 min | +0.269% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 3:14:54 PM | SOL | DOWN | 5 sec | +0.029% | 0¢ | ❌ Lost | $0.00 |
| 12/11 3:14:19 PM | NEAR | DOWN | 41 sec | -0.024% | 1¢ | ❌ Lost | $0.00 |
| 12/11 3:13:15 PM | XRP | UP | 1.8 min | -0.117% | 2¢ | ❌ Lost | -$0.15 |
| 12/11 3:12:42 PM | ZEC | UP | 2.3 min | -0.537% | 0¢ | ❌ Lost | $0.00 |
| 12/11 3:11:37 PM | HYPE | DOWN | 3.4 min | +0.406% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 3:11:18 PM | BTC | UP | 3.7 min | -0.277% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 3:11:18 PM | DOGE | UP | 3.7 min | -0.263% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 3:10:31 PM | BNB | UP | 4.5 min | -0.422% | 0¢ | ❌ Lost | $0.00 |
| 12/11 3:10:31 PM | ETH | UP | 4.5 min | -0.324% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 2:59:46 PM | 30YRRATE | UP | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 2:59:46 PM | NEAR | DOWN | 14 sec | +0.118% | 0¢ | ❌ Lost | $0.00 |
| 12/11 2:59:46 PM | SILVER | UP | 14 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/11 2:59:46 PM | GBPUSD | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 2:59:06 PM | PLATINUM | DOWN | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 2:58:50 PM | GOLD | DOWN | 69 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/11 2:58:34 PM | XRP | DOWN | 85 sec | +0.130% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 2:58:34 PM | DOGE | DOWN | 85 sec | +0.125% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 2:58:18 PM | ETH | DOWN | 1.7 min | +0.131% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 2:58:18 PM | HYPE | DOWN | 1.7 min | +0.164% | 0¢ | ❌ Lost | $0.00 |
| 12/11 2:57:44 PM | BTC | DOWN | 2.2 min | +0.154% | 1¢ | ❌ Lost | -$0.15 |
| 12/11 2:57:28 PM | SOL | DOWN | 2.5 min | +0.258% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
