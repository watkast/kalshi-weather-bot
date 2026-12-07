# 15-Minute 1¢ Study

*Updated Sun Dec 6, 9:41 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5417 finished bets | 1% | $210.75 | +36% | +3.89¢ | $84.35 / $126.40 |

*Expect about **78 buys a day** (~$11.63/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5162 | $95.90 | +17% |
| Volatility model ≥ 2%, hold to the close | 10158 | -$3.95 | -0% |
| Volatility model ≥ 5%, sell at 50¢ | 5417 | -$48.50 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 75155 | 75103 | 274 (0%) | 1.07% | -$5,238.25 (-58%) | Hold to the close: -$5,238.25 (-58%) |

*In play or awaiting result: 7. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 44530 | 4.5% | 0.4% (178) | -653% | ❌ Worse |
| Momentum model | 44530 | 4.4% | 0.4% (178) | -677% | ❌ Worse |
| Mean-reversion model | 44530 | 7.9% | 0.4% (178) | -797% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44530 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10158 | 86 | -0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5417 | 57 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3125 | 35 | +68% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8476 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5162 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3351 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18255 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12699 | 99 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8400 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44742 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17754 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12607 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 75103 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,238.25 | -58% | — |
| Sell at 2¢ | 3114 | 4% | -$7,942.61 | -88% | 47 sec |
| Sell at 3¢ | 2083 | 3% | -$7,939.88 | -87% | 49 sec |
| Sell at 5¢ | 1402 | 2% | -$7,812.95 | -86% | 63 sec |
| Sell at 10¢ | 847 | 1% | -$7,530.68 | -83% | 65 sec |
| Sell at 25¢ | 460 | 1% | -$6,949.65 | -77% | 80 sec |
| Sell at 50¢ | 294 | 0% | -$6,291.75 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4024 | 19 | 11% | 4% | -55% | -81% | -83% |
| 2–5 min | 24449 | 121 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18575 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 28042 | 71 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5007 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 4992 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 4987 | 20 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 4980 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 4978 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4971 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4945 | 25 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 4941 | 20 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4941 | 17 | 4% | 2% | -56% | -88% | -88% |
| WTI | 2610 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2597 | 9 | 5% | 2% | -57% | -83% | -84% |
| SILVER | 2542 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2310 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2263 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2202 | 8 | 2% | 1% | -66% | -96% | -95% |
| COPPER | 2183 | 6 | 2% | 1% | -74% | -80% | -80% |
| USDJPY | 2164 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2147 | 11 | 2% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2092 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1748 | 7 | 2% | 1% | -63% | -91% | -91% |
| USDCAD | 1634 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1273 | 2 | 2% | 1% | -85% | -96% | -97% |
| 10YRRATE | 606 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 553 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 549 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 174 | 1 | 3% | 1% | -46% | -94% | -96% |
| USDMXN | 148 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38216 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36887 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6280 | 25 | 2% | 1% | -26% | -79% | -79% |
| 0.05–0.1% | 6911 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10836 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14133 | 61 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6567 | 28 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18646 | 58 | 4% | 2% | -64% | -88% | -88% |
| Morning (6am–12pm) | 17509 | 82 | 4% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 18273 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20675 | 57 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,286 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/6 9:40:19 PM | GOLD | DOWN | 4.7 min | — | — | In play | — |
| 12/6 9:29:53 PM | ZEC | DOWN | 7 sec | +0.102% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 9:29:33 PM | EURUSD | UP | 27 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 9:29:17 PM | COPPER | UP | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 9:29:17 PM | PLATINUM | UP | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 9:29:01 PM | GOLD | UP | 59 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 9:29:01 PM | BRENT | DOWN | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 9:29:01 PM | BNB | DOWN | 59 sec | +0.044% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 9:28:28 PM | SILVER | UP | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 9:28:28 PM | NATGAS | DOWN | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 9:28:12 PM | GBPUSD | UP | 1.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 9:27:56 PM | HYPE | DOWN | 2.0 min | +0.325% | 3¢ | ❌ Lost | -$0.15 |
| 12/6 9:27:08 PM | BTC | DOWN | 2.9 min | +0.258% | 2¢ | ❌ Lost | -$0.15 |
| 12/6 9:27:08 PM | WTI | DOWN | 2.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 9:26:38 PM | XRP | DOWN | 3.4 min | +0.400% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 9:25:55 PM | SOL | DOWN | 4.1 min | +0.557% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 9:25:55 PM | ETH | DOWN | 4.1 min | +0.447% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 9:25:39 PM | DOGE | DOWN | 4.3 min | +0.564% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 9:25:24 PM | NEAR | DOWN | 4.6 min | +0.772% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 9:25:06 PM | AUDUSD | UP | 4.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 9:25:06 PM | USDCAD | DOWN | 4.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 9:14:59 PM | BTC | UP | 1 sec | -0.090% | 0¢ | ❌ Lost | $0.00 |
| 12/6 9:14:59 PM | WTI | UP | 1 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 9:14:59 PM | PALLADIUM | DOWN | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 9:14:59 PM | BRENT | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 9:14:59 PM | USDCAD | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 9:14:59 PM | GBPUSD | DOWN | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 9:14:59 PM | PLATINUM | UP | 1 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 9:14:39 PM | ETH | UP | 21 sec | -0.101% | 0¢ | ❌ Lost | $0.00 |
| 12/6 9:13:52 PM | EURUSD | DOWN | 67 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
