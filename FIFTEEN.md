# 15-Minute 1¢ Study

*Updated Fri Dec 25, 11:02 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6451 finished bets | 1% | $170.65 | +24% | +2.65¢ | $88.00 / $82.65 |

*Expect about **73 buys a day** (~$10.88/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6115 | $96.40 | +15% |
| Volatility model ≥ 2%, hold to the close | 12178 | -$57.15 | -4% |
| Momentum model ≥ 2%, hold to the close | 10059 | -$99.35 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 91840 | 91751 | 346 (0%) | 1.07% | -$6,211.90 (-56%) | Hold to the close: -$6,211.90 (-56%) |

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
| Volatility model | 53501 | 4.5% | 0.4% (220) | -634% | ❌ Worse |
| Momentum model | 53501 | 4.4% | 0.4% (220) | -659% | ❌ Worse |
| Mean-reversion model | 53501 | 7.9% | 0.4% (220) | -776% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 53501 | 220 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12178 | 99 | -4% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6451 | 62 | +24% | -73% | -72% | -69% |
| Volatility model ≥ 10% | 3729 | 39 | +56% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10059 | 74 | -9% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6115 | 53 | +15% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3972 | 35 | +29% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 22091 | 144 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15403 | 118 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10161 | 85 | -4% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 53759 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21748 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 91751 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 346 | 0% | -$6,211.90 | -56% | — |
| Sell at 2¢ | 3923 | 4% | -$9,587.92 | -87% | 47 sec |
| Sell at 3¢ | 2620 | 3% | -$9,586.10 | -87% | 49 sec |
| Sell at 5¢ | 1740 | 2% | -$9,448.90 | -85% | 63 sec |
| Sell at 10¢ | 1035 | 1% | -$9,098.05 | -82% | 66 sec |
| Sell at 25¢ | 564 | 1% | -$8,391.06 | -76% | 80 sec |
| Sell at 50¢ | 360 | 0% | -$7,561.90 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5271 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 30050 | 153 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22269 | 81 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 34146 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 6003 | 22 | 5% | 2% | -52% | -88% | -87% |
| ZEC | 6002 | 27 | 5% | 2% | -39% | -87% | -87% |
| ETH | 5992 | 27 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5987 | 24 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5979 | 19 | 5% | 2% | -59% | -86% | -86% |
| BNB | 5979 | 27 | 5% | 2% | -41% | -86% | -86% |
| XRP | 5943 | 21 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5941 | 32 | 5% | 2% | -25% | -86% | -88% |
| NEAR | 5933 | 23 | 5% | 2% | -48% | -86% | -87% |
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
| UP (bought YES) | 46361 | 189 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45390 | 157 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7172 | 27 | 2% | 1% | -28% | -81% | -81% |
| 0.05–0.1% | 8045 | 33 | 3% | 1% | -31% | -89% | -89% |
| 0.1–0.2% | 12978 | 45 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 17576 | 84 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7927 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22913 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21479 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22264 | 110 | 5% | 2% | -42% | -83% | -83% |
| Evening (6pm–12am) | 25095 | 72 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,469 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/25 10:59:41 PM | BNB | UP | 19 sec | -0.013% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:59:41 PM | BTC | UP | 19 sec | -0.011% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:59:25 PM | ETH | DOWN | 35 sec | +0.067% | 0¢ | ❌ Lost | $0.00 |
| 12/25 10:59:25 PM | SOL | DOWN | 35 sec | +0.050% | 0¢ | ❌ Lost | $0.00 |
| 12/25 10:59:09 PM | DOGE | DOWN | 51 sec | +0.047% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 10:59:09 PM | NEAR | DOWN | 51 sec | +0.273% | 0¢ | ❌ Lost | $0.00 |
| 12/25 10:58:53 PM | XRP | DOWN | 67 sec | +0.062% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:58:53 PM | ZEC | DOWN | 67 sec | +0.155% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:58:35 PM | HYPE | DOWN | 84 sec | +0.098% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:44:58 PM | ETH | DOWN | 1 sec | +0.027% | 0¢ | ❌ Lost | $0.00 |
| 12/25 10:44:24 PM | XRP | DOWN | 35 sec | +0.050% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:44:08 PM | BTC | DOWN | 51 sec | +0.077% | 0¢ | ❌ Lost | $0.00 |
| 12/25 10:44:08 PM | DOGE | DOWN | 51 sec | +0.002% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:44:08 PM | SOL | DOWN | 51 sec | +0.099% | 0¢ | ❌ Lost | $0.00 |
| 12/25 10:44:08 PM | ZEC | UP | 51 sec | -0.151% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:43:22 PM | HYPE | DOWN | 1.6 min | +0.104% | 0¢ | ❌ Lost | $0.00 |
| 12/25 10:43:06 PM | BNB | DOWN | 1.9 min | +0.111% | 0¢ | ❌ Lost | $0.00 |
| 12/25 10:42:14 PM | NEAR | DOWN | 2.8 min | +0.358% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:29:34 PM | BTC | DOWN | 25 sec | +0.029% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:29:02 PM | ETH | DOWN | 57 sec | +0.087% | 0¢ | ❌ Lost | $0.00 |
| 12/25 10:29:02 PM | SOL | DOWN | 57 sec | +0.121% | 0¢ | ❌ Lost | $0.00 |
| 12/25 10:28:30 PM | ZEC | DOWN | 89 sec | +0.184% | 2¢ | ❌ Lost | -$0.15 |
| 12/25 10:27:58 PM | HYPE | DOWN | 2.0 min | +0.117% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:27:42 PM | BNB | DOWN | 2.3 min | +0.143% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:27:42 PM | DOGE | DOWN | 2.3 min | +0.108% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:27:42 PM | NEAR | DOWN | 2.3 min | +0.382% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:27:42 PM | XRP | DOWN | 2.3 min | +0.150% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:14:51 PM | NEAR | UP | 9 sec | +0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/25 10:13:59 PM | BNB | UP | 61 sec | -0.132% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 10:13:24 PM | HYPE | UP | 1.6 min | -0.136% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
