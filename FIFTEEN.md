# 15-Minute 1¢ Study

*Updated Fri Dec 4, 12:35 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5315 finished bets | 1% | $207.70 | +36% | +3.91¢ | $90.35 / $117.35 |

*Expect about **79 buys a day** (~$11.90/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5033 | $96.45 | +18% |
| Volatility model ≥ 2%, hold to the close | 9894 | $1.05 | +0% |
| Volatility model ≥ 5%, sell at 50¢ | 5315 | -$51.05 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 72872 | 72821 | 267 (0%) | 1.07% | -$5,068.95 (-58%) | Hold to the close: -$5,068.95 (-58%) |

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
| Volatility model | 42949 | 4.6% | 0.4% (172) | -666% | ❌ Worse |
| Momentum model | 42949 | 4.5% | 0.4% (172) | -689% | ❌ Worse |
| Mean-reversion model | 42949 | 7.9% | 0.4% (172) | -809% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42949 | 172 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9894 | 84 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5315 | 56 | +36% | -71% | -70% | -66% |
| Volatility model ≥ 10% | 3078 | 34 | +65% | -62% | -60% | -57% |
| Momentum model ≥ 2% | 8237 | 62 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5033 | 45 | +18% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3283 | 30 | +33% | -65% | -65% | -61% |
| Mean-reversion model ≥ 2% | 17618 | 117 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12280 | 96 | -13% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8150 | 69 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 43161 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 17353 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 12307 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 72821 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 267 | 0% | -$5,068.95 | -58% | — |
| Sell at 2¢ | 2991 | 4% | -$7,707.29 | -88% | 47 sec |
| Sell at 3¢ | 2017 | 3% | -$7,698.32 | -87% | 49 sec |
| Sell at 5¢ | 1361 | 2% | -$7,572.30 | -86% | 63 sec |
| Sell at 10¢ | 831 | 1% | -$7,284.34 | -83% | 65 sec |
| Sell at 25¢ | 447 | 1% | -$6,725.38 | -76% | 80 sec |
| Sell at 50¢ | 286 | 0% | -$6,092.45 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3849 | 18 | 10% | 4% | -56% | -82% | -83% |
| 2–5 min | 23607 | 119 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 18066 | 61 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 27286 | 69 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4834 | 22 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 4814 | 16 | 5% | 2% | -57% | -89% | -88% |
| SOL | 4811 | 20 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 4802 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4801 | 22 | 5% | 2% | -41% | -86% | -85% |
| ETH | 4796 | 19 | 6% | 3% | -50% | -82% | -82% |
| BTC | 4772 | 25 | 5% | 2% | -28% | -86% | -88% |
| NEAR | 4767 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4764 | 17 | 4% | 2% | -54% | -88% | -88% |
| GOLD | 2550 | 9 | 5% | 2% | -57% | -83% | -84% |
| WTI | 2541 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2496 | 10 | 5% | 2% | -52% | -83% | -84% |
| PLATINUM | 2263 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2223 | 7 | 2% | 1% | -71% | -92% | -91% |
| GBPUSD | 2159 | 8 | 3% | 1% | -65% | -96% | -95% |
| COPPER | 2141 | 6 | 2% | 1% | -74% | -79% | -79% |
| USDJPY | 2123 | 6 | 2% | 1% | -74% | -97% | -96% |
| NATGAS | 2097 | 11 | 3% | 1% | -51% | -78% | -77% |
| PALLADIUM | 2051 | 4 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 1704 | 7 | 2% | 1% | -62% | -91% | -90% |
| USDCAD | 1591 | 1 | 2% | 1% | -94% | -96% | -96% |
| BRENT | 1214 | 1 | 2% | 1% | -92% | -96% | -97% |
| 10YRRATE | 591 | 2 | 3% | 1% | -68% | -79% | -77% |
| 30YRRATE | 554 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 541 | 4 | 4% | 2% | -31% | -59% | -58% |
| 5YRRATE | 537 | 2 | 4% | 2% | -65% | -94% | -95% |
| INX | 161 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 123 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 37036 | 139 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35785 | 128 | 4% | 2% | -59% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6227 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6833 | 28 | 3% | 1% | -34% | -89% | -88% |
| 0.1–0.2% | 10682 | 37 | 4% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13622 | 59 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 5782 | 25 | 7% | 3% | -55% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 18086 | 54 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17647 | 76 | 4% | 2% | -49% | -87% | -86% |
| Evening (6pm–12am) | 20028 | 55 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,126 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/4 12:29:34 AM | NATGAS | DOWN | 26 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:29:18 AM | ZEC | DOWN | 42 sec | +0.401% | 0¢ | ❌ Lost | $0.00 |
| 12/4 12:29:03 AM | GBPUSD | UP | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:29:03 AM | USDCAD | DOWN | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:28:45 AM | PLATINUM | DOWN | 74 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:27:57 AM | SOL | DOWN | 2.0 min | +0.549% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:27:57 AM | NEAR | DOWN | 2.0 min | +0.509% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:27:37 AM | HYPE | DOWN | 2.4 min | +0.776% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:27:05 AM | BTC | DOWN | 2.9 min | +0.673% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:26:50 AM | DOGE | DOWN | 3.1 min | +0.534% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:26:50 AM | XRP | DOWN | 3.1 min | +0.623% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:26:50 AM | USDJPY | DOWN | 3.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:26:50 AM | BNB | DOWN | 3.1 min | +0.412% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:26:30 AM | ETH | DOWN | 3.5 min | +0.485% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:25:58 AM | BRENT | UP | 4.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:25:43 AM | WTI | UP | 4.3 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:14:31 AM | EURUSD | UP | 29 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:14:13 AM | ZEC | UP | 46 sec | -0.361% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:13:57 AM | SOL | UP | 62 sec | -0.322% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:13:57 AM | NEAR | UP | 62 sec | -0.567% | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:13:41 AM | COPPER | UP | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:13:25 AM | NATGAS | UP | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:51 AM | GOLD | UP | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:51 AM | ETH | UP | 2.1 min | -0.328% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:35 AM | DOGE | UP | 2.4 min | -0.534% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:35 AM | AUDUSD | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:35 AM | BTC | UP | 2.4 min | -0.641% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:18 AM | HYPE | DOWN | 2.7 min | +0.733% | 1¢ | ❌ Lost | -$0.15 |
| 12/4 12:12:01 AM | USDCAD | DOWN | 3.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/4 12:11:29 AM | SILVER | UP | 3.5 min | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
