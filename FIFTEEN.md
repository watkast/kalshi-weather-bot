# 15-Minute 1¢ Study

*Updated Mon Dec 28, 9:21 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6720 finished bets | 1% | $140.80 | +19% | +2.10¢ | $114.85 / $25.95 |

*Expect about **73 buys a day** (~$10.97/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6348 | $71.95 | +11% |
| Momentum model ≥ 2%, hold to the close | 10423 | -$112.45 | -10% |
| Volatility model ≥ 2%, hold to the close | 12649 | -$113.10 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94727 | 94638 | 354 (0%) | 1.07% | -$6,435.75 (-56%) | Hold to the close: -$6,435.75 (-56%) |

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
| Volatility model | 55526 | 4.5% | 0.4% (225) | -640% | ❌ Worse |
| Momentum model | 55526 | 4.4% | 0.4% (225) | -664% | ❌ Worse |
| Mean-reversion model | 55526 | 7.9% | 0.4% (225) | -785% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55526 | 225 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12649 | 99 | -8% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6720 | 62 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3887 | 39 | +50% | -67% | -66% | -62% |
| Momentum model ≥ 2% | 10423 | 76 | -10% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6348 | 53 | +11% | -76% | -75% | -72% |
| Momentum model ≥ 10% | 4125 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22954 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16021 | 118 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10572 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55785 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22222 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16631 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94638 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 354 | 0% | -$6,435.75 | -56% | — |
| Sell at 2¢ | 4087 | 4% | -$9,881.13 | -87% | 47 sec |
| Sell at 3¢ | 2744 | 3% | -$9,873.59 | -87% | 49 sec |
| Sell at 5¢ | 1816 | 2% | -$9,735.35 | -85% | 63 sec |
| Sell at 10¢ | 1073 | 1% | -$9,384.12 | -82% | 66 sec |
| Sell at 25¢ | 582 | 1% | -$8,653.33 | -76% | 80 sec |
| Sell at 50¢ | 370 | 0% | -$7,802.25 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5515 | 22 | 11% | 4% | -62% | -81% | -83% |
| 2–5 min | 31103 | 156 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22887 | 85 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 35118 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6227 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6226 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6218 | 27 | 7% | 3% | -45% | -82% | -82% |
| SOL | 6207 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6207 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6203 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6173 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6165 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6159 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3245 | 12 | 4% | 2% | -53% | -78% | -79% |
| GOLD | 3180 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3112 | 12 | 6% | 3% | -53% | -83% | -84% |
| PLATINUM | 2837 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2787 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2761 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2700 | 12 | 3% | 1% | -59% | -78% | -77% |
| COPPER | 2694 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2683 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2593 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2311 | 11 | 3% | 1% | -56% | -91% | -90% |
| USDCAD | 2169 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1861 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 804 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 780 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 767 | 3 | 3% | 2% | -63% | -95% | -96% |
| 2YRRATE | 693 | 4 | 3% | 1% | -46% | -68% | -67% |
| USDMXN | 537 | 1 | 1% | 1% | -83% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47798 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46840 | 161 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7458 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8433 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13543 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18230 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8059 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23629 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25969 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,649 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 9:14:41 PM | ZEC | DOWN | 18 sec | +0.096% | 0¢ | ❌ Lost | $0.00 |
| 12/28 9:14:25 PM | AUDUSD | DOWN | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:14:25 PM | BRENT | DOWN | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:14:25 PM | ETH | UP | 34 sec | -0.054% | 0¢ | ❌ Lost | $0.00 |
| 12/28 9:14:25 PM | NEAR | DOWN | 34 sec | +0.133% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:14:09 PM | DOGE | UP | 50 sec | -0.136% | 0¢ | ❌ Lost | $0.00 |
| 12/28 9:14:09 PM | SOL | UP | 50 sec | -0.119% | 0¢ | ❌ Lost | $0.00 |
| 12/28 9:13:53 PM | EURUSD | DOWN | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:13:53 PM | USDCAD | UP | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:13:53 PM | WTI | DOWN | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:13:34 PM | BNB | DOWN | 85 sec | +0.071% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 9:13:02 PM | BTC | DOWN | 1.9 min | +0.212% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:13:02 PM | HYPE | DOWN | 1.9 min | +0.150% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 9:12:28 PM | USDMXN | UP | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:10:07 PM | COPPER | DOWN | 4.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:10:07 PM | GOLD | DOWN | 4.9 min | — | 5¢ | ❌ Lost | $0.00 |
| 12/28 9:09:19 PM | USDJPY | UP | 5.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:08:58 PM | PLATINUM | DOWN | 6.0 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/28 9:08:26 PM | GBPUSD | DOWN | 6.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:07:50 PM | NATGAS | UP | 7.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:07:34 PM | PALLADIUM | DOWN | 7.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 9:07:34 PM | SILVER | DOWN | 7.4 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 8:59:57 PM | EURUSD | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 8:59:57 PM | PLATINUM | UP | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 8:59:36 PM | GOLD | UP | 23 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 8:59:36 PM | NATGAS | DOWN | 23 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 8:59:20 PM | AUDUSD | DOWN | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 8:59:20 PM | USDCAD | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 8:58:14 PM | BTC | UP | 1.8 min | -0.141% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 8:58:14 PM | COPPER | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
