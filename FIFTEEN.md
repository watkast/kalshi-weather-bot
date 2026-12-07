# 15-Minute 1¢ Study

*Updated Sun Dec 6, 10:33 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5420 finished bets | 1% | $210.60 | +36% | +3.89¢ | $84.35 / $126.25 |

*Expect about **78 buys a day** (~$11.63/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5166 | $95.45 | +17% |
| Volatility model ≥ 2%, hold to the close | 10164 | -$4.40 | -0% |
| Volatility model ≥ 5%, sell at 50¢ | 5420 | -$48.65 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 75223 | 75172 | 274 (0%) | 1.07% | -$5,246.05 (-58%) | Hold to the close: -$5,246.05 (-58%) |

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
| Volatility model | 44565 | 4.5% | 0.4% (178) | -653% | ❌ Worse |
| Momentum model | 44565 | 4.4% | 0.4% (178) | -677% | ❌ Worse |
| Mean-reversion model | 44565 | 7.9% | 0.4% (178) | -797% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44565 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10164 | 86 | -0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5420 | 57 | +36% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3127 | 35 | +68% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8483 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5166 | 46 | +17% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3354 | 31 | +34% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18267 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12702 | 99 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8403 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44777 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17772 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12623 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 75172 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,246.05 | -58% | — |
| Sell at 2¢ | 3117 | 4% | -$7,949.63 | -88% | 47 sec |
| Sell at 3¢ | 2085 | 3% | -$7,946.90 | -88% | 49 sec |
| Sell at 5¢ | 1403 | 2% | -$7,820.10 | -86% | 63 sec |
| Sell at 10¢ | 847 | 1% | -$7,538.48 | -83% | 65 sec |
| Sell at 25¢ | 460 | 1% | -$6,957.45 | -77% | 80 sec |
| Sell at 50¢ | 294 | 0% | -$6,299.55 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4029 | 19 | 11% | 4% | -55% | -81% | -83% |
| 2–5 min | 24469 | 121 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18595 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 28066 | 71 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5011 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 4996 | 17 | 5% | 2% | -56% | -89% | -88% |
| SOL | 4990 | 20 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 4984 | 14 | 5% | 2% | -64% | -86% | -86% |
| BNB | 4982 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4975 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4949 | 25 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 4945 | 20 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4945 | 17 | 4% | 2% | -56% | -88% | -88% |
| WTI | 2612 | 9 | 4% | 2% | -58% | -86% | -87% |
| GOLD | 2599 | 9 | 5% | 2% | -57% | -83% | -84% |
| SILVER | 2544 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2312 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2266 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2205 | 8 | 2% | 1% | -66% | -96% | -95% |
| COPPER | 2186 | 6 | 2% | 1% | -74% | -80% | -80% |
| USDJPY | 2166 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2150 | 11 | 3% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2094 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1750 | 7 | 2% | 1% | -63% | -91% | -91% |
| USDCAD | 1638 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1275 | 2 | 2% | 1% | -85% | -96% | -97% |
| 10YRRATE | 606 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 553 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 549 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 174 | 1 | 3% | 1% | -46% | -94% | -96% |
| USDMXN | 150 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38239 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36933 | 132 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6282 | 25 | 2% | 1% | -26% | -79% | -79% |
| 0.05–0.1% | 6913 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10839 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14151 | 61 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6577 | 28 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18646 | 58 | 4% | 2% | -64% | -88% | -88% |
| Morning (6am–12pm) | 17509 | 82 | 4% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 18273 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20744 | 57 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,287 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/6 10:29:51 PM | ZEC | UP | 8 sec | -0.253% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:29:51 PM | USDMXN | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:29:35 PM | NEAR | UP | 25 sec | -0.273% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:29:35 PM | BNB | DOWN | 25 sec | +0.000% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:29:35 PM | XRP | DOWN | 25 sec | +0.013% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:29:15 PM | USDCAD | UP | 45 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:29:15 PM | ETH | UP | 45 sec | -0.171% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:28:28 PM | AUDUSD | DOWN | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:27:22 PM | GBPUSD | DOWN | 2.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:27:22 PM | DOGE | DOWN | 2.6 min | +0.485% | 3¢ | ❌ Lost | -$0.15 |
| 12/6 10:27:03 PM | BTC | DOWN | 2.9 min | +0.614% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:26:15 PM | EURUSD | DOWN | 3.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:24:50 PM | HYPE | DOWN | 5.2 min | +1.026% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:14:38 PM | GOLD | UP | 21 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:14:20 PM | HYPE | UP | 39 sec | -0.249% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:14:20 PM | BTC | DOWN | 39 sec | +0.213% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:14:20 PM | PALLADIUM | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:14:20 PM | NATGAS | UP | 39 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:14:20 PM | PLATINUM | UP | 39 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:14:04 PM | SILVER | UP | 55 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:13:48 PM | SOL | DOWN | 71 sec | +0.212% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:13:32 PM | GBPUSD | DOWN | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:13:32 PM | COPPER | UP | 88 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:12:40 PM | EURUSD | DOWN | 2.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 10:11:50 PM | ZEC | DOWN | 3.1 min | +0.878% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:11:50 PM | BNB | DOWN | 3.1 min | +0.411% | 0¢ | ❌ Lost | $0.00 |
| 12/6 10:11:50 PM | DOGE | DOWN | 3.1 min | +0.507% | 3¢ | ❌ Lost | -$0.15 |
| 12/6 10:11:34 PM | XRP | DOWN | 3.4 min | +0.448% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:11:34 PM | NEAR | DOWN | 3.4 min | +0.724% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 10:11:18 PM | ETH | DOWN | 3.7 min | +0.690% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
