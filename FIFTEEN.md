# 15-Minute 1¢ Study

*Updated Sun Dec 6, 7:36 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5409 finished bets | 1% | $211.65 | +36% | +3.91¢ | $84.50 / $127.15 |

*Expect about **77 buys a day** (~$11.62/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5153 | $96.80 | +18% |
| Volatility model ≥ 2%, hold to the close | 10136 | -$1.25 | -0% |
| Volatility model ≥ 5%, sell at 50¢ | 5409 | -$47.60 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 75000 | 74949 | 274 (0%) | 1.07% | -$5,219.65 (-58%) | Hold to the close: -$5,219.65 (-58%) |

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
| Volatility model | 44459 | 4.5% | 0.4% (178) | -653% | ❌ Worse |
| Momentum model | 44459 | 4.4% | 0.4% (178) | -677% | ❌ Worse |
| Mean-reversion model | 44459 | 7.9% | 0.4% (178) | -797% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 44459 | 178 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10136 | 86 | -0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5409 | 57 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3121 | 35 | +68% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8457 | 63 | -8% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5153 | 46 | +18% | -74% | -73% | -70% |
| Momentum model ≥ 10% | 3344 | 31 | +35% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 18225 | 121 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12682 | 99 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8389 | 72 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 44671 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17706 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12572 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 74949 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 274 | 0% | -$5,219.65 | -58% | — |
| Sell at 2¢ | 3108 | 4% | -$7,925.57 | -88% | 47 sec |
| Sell at 3¢ | 2078 | 3% | -$7,923.23 | -87% | 49 sec |
| Sell at 5¢ | 1401 | 2% | -$7,795.00 | -86% | 63 sec |
| Sell at 10¢ | 847 | 1% | -$7,512.08 | -83% | 65 sec |
| Sell at 25¢ | 460 | 1% | -$6,931.05 | -77% | 80 sec |
| Sell at 50¢ | 294 | 0% | -$6,273.15 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4023 | 19 | 11% | 4% | -55% | -81% | -83% |
| 2–5 min | 24402 | 121 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 18529 | 63 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27982 | 71 | 1% | 0% | -63% | -87% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4999 | 24 | 5% | 2% | -36% | -87% | -87% |
| HYPE | 4984 | 17 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4979 | 20 | 5% | 2% | -48% | -86% | -86% |
| DOGE | 4972 | 14 | 5% | 2% | -63% | -86% | -86% |
| BNB | 4970 | 23 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4964 | 20 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4937 | 25 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 4933 | 20 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4933 | 17 | 4% | 2% | -56% | -88% | -88% |
| WTI | 2603 | 9 | 4% | 2% | -57% | -86% | -87% |
| GOLD | 2591 | 9 | 5% | 2% | -57% | -83% | -84% |
| SILVER | 2537 | 10 | 5% | 2% | -53% | -83% | -84% |
| PLATINUM | 2304 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2257 | 7 | 3% | 1% | -71% | -91% | -91% |
| GBPUSD | 2194 | 8 | 3% | 1% | -66% | -96% | -95% |
| COPPER | 2179 | 6 | 2% | 1% | -74% | -80% | -80% |
| USDJPY | 2158 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2140 | 11 | 2% | 1% | -52% | -78% | -78% |
| PALLADIUM | 2086 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1742 | 7 | 2% | 1% | -62% | -91% | -91% |
| USDCAD | 1628 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1266 | 2 | 2% | 1% | -85% | -96% | -97% |
| 10YRRATE | 606 | 2 | 3% | 1% | -69% | -79% | -78% |
| 30YRRATE | 566 | 0 | 3% | 1% | -100% | -95% | -94% |
| 2YRRATE | 553 | 4 | 4% | 2% | -32% | -60% | -59% |
| 5YRRATE | 549 | 2 | 3% | 2% | -66% | -94% | -95% |
| INX | 174 | 1 | 3% | 1% | -46% | -94% | -96% |
| USDMXN | 145 | 0 | 1% | 1% | -100% | -99% | -98% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 38137 | 142 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 36812 | 132 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6274 | 25 | 2% | 1% | -26% | -79% | -79% |
| 0.05–0.1% | 6907 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 10828 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 14106 | 61 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 6541 | 28 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18646 | 58 | 4% | 2% | -64% | -88% | -88% |
| Morning (6am–12pm) | 17509 | 82 | 4% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 18273 | 77 | 4% | 2% | -50% | -87% | -87% |
| Evening (6pm–12am) | 20521 | 57 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,288 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/6 7:29:47 PM | XRP | UP | 12 sec | -0.205% | 0¢ | ❌ Lost | $0.00 |
| 12/6 7:29:47 PM | ETH | DOWN | 12 sec | -0.021% | 0¢ | ❌ Lost | $0.00 |
| 12/6 7:29:47 PM | COPPER | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 7:29:47 PM | PLATINUM | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 7:29:47 PM | BRENT | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 7:29:47 PM | SILVER | UP | 12 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/6 7:29:47 PM | BTC | DOWN | 12 sec | -0.044% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 7:29:29 PM | DOGE | UP | 31 sec | -0.095% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 7:29:29 PM | BNB | UP | 31 sec | -0.164% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 7:29:29 PM | WTI | DOWN | 31 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/6 7:29:13 PM | NEAR | UP | 47 sec | -0.420% | 0¢ | ❌ Lost | $0.00 |
| 12/6 7:29:13 PM | ZEC | UP | 47 sec | -0.372% | 0¢ | ❌ Lost | $0.00 |
| 12/6 7:29:13 PM | SOL | DOWN | 47 sec | +0.270% | 0¢ | ❌ Lost | $0.00 |
| 12/6 7:29:13 PM | HYPE | UP | 47 sec | -0.276% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 7:28:57 PM | EURUSD | UP | 63 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 7:14:49 PM | AUDUSD | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 7:13:57 PM | GBPUSD | UP | 62 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 7:13:41 PM | BRENT | DOWN | 79 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 7:13:22 PM | ZEC | DOWN | 1.6 min | +0.922% | 0¢ | ❌ Lost | -$0.15 |
| 12/6 7:13:22 PM | SILVER | DOWN | 1.6 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 7:13:22 PM | WTI | DOWN | 1.6 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/6 7:12:50 PM | GOLD | DOWN | 2.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/6 7:12:15 PM | NEAR | DOWN | 2.7 min | +0.801% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 7:11:59 PM | EURUSD | UP | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 7:11:27 PM | PLATINUM | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 7:11:27 PM | PALLADIUM | DOWN | 3.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/6 7:11:08 PM | BNB | DOWN | 3.9 min | +0.722% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 7:11:08 PM | BTC | DOWN | 3.9 min | +0.921% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 7:10:52 PM | XRP | DOWN | 4.1 min | +0.817% | 1¢ | ❌ Lost | -$0.15 |
| 12/6 7:10:52 PM | ETH | DOWN | 4.1 min | +0.675% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
