# 15-Minute 1¢ Study

*Updated Mon Dec 28, 3:09 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6687 finished bets | 1% | $144.10 | +20% | +2.15¢ | $102.50 / $41.60 |

*Expect about **73 buys a day** (~$11.01/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6312 | $75.40 | +11% |
| Volatility model ≥ 2%, hold to the close | 12574 | -$103.95 | -7% |
| Momentum model ≥ 2%, hold to the close | 10363 | -$105.85 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 93974 | 93885 | 352 (0%) | 1.07% | -$6,369.85 (-56%) | Hold to the close: -$6,369.85 (-56%) |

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
| Volatility model | 55187 | 4.5% | 0.4% (224) | -641% | ❌ Worse |
| Momentum model | 55187 | 4.4% | 0.4% (224) | -665% | ❌ Worse |
| Mean-reversion model | 55187 | 7.9% | 0.4% (224) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55187 | 224 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12574 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6687 | 62 | +20% | -73% | -73% | -69% |
| Volatility model ≥ 10% | 3868 | 39 | +50% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10363 | 76 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6312 | 53 | +11% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4104 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22816 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15927 | 118 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10525 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55446 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22004 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16435 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 93885 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 352 | 0% | -$6,369.85 | -56% | — |
| Sell at 2¢ | 4044 | 4% | -$9,798.41 | -87% | 47 sec |
| Sell at 3¢ | 2714 | 3% | -$9,791.39 | -87% | 49 sec |
| Sell at 5¢ | 1796 | 2% | -$9,654.45 | -85% | 63 sec |
| Sell at 10¢ | 1063 | 1% | -$9,303.32 | -82% | 66 sec |
| Sell at 25¢ | 578 | 1% | -$8,572.67 | -76% | 80 sec |
| Sell at 50¢ | 368 | 0% | -$7,735.85 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5452 | 22 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 30831 | 155 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22757 | 84 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 34830 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6191 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6187 | 22 | 5% | 2% | -53% | -88% | -87% |
| ETH | 6179 | 27 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6169 | 27 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6168 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6167 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6135 | 23 | 4% | 2% | -52% | -88% | -88% |
| BTC | 6128 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6122 | 23 | 5% | 2% | -50% | -86% | -87% |
| WTI | 3220 | 12 | 4% | 2% | -53% | -78% | -79% |
| GOLD | 3153 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3082 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2808 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2767 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2734 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2670 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2665 | 7 | 2% | 1% | -75% | -82% | -83% |
| USDJPY | 2658 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2565 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2281 | 10 | 3% | 1% | -59% | -91% | -90% |
| USDCAD | 2143 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1841 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 517 | 1 | 2% | 1% | -82% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47441 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46444 | 159 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7425 | 27 | 2% | 1% | -30% | -82% | -81% |
| 0.05–0.1% | 8375 | 33 | 3% | 1% | -33% | -90% | -89% |
| 0.1–0.2% | 13461 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18083 | 84 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8040 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23499 | 68 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21870 | 99 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22736 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25780 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,658 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 2:59:44 AM | DOGE | DOWN | 16 sec | +0.023% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:59:44 AM | HYPE | DOWN | 16 sec | +0.011% | 0¢ | ❌ Lost | $0.00 |
| 12/28 2:59:44 AM | ZEC | UP | 16 sec | -0.054% | 0¢ | ❌ Lost | $0.00 |
| 12/28 2:59:27 AM | BTC | DOWN | 32 sec | +0.034% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:59:27 AM | ETH | DOWN | 32 sec | +0.011% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:59:27 AM | NEAR | UP | 32 sec | -0.104% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:59:11 AM | AUDUSD | DOWN | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:59:11 AM | BNB | UP | 48 sec | -0.068% | 0¢ | ❌ Lost | $0.00 |
| 12/28 2:59:11 AM | NATGAS | DOWN | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:58:37 AM | SOL | UP | 82 sec | -0.108% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:58:20 AM | USDJPY | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:56:41 AM | GBPUSD | DOWN | 3.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:56:25 AM | PALLADIUM | DOWN | 3.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:56:04 AM | GOLD | DOWN | 3.9 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:55:17 AM | SILVER | DOWN | 4.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:55:17 AM | XRP | DOWN | 4.7 min | +0.208% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:54:42 AM | COPPER | DOWN | 5.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:54:42 AM | PLATINUM | DOWN | 5.3 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:44:28 AM | XRP | UP | 32 sec | -0.078% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:44:12 AM | DOGE | UP | 48 sec | -0.111% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:43:56 AM | SOL | UP | 64 sec | -0.094% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:43:56 AM | USDMXN | UP | 64 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:43:41 AM | BTC | UP | 78 sec | -0.107% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:43:23 AM | HYPE | UP | 1.6 min | -0.178% | 0¢ | ❌ Lost | $0.00 |
| 12/28 2:42:36 AM | BNB | UP | 2.4 min | -0.116% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:42:36 AM | BRENT | DOWN | 2.4 min | — | 3¢ | ❌ Lost | -$0.15 |
| 12/28 2:42:36 AM | ETH | UP | 2.4 min | -0.135% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 2:42:36 AM | EURUSD | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:42:36 AM | PALLADIUM | UP | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 2:42:16 AM | GOLD | UP | 2.7 min | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
