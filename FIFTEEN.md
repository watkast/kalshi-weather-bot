# 15-Minute 1¢ Study

*Updated Mon Dec 28, 10:35 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6725 finished bets | 1% | $140.35 | +19% | +2.09¢ | $114.70 / $25.65 |

*Expect about **73 buys a day** (~$10.97/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6352 | $71.65 | +11% |
| Momentum model ≥ 2%, hold to the close | 10431 | -$113.35 | -10% |
| Volatility model ≥ 2%, hold to the close | 12657 | -$114.00 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94821 | 94732 | 354 (0%) | 1.07% | -$6,446.25 (-57%) | Hold to the close: -$6,446.25 (-57%) |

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
| Volatility model | 55566 | 4.5% | 0.4% (225) | -641% | ❌ Worse |
| Momentum model | 55566 | 4.4% | 0.4% (225) | -665% | ❌ Worse |
| Mean-reversion model | 55566 | 7.9% | 0.4% (225) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55566 | 225 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12657 | 99 | -8% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6725 | 62 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3891 | 39 | +50% | -67% | -66% | -62% |
| Momentum model ≥ 2% | 10431 | 76 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6352 | 53 | +11% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 4127 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22966 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16029 | 118 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10578 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55825 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22254 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16653 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94732 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 354 | 0% | -$6,446.25 | -57% | — |
| Sell at 2¢ | 4091 | 4% | -$9,890.59 | -87% | 47 sec |
| Sell at 3¢ | 2747 | 3% | -$9,882.92 | -87% | 49 sec |
| Sell at 5¢ | 1817 | 2% | -$9,745.20 | -85% | 63 sec |
| Sell at 10¢ | 1074 | 1% | -$9,393.31 | -82% | 66 sec |
| Sell at 25¢ | 582 | 1% | -$8,663.83 | -76% | 80 sec |
| Sell at 50¢ | 370 | 0% | -$7,812.75 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5518 | 22 | 11% | 4% | -62% | -81% | -83% |
| 2–5 min | 31124 | 156 | 8% | 3% | -51% | -85% | -85% |
| 1–2 min | 22905 | 85 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 35170 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6232 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6231 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6223 | 27 | 7% | 3% | -45% | -82% | -82% |
| SOL | 6212 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6211 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6206 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6178 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6169 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6163 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3249 | 12 | 4% | 2% | -54% | -78% | -79% |
| GOLD | 3183 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3117 | 12 | 6% | 3% | -54% | -83% | -84% |
| PLATINUM | 2842 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2791 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2766 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2703 | 12 | 3% | 1% | -59% | -78% | -77% |
| COPPER | 2697 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2687 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2598 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2315 | 11 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 2173 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1865 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 804 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 780 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 767 | 3 | 3% | 2% | -63% | -95% | -96% |
| 2YRRATE | 693 | 4 | 3% | 1% | -46% | -68% | -67% |
| USDMXN | 538 | 1 | 1% | 1% | -83% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47858 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46874 | 161 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7473 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8444 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13550 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18236 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8060 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23629 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 26063 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,643 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 10:29:48 PM | ETH | DOWN | 12 sec | +0.014% | 0¢ | ❌ Lost | $0.00 |
| 12/28 10:29:48 PM | EURUSD | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:29:48 PM | WTI | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:29:33 PM | BNB | UP | 27 sec | -0.043% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:29:33 PM | HYPE | DOWN | 27 sec | +0.043% | 0¢ | ❌ Lost | $0.00 |
| 12/28 10:29:33 PM | NEAR | UP | 27 sec | -0.040% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:29:33 PM | SOL | DOWN | 27 sec | +0.011% | 0¢ | ❌ Lost | $0.00 |
| 12/28 10:29:33 PM | XRP | UP | 27 sec | -0.065% | 0¢ | ❌ Lost | $0.00 |
| 12/28 10:29:13 PM | BTC | UP | 47 sec | -0.058% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 10:29:13 PM | GBPUSD | UP | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:28:41 PM | AUDUSD | UP | 79 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:28:02 PM | ZEC | UP | 1.9 min | -0.262% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:27:46 PM | BRENT | UP | 2.2 min | — | 4¢ | ❌ Lost | -$0.15 |
| 12/28 10:27:46 PM | COPPER | UP | 2.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:25:17 PM | SILVER | UP | 4.7 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/28 10:24:45 PM | PALLADIUM | UP | 5.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:24:12 PM | PLATINUM | UP | 5.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:14:40 PM | BTC | UP | 19 sec | -0.021% | 0¢ | ❌ Lost | $0.00 |
| 12/28 10:14:40 PM | ETH | DOWN | 19 sec | +0.065% | 0¢ | ❌ Lost | $0.00 |
| 12/28 10:14:40 PM | SOL | DOWN | 19 sec | +0.025% | 0¢ | ❌ Lost | $0.00 |
| 12/28 10:14:08 PM | PLATINUM | UP | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:14:08 PM | WTI | DOWN | 51 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 10:13:52 PM | BRENT | DOWN | 68 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:13:52 PM | PALLADIUM | UP | 68 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:13:52 PM | USDCAD | DOWN | 68 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:13:52 PM | XRP | UP | 68 sec | -0.182% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 10:13:35 PM | NATGAS | DOWN | 84 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:13:35 PM | SILVER | UP | 84 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 10:13:19 PM | GBPUSD | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 10:13:03 PM | ZEC | DOWN | 1.9 min | +0.276% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
