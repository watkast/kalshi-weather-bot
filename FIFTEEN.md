# 15-Minute 1¢ Study

*Updated Sat Dec 19, 1:01 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5897 finished bets | 1% | $217.70 | +34% | +3.69¢ | $87.30 / $130.40 |

*Expect about **72 buys a day** (~$10.78/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5629 | $133.10 | +22% |
| Volatility model ≥ 2%, hold to the close | 11124 | -$1.45 | -0% |
| Momentum model ≥ 2%, hold to the close | 9261 | -$23.20 | -2% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 84390 | 84310 | 317 (0%) | 1.07% | -$5,741.60 (-56%) | Hold to the close: -$5,741.60 (-56%) |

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
| Volatility model | 49119 | 4.5% | 0.4% (201) | -635% | ❌ Worse |
| Momentum model | 49119 | 4.4% | 0.4% (201) | -658% | ❌ Worse |
| Mean-reversion model | 49119 | 7.9% | 0.4% (201) | -778% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 49119 | 201 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11124 | 94 | -0% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5897 | 61 | +34% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3399 | 38 | +68% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 9261 | 73 | -2% | -79% | -78% | -75% |
| Momentum model ≥ 5% | 5629 | 52 | +22% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3663 | 34 | +35% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 20195 | 132 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14055 | 108 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 9264 | 79 | -2% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 49331 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20101 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14878 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 84310 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 317 | 0% | -$5,741.60 | -56% | — |
| Sell at 2¢ | 3562 | 4% | -$8,875.48 | -87% | 47 sec |
| Sell at 3¢ | 2391 | 3% | -$8,869.11 | -87% | 49 sec |
| Sell at 5¢ | 1603 | 2% | -$8,731.65 | -86% | 63 sec |
| Sell at 10¢ | 963 | 1% | -$8,414.07 | -83% | 65 sec |
| Sell at 25¢ | 523 | 1% | -$7,762.47 | -76% | 80 sec |
| Sell at 50¢ | 331 | 0% | -$7,007.35 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4750 | 19 | 10% | 4% | -62% | -82% | -84% |
| 2–5 min | 27534 | 142 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20589 | 73 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31423 | 83 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5514 | 26 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5509 | 19 | 5% | 2% | -55% | -88% | -87% |
| SOL | 5497 | 22 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 5492 | 17 | 5% | 2% | -60% | -86% | -86% |
| ETH | 5491 | 25 | 7% | 3% | -42% | -82% | -82% |
| BNB | 5481 | 26 | 5% | 2% | -38% | -86% | -86% |
| XRP | 5457 | 19 | 4% | 2% | -55% | -88% | -88% |
| BTC | 5451 | 28 | 5% | 2% | -29% | -86% | -88% |
| NEAR | 5439 | 21 | 5% | 2% | -49% | -86% | -87% |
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
| UP (bought YES) | 42685 | 173 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 41625 | 144 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6702 | 26 | 2% | 1% | -27% | -80% | -80% |
| 0.05–0.1% | 7476 | 33 | 3% | 1% | -26% | -89% | -89% |
| 0.1–0.2% | 11869 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15964 | 73 | 7% | 3% | -47% | -85% | -85% |
| Over 0.5% | 7305 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20994 | 62 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19511 | 90 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20444 | 101 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 23361 | 64 | 4% | 2% | -68% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,258 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/19 12:59:18 AM | NEAR | UP | 42 sec | -0.102% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 12:59:02 AM | SOL | UP | 58 sec | -0.120% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 12:58:31 AM | BNB | DOWN | 88 sec | +0.020% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 12:57:39 AM | HYPE | DOWN | 2.4 min | +0.154% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 12:57:39 AM | DOGE | DOWN | 2.4 min | +0.223% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 12:57:24 AM | BTC | DOWN | 2.6 min | +0.289% | 0¢ | ❌ Lost | $0.00 |
| 12/19 12:54:51 AM | ETH | DOWN | 5.1 min | +0.396% | 2¢ | ❌ Lost | -$0.15 |
| 12/19 12:54:19 AM | XRP | DOWN | 5.7 min | +0.490% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 12:44:39 AM | ZEC | UP | 20 sec | -0.165% | 0¢ | ❌ Lost | $0.00 |
| 12/19 12:44:39 AM | BTC | UP | 20 sec | -0.074% | 0¢ | ❌ Lost | $0.00 |
| 12/19 12:44:19 AM | DOGE | DOWN | 41 sec | +0.141% | 0¢ | ❌ Lost | -$0.15 |
| 12/19 12:44:03 AM | NEAR | DOWN | 57 sec | +0.136% | 0¢ | ❌ Lost | $0.00 |
| 12/19 12:43:47 AM | SOL | DOWN | 73 sec | +0.156% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 12:41:33 AM | HYPE | UP | 3.5 min | -0.309% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 12:41:18 AM | XRP | DOWN | 3.7 min | +0.315% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 12:41:18 AM | BNB | DOWN | 3.7 min | +0.081% | 2¢ | ❌ Lost | -$0.15 |
| 12/19 12:40:57 AM | ETH | DOWN | 4.0 min | +0.339% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 12:29:22 AM | ETH | UP | 38 sec | -0.052% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 12:29:22 AM | SOL | UP | 38 sec | -0.052% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 12:29:22 AM | BTC | DOWN | 38 sec | +0.055% | 0¢ | ❌ Lost | $0.00 |
| 12/19 12:29:06 AM | BNB | UP | 54 sec | -0.101% | 0¢ | ❌ Lost | $0.00 |
| 12/19 12:28:15 AM | ZEC | UP | 1.8 min | -0.291% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 12:27:07 AM | DOGE | UP | 2.9 min | -0.480% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 12:26:00 AM | NEAR | UP | 4.0 min | -0.438% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 12:25:12 AM | HYPE | UP | 4.8 min | -0.420% | 3¢ | ❌ Lost | -$0.15 |
| 12/19 12:25:12 AM | XRP | UP | 4.8 min | -0.327% | 2¢ | ❌ Lost | -$0.15 |
| 12/19 12:14:43 AM | DOGE | DOWN | 16 sec | +0.116% | 0¢ | ❌ Lost | $0.00 |
| 12/19 12:13:52 AM | ETH | DOWN | 67 sec | +0.101% | 0¢ | ❌ Lost | -$0.15 |
| 12/19 12:13:36 AM | XRP | DOWN | 84 sec | +0.139% | 0¢ | ❌ Lost | $0.00 |
| 12/19 12:13:36 AM | BTC | DOWN | 84 sec | +0.098% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
