# 15-Minute 1¢ Study

*Updated Thu Dec 17, 10:01 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5808 finished bets | 1% | $185.00 | +30% | +3.19¢ | $92.70 / $92.30 |

*Expect about **72 buys a day** (~$10.77/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5538 | $100.70 | +17% |
| Volatility model ≥ 2%, hold to the close | 10945 | -$50.30 | -4% |
| Momentum model ≥ 2%, hold to the close | 9121 | -$77.30 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 82905 | 82825 | 303 (0%) | 1.07% | -$5,763.60 (-58%) | Hold to the close: -$5,763.60 (-58%) |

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
| Volatility model | 48334 | 4.5% | 0.4% (193) | -648% | ❌ Worse |
| Momentum model | 48334 | 4.4% | 0.4% (193) | -670% | ❌ Worse |
| Mean-reversion model | 48334 | 7.9% | 0.4% (193) | -793% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 48334 | 193 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10945 | 89 | -4% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5808 | 58 | +30% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3353 | 36 | +61% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9121 | 68 | -8% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5538 | 49 | +17% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3606 | 32 | +29% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19872 | 126 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13840 | 104 | -16% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9123 | 75 | -6% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 48546 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 19739 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14540 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 82825 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 303 | 0% | -$5,763.60 | -58% | — |
| Sell at 2¢ | 3499 | 4% | -$8,745.86 | -87% | 47 sec |
| Sell at 3¢ | 2338 | 3% | -$8,743.78 | -87% | 49 sec |
| Sell at 5¢ | 1569 | 2% | -$8,607.75 | -86% | 63 sec |
| Sell at 10¢ | 941 | 1% | -$8,296.89 | -83% | 65 sec |
| Sell at 25¢ | 507 | 1% | -$7,669.43 | -77% | 80 sec |
| Sell at 50¢ | 319 | 0% | -$6,956.35 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4638 | 19 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 27033 | 134 | 8% | 3% | -51% | -86% | -86% |
| 1–2 min | 20292 | 71 | 3% | 2% | -61% | -92% | -92% |
| Under 1 min | 30849 | 79 | 1% | 0% | -63% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5428 | 25 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 5421 | 19 | 5% | 2% | -54% | -88% | -87% |
| SOL | 5412 | 22 | 5% | 2% | -47% | -86% | -87% |
| DOGE | 5405 | 17 | 5% | 2% | -59% | -86% | -86% |
| ETH | 5400 | 22 | 7% | 3% | -48% | -82% | -82% |
| BNB | 5393 | 25 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5367 | 18 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5360 | 21 | 5% | 2% | -48% | -86% | -87% |
| BTC | 5360 | 26 | 5% | 2% | -33% | -86% | -88% |
| GOLD | 2871 | 10 | 6% | 2% | -57% | -82% | -83% |
| WTI | 2865 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2819 | 11 | 5% | 2% | -53% | -84% | -84% |
| PLATINUM | 2554 | 5 | 3% | 1% | -82% | -95% | -95% |
| EURUSD | 2504 | 7 | 3% | 1% | -74% | -92% | -91% |
| GBPUSD | 2478 | 10 | 3% | 1% | -62% | -95% | -95% |
| COPPER | 2417 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2402 | 6 | 2% | 1% | -77% | -96% | -95% |
| NATGAS | 2390 | 11 | 3% | 1% | -57% | -80% | -79% |
| PALLADIUM | 2320 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2013 | 10 | 3% | 1% | -54% | -91% | -90% |
| USDCAD | 1895 | 4 | 3% | 1% | -80% | -90% | -90% |
| BRENT | 1503 | 2 | 2% | 1% | -88% | -96% | -96% |
| 10YRRATE | 689 | 2 | 3% | 1% | -73% | -81% | -80% |
| 30YRRATE | 685 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 664 | 3 | 3% | 2% | -58% | -95% | -95% |
| 2YRRATE | 622 | 4 | 3% | 1% | -40% | -64% | -64% |
| USDMXN | 331 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 257 | 1 | 3% | 1% | -64% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41960 | 163 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40865 | 140 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6634 | 25 | 2% | 1% | -29% | -80% | -80% |
| 0.05–0.1% | 7377 | 32 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 11689 | 41 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 15649 | 69 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7182 | 28 | 7% | 3% | -59% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20561 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19102 | 86 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 20169 | 95 | 4% | 2% | -44% | -86% | -86% |
| Evening (6pm–12am) | 22993 | 61 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,255 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 9:59:50 PM | USDJPY | UP | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:59:50 PM | BRENT | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:59:50 PM | PLATINUM | DOWN | 10 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:59:50 PM | WTI | DOWN | 10 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 9:59:16 PM | ZEC | UP | 43 sec | -0.170% | 0¢ | ❌ Lost | $0.00 |
| 12/17 9:59:16 PM | NATGAS | DOWN | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:58:28 PM | BTC | UP | 1.5 min | -0.156% | 1¢ | ❌ Lost | $0.00 |
| 12/17 9:58:28 PM | ETH | UP | 1.5 min | -0.118% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 9:58:28 PM | HYPE | UP | 1.5 min | -0.243% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 9:58:28 PM | AUDUSD | DOWN | 1.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:57:54 PM | SOL | UP | 2.1 min | -0.223% | 0¢ | ❌ Lost | $0.00 |
| 12/17 9:57:38 PM | XRP | UP | 2.4 min | -0.249% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 9:57:38 PM | USDCAD | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:57:05 PM | BNB | UP | 2.9 min | -0.235% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 9:55:58 PM | GBPUSD | DOWN | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:55:58 PM | EURUSD | DOWN | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:55:42 PM | NEAR | UP | 4.3 min | -0.469% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:55:42 PM | DOGE | UP | 4.3 min | -0.356% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 9:44:54 PM | PALLADIUM | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:44:54 PM | PLATINUM | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:44:54 PM | EURUSD | UP | 5 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:44:38 PM | XRP | UP | 22 sec | -0.052% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 9:44:38 PM | COPPER | UP | 22 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:44:02 PM | DOGE | UP | 57 sec | -0.090% | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:43:46 PM | GBPUSD | UP | 73 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:43:32 PM | USDJPY | UP | 87 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:43:32 PM | NEAR | DOWN | 87 sec | +0.235% | 0¢ | ❌ Lost | $0.00 |
| 12/17 9:43:32 PM | BNB | UP | 87 sec | -0.138% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 9:43:32 PM | NATGAS | DOWN | 87 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 9:43:15 PM | ZEC | DOWN | 1.8 min | +0.296% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
