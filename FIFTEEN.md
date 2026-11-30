# 15-Minute 1¢ Study

*Updated Sun Nov 29, 11:54 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5214 finished bets | 1% | $204.65 | +36% | +3.93¢ | $95.60 / $109.05 |

*Expect about **83 buys a day** (~$12.41/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4941 | $105.90 | +20% |
| Volatility model ≥ 2%, hold to the close | 9713 | $8.80 | +1% |
| Momentum model ≥ 2%, hold to the close | 8079 | -$45.80 | -5% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 71057 | 71020 | 263 (0%) | 1.07% | -$4,901.45 (-57%) | Hold to the close: -$4,901.45 (-57%) |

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
| Volatility model | 42173 | 4.6% | 0.4% (171) | -661% | ❌ Worse |
| Momentum model | 42173 | 4.5% | 0.4% (171) | -683% | ❌ Worse |
| Mean-reversion model | 42173 | 7.9% | 0.4% (171) | -802% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42173 | 171 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9713 | 83 | +1% | -76% | -75% | -72% |
| Volatility model ≥ 5% | 5214 | 55 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3024 | 34 | +68% | -61% | -60% | -56% |
| Momentum model ≥ 2% | 8079 | 62 | -5% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4941 | 45 | +20% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3222 | 30 | +35% | -65% | -64% | -60% |
| Mean-reversion model ≥ 2% | 17290 | 116 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12054 | 95 | -12% | -79% | -78% | -76% |
| Mean-reversion model ≥ 10% | 7994 | 68 | -2% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42385 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 16822 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 11813 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 71020 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 263 | 0% | -$4,901.45 | -57% | — |
| Sell at 2¢ | 2925 | 4% | -$7,500.95 | -87% | 47 sec |
| Sell at 3¢ | 1970 | 3% | -$7,493.15 | -87% | 48 sec |
| Sell at 5¢ | 1332 | 2% | -$7,367.65 | -86% | 63 sec |
| Sell at 10¢ | 817 | 1% | -$7,079.18 | -82% | 65 sec |
| Sell at 25¢ | 442 | 1% | -$6,532.43 | -76% | 80 sec |
| Sell at 50¢ | 281 | 0% | -$5,916.70 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3721 | 18 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 23054 | 117 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17627 | 60 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 26605 | 68 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4747 | 22 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 4729 | 16 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4726 | 20 | 5% | 2% | -45% | -86% | -86% |
| BNB | 4716 | 22 | 5% | 2% | -40% | -86% | -85% |
| DOGE | 4714 | 14 | 5% | 2% | -61% | -86% | -86% |
| ETH | 4709 | 19 | 7% | 3% | -49% | -82% | -82% |
| BTC | 4686 | 25 | 5% | 2% | -26% | -86% | -88% |
| NEAR | 4679 | 19 | 5% | 2% | -47% | -85% | -86% |
| XRP | 4679 | 16 | 4% | 2% | -56% | -88% | -88% |
| GOLD | 2480 | 8 | 5% | 2% | -60% | -83% | -84% |
| WTI | 2470 | 9 | 4% | 1% | -55% | -86% | -87% |
| SILVER | 2428 | 9 | 5% | 2% | -55% | -83% | -84% |
| PLATINUM | 2193 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2157 | 7 | 3% | 1% | -70% | -91% | -90% |
| GBPUSD | 2097 | 8 | 2% | 1% | -64% | -96% | -96% |
| COPPER | 2082 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2053 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2036 | 10 | 2% | 1% | -54% | -77% | -77% |
| PALLADIUM | 1983 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1628 | 7 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1525 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1150 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 564 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 526 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 523 | 4 | 4% | 2% | -29% | -58% | -57% |
| 5YRRATE | 514 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 142 | 1 | 2% | 1% | -34% | -96% | -96% |
| USDMXN | 84 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36117 | 136 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 34903 | 127 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6137 | 25 | 2% | 1% | -24% | -79% | -79% |
| 0.05–0.1% | 6735 | 27 | 3% | 1% | -35% | -89% | -88% |
| 0.1–0.2% | 10509 | 37 | 5% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 13354 | 59 | 7% | 3% | -50% | -86% | -85% |
| Over 0.5% | 5635 | 25 | 7% | 3% | -54% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 16881 | 52 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 16746 | 82 | 4% | 2% | -44% | -86% | -85% |
| Afternoon (12–6pm) | 17513 | 76 | 4% | 2% | -49% | -86% | -86% |
| Evening (6pm–12am) | 19880 | 53 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,206 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 11/29 11:44:48 PM | EURUSD | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:44:48 PM | NEAR | UP | 11 sec | -0.167% | 0¢ | ❌ Lost | $0.00 |
| 11/29 11:44:48 PM | USDMXN | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:44:48 PM | GBPUSD | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:44:48 PM | AUDUSD | DOWN | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:44:48 PM | USDCAD | UP | 11 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:44:17 PM | PALLADIUM | UP | 43 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:44:00 PM | ZEC | DOWN | 59 sec | +0.158% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 11:44:00 PM | WTI | DOWN | 59 sec | — | 1¢ | ❌ Lost | $0.00 |
| 11/29 11:44:00 PM | COPPER | DOWN | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:44:00 PM | PLATINUM | UP | 59 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:43:28 PM | HYPE | DOWN | 1.5 min | +0.264% | 0¢ | ❌ Lost | $0.00 |
| 11/29 11:42:53 PM | GOLD | UP | 2.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 11/29 11:42:37 PM | ETH | DOWN | 2.4 min | +0.146% | 3¢ | ❌ Lost | -$0.15 |
| 11/29 11:42:06 PM | DOGE | DOWN | 2.9 min | +0.194% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 11:41:49 PM | BNB | DOWN | 3.2 min | +0.128% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 11:41:49 PM | SOL | DOWN | 3.2 min | +0.243% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 11:41:33 PM | BRENT | DOWN | 3.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:40:28 PM | XRP | DOWN | 4.5 min | +0.276% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 11:29:46 PM | ETH | DOWN | 14 sec | +0.023% | 0¢ | ❌ Lost | $0.00 |
| 11/29 11:29:46 PM | USDMXN | DOWN | 14 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:29:12 PM | COPPER | UP | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:29:12 PM | NATGAS | UP | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:29:12 PM | DOGE | DOWN | 48 sec | +0.049% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:28:56 PM | BTC | DOWN | 64 sec | +0.071% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 11:28:56 PM | PLATINUM | UP | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:28:56 PM | AUDUSD | UP | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:28:40 PM | HYPE | DOWN | 80 sec | +0.207% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 11:28:40 PM | SOL | DOWN | 80 sec | +0.151% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 11:28:40 PM | USDCAD | DOWN | 80 sec | — | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
