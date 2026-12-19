# 15-Minute 1¢ Study

*Updated Fri Dec 18, 11:16 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5886 finished bets | 1% | $219.20 | +35% | +3.72¢ | $88.05 / $131.15 |

*Expect about **72 buys a day** (~$10.77/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5619 | $134.30 | +23% |
| Volatility model ≥ 2%, hold to the close | 11108 | $0.35 | +0% |
| Momentum model ≥ 2%, hold to the close | 9250 | -$21.85 | -2% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 84330 | 84250 | 317 (0%) | 1.07% | -$5,735.60 (-56%) | Hold to the close: -$5,735.60 (-56%) |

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
| Volatility model | 49059 | 4.5% | 0.4% (201) | -635% | ❌ Worse |
| Momentum model | 49059 | 4.4% | 0.4% (201) | -658% | ❌ Worse |
| Mean-reversion model | 49059 | 7.9% | 0.4% (201) | -778% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 49059 | 201 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11108 | 94 | +0% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5886 | 61 | +35% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3394 | 38 | +68% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9250 | 73 | -2% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5619 | 52 | +23% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3660 | 34 | +36% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 20166 | 132 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14038 | 108 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 9253 | 79 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 49271 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20101 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14878 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 84250 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 317 | 0% | -$5,735.60 | -56% | — |
| Sell at 2¢ | 3560 | 4% | -$8,870.00 | -87% | 47 sec |
| Sell at 3¢ | 2390 | 3% | -$8,863.50 | -87% | 49 sec |
| Sell at 5¢ | 1603 | 2% | -$8,725.65 | -86% | 63 sec |
| Sell at 10¢ | 963 | 1% | -$8,408.07 | -83% | 65 sec |
| Sell at 25¢ | 523 | 1% | -$7,756.47 | -76% | 80 sec |
| Sell at 50¢ | 331 | 0% | -$7,001.35 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4748 | 19 | 10% | 4% | -62% | -82% | -84% |
| 2–5 min | 27515 | 142 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20573 | 73 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31400 | 83 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5509 | 26 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5502 | 19 | 5% | 2% | -55% | -88% | -87% |
| SOL | 5490 | 22 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5485 | 17 | 5% | 2% | -60% | -86% | -86% |
| ETH | 5484 | 25 | 7% | 3% | -42% | -82% | -82% |
| BNB | 5474 | 26 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5450 | 19 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5444 | 28 | 5% | 2% | -29% | -86% | -88% |
| NEAR | 5433 | 21 | 5% | 2% | -49% | -86% | -87% |
| WTI | 2922 | 11 | 4% | 1% | -53% | -78% | -79% |
| GOLD | 2916 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2858 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2596 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2550 | 9 | 3% | 1% | -67% | -91% | -91% |
| GBPUSD | 2522 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2456 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2444 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2435 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2362 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2053 | 10 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 1935 | 5 | 3% | 1% | -76% | -90% | -90% |
| BRENT | 1556 | 3 | 2% | 1% | -82% | -90% | -90% |
| 30YRRATE | 708 | 1 | 2% | 1% | -87% | -96% | -94% |
| 10YRRATE | 707 | 2 | 3% | 1% | -74% | -81% | -80% |
| 5YRRATE | 683 | 3 | 3% | 2% | -59% | -95% | -95% |
| 2YRRATE | 636 | 4 | 3% | 1% | -41% | -65% | -65% |
| USDMXN | 365 | 0 | 1% | 1% | -100% | -99% | -99% |
| INX | 275 | 1 | 3% | 1% | -66% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 42661 | 173 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 41589 | 144 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6695 | 26 | 2% | 1% | -27% | -80% | -80% |
| 0.05–0.1% | 7465 | 33 | 3% | 1% | -26% | -89% | -89% |
| 0.1–0.2% | 11845 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15946 | 73 | 7% | 3% | -47% | -85% | -85% |
| Over 0.5% | 7305 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20959 | 62 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19511 | 90 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20444 | 101 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 23336 | 64 | 4% | 2% | -68% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,250 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/18 11:14:55 PM | DOGE | UP | 5 sec | -0.002% | 0¢ | ❌ Lost | $0.00 |
| 12/18 11:14:18 PM | BTC | UP | 42 sec | -0.192% | 0¢ | ❌ Lost | $0.00 |
| 12/18 11:14:18 PM | XRP | UP | 42 sec | -0.151% | 0¢ | ❌ Lost | $0.00 |
| 12/18 11:14:18 PM | SOL | UP | 42 sec | -0.180% | 0¢ | ❌ Lost | $0.00 |
| 12/18 11:14:02 PM | BNB | UP | 58 sec | -0.216% | 0¢ | ❌ Lost | $0.00 |
| 12/18 11:13:46 PM | HYPE | UP | 74 sec | -0.173% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 11:13:46 PM | NEAR | UP | 74 sec | -0.266% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 11:13:46 PM | ZEC | UP | 74 sec | -0.276% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 11:13:31 PM | ETH | UP | 88 sec | -0.236% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:59:56 PM | NEAR | UP | 3 sec | -0.119% | 0¢ | ❌ Lost | $0.00 |
| 12/18 10:59:24 PM | ZEC | UP | 36 sec | -0.227% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:57:42 PM | HYPE | DOWN | 2.3 min | +0.212% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:57:26 PM | SOL | DOWN | 2.6 min | +0.262% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:56:03 PM | BTC | DOWN | 4.0 min | +0.358% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:56:03 PM | XRP | DOWN | 4.0 min | +0.278% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:54:55 PM | ETH | DOWN | 5.1 min | +0.570% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:54:55 PM | BNB | DOWN | 5.1 min | +0.296% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:52:57 PM | DOGE | DOWN | 7.0 min | +0.612% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:44:50 PM | BTC | UP | 10 sec | -0.033% | 0¢ | ❌ Lost | $0.00 |
| 12/18 10:44:31 PM | NEAR | UP | 29 sec | -0.082% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:44:15 PM | BNB | UP | 45 sec | -0.104% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:43:59 PM | XRP | UP | 61 sec | -0.114% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:43:24 PM | SOL | DOWN | 1.6 min | +0.166% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:43:08 PM | ZEC | UP | 1.9 min | -0.348% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:42:52 PM | ETH | DOWN | 2.1 min | +0.192% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:29:36 PM | HYPE | DOWN | 24 sec | +0.064% | 0¢ | ❌ Lost | -$0.15 |
| 12/18 10:28:13 PM | BTC | DOWN | 1.8 min | +0.192% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:27:57 PM | ETH | DOWN | 2.0 min | +0.177% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:27:57 PM | DOGE | DOWN | 2.0 min | +0.246% | 1¢ | ❌ Lost | -$0.15 |
| 12/18 10:25:27 PM | XRP | DOWN | 4.5 min | +0.253% | 2¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
