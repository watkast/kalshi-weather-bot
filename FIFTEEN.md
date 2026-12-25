# 15-Minute 1¢ Study

*Updated Fri Dec 25, 8:36 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6387 finished bets | 1% | $178.15 | +26% | +2.79¢ | $91.30 / $86.85 |

*Expect about **72 buys a day** (~$10.84/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6067 | $101.35 | +16% |
| Volatility model ≥ 2%, hold to the close | 12050 | -$55.10 | -4% |
| Momentum model ≥ 2%, hold to the close | 9966 | -$88.10 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 91287 | 91198 | 342 (0%) | 1.07% | -$6,206.55 (-56%) | Hold to the close: -$6,206.55 (-56%) |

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
| Volatility model | 53016 | 4.5% | 0.4% (217) | -638% | ❌ Worse |
| Momentum model | 53016 | 4.4% | 0.4% (217) | -663% | ❌ Worse |
| Mean-reversion model | 53016 | 7.9% | 0.4% (217) | -781% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 53016 | 217 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12050 | 98 | -4% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6387 | 62 | +26% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3700 | 39 | +58% | -65% | -65% | -61% |
| Momentum model ≥ 2% | 9966 | 74 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 6067 | 53 | +16% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 3942 | 35 | +30% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21890 | 143 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15265 | 117 | -14% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10075 | 85 | -4% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 53274 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21680 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16244 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 91198 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 342 | 0% | -$6,206.55 | -56% | — |
| Sell at 2¢ | 3896 | 4% | -$9,547.59 | -87% | 47 sec |
| Sell at 3¢ | 2600 | 3% | -$9,546.55 | -87% | 49 sec |
| Sell at 5¢ | 1727 | 2% | -$9,410.00 | -86% | 63 sec |
| Sell at 10¢ | 1026 | 1% | -$9,062.49 | -82% | 66 sec |
| Sell at 25¢ | 558 | 1% | -$8,363.57 | -76% | 80 sec |
| Sell at 50¢ | 354 | 0% | -$7,555.05 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5232 | 21 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 29850 | 151 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22148 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33953 | 90 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5950 | 22 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5948 | 26 | 5% | 2% | -41% | -87% | -87% |
| ETH | 5938 | 27 | 7% | 3% | -42% | -82% | -82% |
| SOL | 5932 | 24 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5926 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5925 | 27 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5890 | 21 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5887 | 30 | 5% | 2% | -29% | -86% | -88% |
| NEAR | 5878 | 23 | 5% | 2% | -48% | -86% | -87% |
| WTI | 3156 | 11 | 4% | 2% | -56% | -78% | -79% |
| GOLD | 3121 | 10 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 3049 | 12 | 6% | 2% | -53% | -84% | -84% |
| PLATINUM | 2778 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2731 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2700 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2634 | 7 | 2% | 1% | -75% | -82% | -82% |
| NATGAS | 2628 | 11 | 3% | 1% | -61% | -81% | -80% |
| USDJPY | 2627 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2535 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2248 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2114 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1779 | 4 | 2% | 1% | -79% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 489 | 1 | 1% | 0% | -81% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 46080 | 186 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 45118 | 156 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7097 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7994 | 33 | 3% | 1% | -30% | -89% | -89% |
| 0.1–0.2% | 12847 | 44 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 17391 | 82 | 7% | 3% | -45% | -85% | -85% |
| Over 0.5% | 7884 | 33 | 7% | 3% | -56% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22913 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21337 | 99 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 22056 | 107 | 5% | 2% | -43% | -84% | -84% |
| Evening (6pm–12am) | 24892 | 71 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,400 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/25 8:29:23 AM | BRENT | DOWN | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 8:29:07 AM | XRP | DOWN | 53 sec | +0.099% | 0¢ | ❌ Lost | $0.00 |
| 12/25 8:27:11 AM | BNB | DOWN | 2.8 min | +0.254% | 3¢ | ❌ Lost | -$0.15 |
| 12/25 8:27:11 AM | SOL | DOWN | 2.8 min | +0.296% | 2¢ | ❌ Lost | -$0.15 |
| 12/25 8:27:11 AM | ZEC | DOWN | 2.8 min | +0.614% | 28¢ | ❌ Lost | -$0.15 |
| 12/25 8:26:55 AM | HYPE | DOWN | 3.1 min | +0.422% | 1¢ | ❌ Lost | $0.00 |
| 12/25 8:26:55 AM | WTI | DOWN | 3.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:26:39 AM | DOGE | DOWN | 3.4 min | +0.377% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:26:39 AM | ETH | DOWN | 3.4 min | +0.326% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:26:23 AM | BTC | DOWN | 3.6 min | +0.330% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:25:30 AM | NEAR | DOWN | 4.5 min | +0.407% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:14:32 AM | BRENT | DOWN | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 8:14:16 AM | NATGAS | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 8:12:49 AM | HYPE | UP | 2.2 min | -0.286% | 2¢ | ❌ Lost | -$0.15 |
| 12/25 8:12:49 AM | NEAR | UP | 2.2 min | -0.432% | 0¢ | ❌ Lost | $0.00 |
| 12/25 8:12:32 AM | BNB | UP | 2.5 min | -0.249% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:12:32 AM | SOL | UP | 2.5 min | -0.382% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:12:32 AM | ZEC | UP | 2.5 min | -0.675% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:12:12 AM | BTC | UP | 2.8 min | -0.381% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:12:12 AM | DOGE | UP | 2.8 min | -0.459% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:12:12 AM | ETH | UP | 2.8 min | -0.378% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 8:11:40 AM | XRP | UP | 3.3 min | -0.467% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 7:59:48 AM | NEAR | DOWN | 11 sec | +0.018% | 0¢ | ❌ Lost | $0.00 |
| 12/25 7:58:53 AM | HYPE | UP | 67 sec | -0.168% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 7:58:53 AM | ZEC | UP | 67 sec | -0.297% | 0¢ | ❌ Lost | -$0.15 |
| 12/25 7:58:38 AM | BTC | UP | 81 sec | -0.155% | 1¢ | ❌ Lost | -$0.15 |
| 12/25 7:58:38 AM | XRP | UP | 81 sec | -0.233% | 0¢ | ❌ Lost | $0.00 |
| 12/25 7:58:04 AM | BRENT | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/25 7:58:04 AM | WTI | UP | 1.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/25 7:57:48 AM | BNB | UP | 2.2 min | -0.319% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
