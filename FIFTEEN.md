# 15-Minute 1¢ Study

*Updated Thu Dec 17, 3:10 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5748 finished bets | 1% | $177.75 | +29% | +3.09¢ | $81.70 / $96.05 |

*Expect about **72 buys a day** (~$10.76/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5485 | $78.85 | +14% |
| Volatility model ≥ 2%, hold to the close | 10826 | -$78.35 | -6% |
| Volatility model ≥ 5%, sell at 50¢ | 5748 | -$81.50 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 81589 | 81507 | 295 (0%) | 1.07% | -$5,712.85 (-58%) | Hold to the close: -$5,712.85 (-58%) |

*In play or awaiting result: 8. Commodity markets can take a few hours to settle.*

## Prediction models

*Each model's chance that our side wins, recorded at the moment we bought. Kalshi's price said about 1%. If a model knows better, only buying when it disagrees with the market should improve results.*

- **Volatility model:** random-walk (Black-Scholes) odds from the gap to the target, time left and the last hour's volatility
- **Momentum model:** same, but assumes the last 5 minutes' trend keeps going
- **Mean-reversion model:** same, but assumes the last 5 minutes' trend reverses

*Models cover the crypto markets (live prices from Coinbase). Readings start with the next watch session (about 12:45 AM MT, Sep 28).*

### How accurate is each model?

| Model | Bets scored | Avg chance it gave | Actual win rate | Accuracy vs market | Verdict |
|---|---|---|---|---|---|
| Volatility model | 47740 | 4.5% | 0.4% (189) | -655% | ❌ Worse |
| Momentum model | 47740 | 4.4% | 0.4% (189) | -679% | ❌ Worse |
| Mean-reversion model | 47740 | 7.9% | 0.4% (189) | -800% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47740 | 189 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10826 | 86 | -6% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5748 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3321 | 35 | +58% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9020 | 65 | -11% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5485 | 47 | +14% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3570 | 31 | +27% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19616 | 124 | -30% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13658 | 102 | -17% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 9010 | 73 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47952 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19396 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 14159 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 81507 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 295 | 0% | -$5,712.85 | -58% | — |
| Sell at 2¢ | 3431 | 4% | -$8,614.79 | -88% | 47 sec |
| Sell at 3¢ | 2299 | 3% | -$8,610.24 | -87% | 49 sec |
| Sell at 5¢ | 1544 | 2% | -$8,475.25 | -86% | 63 sec |
| Sell at 10¢ | 928 | 1% | -$8,179.17 | -83% | 66 sec |
| Sell at 25¢ | 499 | 1% | -$7,561.16 | -77% | 80 sec |
| Sell at 50¢ | 314 | 0% | -$6,869.35 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4500 | 19 | 10% | 4% | -60% | -82% | -83% |
| 2–5 min | 26634 | 134 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 20017 | 68 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 30343 | 74 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5360 | 24 | 5% | 2% | -40% | -87% | -87% |
| HYPE | 5357 | 19 | 5% | 2% | -53% | -89% | -87% |
| SOL | 5344 | 22 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5340 | 16 | 5% | 2% | -61% | -86% | -86% |
| ETH | 5333 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5329 | 25 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5301 | 17 | 4% | 2% | -59% | -88% | -88% |
| NEAR | 5294 | 21 | 5% | 2% | -47% | -86% | -87% |
| BTC | 5294 | 26 | 5% | 2% | -32% | -86% | -87% |
| GOLD | 2821 | 9 | 6% | 2% | -61% | -82% | -83% |
| WTI | 2819 | 10 | 4% | 1% | -56% | -82% | -83% |
| SILVER | 2770 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2517 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2458 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2433 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2377 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2353 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2345 | 11 | 3% | 1% | -56% | -79% | -79% |
| PALLADIUM | 2283 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 1968 | 9 | 2% | 1% | -57% | -91% | -91% |
| USDCAD | 1849 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1464 | 2 | 2% | 1% | -87% | -96% | -96% |
| 10YRRATE | 666 | 2 | 3% | 1% | -72% | -81% | -80% |
| 30YRRATE | 662 | 1 | 3% | 1% | -86% | -96% | -94% |
| 5YRRATE | 638 | 3 | 3% | 2% | -56% | -94% | -95% |
| 2YRRATE | 604 | 4 | 3% | 1% | -38% | -63% | -63% |
| USDMXN | 290 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 238 | 1 | 3% | 1% | -61% | -94% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 41307 | 159 | 4% | 2% | -55% | -88% | -88% |
| DOWN (bought NO) | 40200 | 136 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6577 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7305 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11560 | 41 | 4% | 2% | -52% | -89% | -88% |
| 0.2–0.5% | 15436 | 68 | 7% | 3% | -49% | -85% | -85% |
| Over 0.5% | 7059 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20432 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18640 | 84 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19723 | 90 | 4% | 2% | -46% | -86% | -86% |
| Evening (6pm–12am) | 22712 | 60 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,273 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/17 3:10:24 AM | PALLADIUM | DOWN | 4.6 min | — | — | In play | — |
| 12/17 3:10:07 AM | BTC | DOWN | 4.9 min | +0.362% | — | In play | — |
| 12/17 12:59:46 AM | XRP | UP | 14 sec | -0.066% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:59:27 AM | ETH | UP | 33 sec | -0.092% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:59:27 AM | COPPER | DOWN | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:59:27 AM | BTC | UP | 33 sec | -0.044% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:59:27 AM | WTI | DOWN | 33 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:59:11 AM | SOL | UP | 49 sec | -0.109% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:58:55 AM | ZEC | UP | 65 sec | -0.187% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:58:55 AM | USDMXN | DOWN | 65 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:58:55 AM | BNB | UP | 65 sec | -0.106% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:58:39 AM | GBPUSD | UP | 81 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:58:39 AM | SILVER | UP | 81 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:58:18 AM | PLATINUM | UP | 1.7 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:58:02 AM | USDCAD | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:57:46 AM | GOLD | UP | 2.2 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:57:31 AM | DOGE | DOWN | 2.5 min | +0.231% | 6¢ | ❌ Lost | -$0.15 |
| 12/17 12:57:31 AM | NEAR | DOWN | 2.5 min | +0.231% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:56:56 AM | AUDUSD | UP | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:56:40 AM | USDJPY | DOWN | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:56:40 AM | HYPE | UP | 3.3 min | -0.326% | 4¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:44 AM | GBPUSD | UP | 16 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:44 AM | GOLD | DOWN | 16 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:44:29 AM | USDCAD | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:29 AM | COPPER | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:29 AM | HYPE | UP | 31 sec | -0.107% | 0¢ | ❌ Lost | $0.00 |
| 12/17 12:44:29 AM | NATGAS | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:29 AM | BRENT | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:29 AM | ETH | DOWN | 31 sec | +0.053% | 1¢ | ❌ Lost | -$0.15 |
| 12/17 12:44:29 AM | DOGE | DOWN | 31 sec | +0.136% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
