# 15-Minute 1¢ Study

*Updated Mon Dec 28, 1:23 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6679 finished bets | 1% | $144.85 | +20% | +2.17¢ | $102.80 / $42.05 |

*Expect about **73 buys a day** (~$11.00/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6307 | $75.85 | +11% |
| Volatility model ≥ 2%, hold to the close | 12559 | -$102.30 | -7% |
| Momentum model ≥ 2%, hold to the close | 10353 | -$104.80 | -9% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 93847 | 93758 | 352 (0%) | 1.07% | -$6,354.55 (-56%) | Hold to the close: -$6,354.55 (-56%) |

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
| Volatility model | 55126 | 4.5% | 0.4% (224) | -640% | ❌ Worse |
| Momentum model | 55126 | 4.4% | 0.4% (224) | -664% | ❌ Worse |
| Mean-reversion model | 55126 | 7.9% | 0.4% (224) | -785% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55126 | 224 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12559 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6679 | 62 | +20% | -73% | -73% | -69% |
| Volatility model ≥ 10% | 3862 | 39 | +51% | -66% | -65% | -62% |
| Momentum model ≥ 2% | 10353 | 76 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6307 | 53 | +11% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4101 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22788 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 15908 | 118 | -17% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10511 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55384 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21966 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16408 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 93758 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 352 | 0% | -$6,354.55 | -56% | — |
| Sell at 2¢ | 4037 | 4% | -$9,784.93 | -87% | 47 sec |
| Sell at 3¢ | 2709 | 3% | -$9,778.04 | -87% | 49 sec |
| Sell at 5¢ | 1792 | 2% | -$9,641.75 | -85% | 63 sec |
| Sell at 10¢ | 1062 | 1% | -$9,289.33 | -82% | 66 sec |
| Sell at 25¢ | 577 | 1% | -$8,560.68 | -76% | 80 sec |
| Sell at 50¢ | 368 | 0% | -$7,720.55 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5442 | 22 | 10% | 4% | -62% | -82% | -83% |
| 2–5 min | 30788 | 155 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22729 | 84 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 34784 | 91 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6184 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6180 | 22 | 5% | 2% | -53% | -88% | -87% |
| ETH | 6172 | 27 | 7% | 3% | -44% | -82% | -82% |
| BNB | 6162 | 27 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6161 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6160 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6128 | 23 | 4% | 2% | -52% | -88% | -88% |
| BTC | 6121 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6116 | 23 | 5% | 2% | -50% | -86% | -87% |
| WTI | 3215 | 12 | 4% | 2% | -53% | -78% | -79% |
| GOLD | 3148 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3077 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2803 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2763 | 12 | 3% | 1% | -59% | -88% | -88% |
| GBPUSD | 2729 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2667 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2659 | 7 | 2% | 1% | -75% | -82% | -83% |
| USDJPY | 2654 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2561 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2275 | 10 | 3% | 1% | -59% | -91% | -91% |
| USDCAD | 2140 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1836 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 794 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 773 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 756 | 3 | 3% | 1% | -63% | -95% | -96% |
| 2YRRATE | 685 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 512 | 1 | 2% | 1% | -82% | -79% | -79% |
| INX | 327 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47384 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46374 | 159 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7414 | 27 | 2% | 1% | -30% | -82% | -81% |
| 0.05–0.1% | 8365 | 33 | 3% | 1% | -33% | -90% | -89% |
| 0.1–0.2% | 13445 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18063 | 84 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8036 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23372 | 68 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21870 | 99 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22736 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25780 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,660 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 1:14:58 AM | SOL | UP | 2 sec | -0.008% | 0¢ | ❌ Lost | $0.00 |
| 12/28 1:14:41 AM | BTC | UP | 18 sec | -0.020% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:14:41 AM | PALLADIUM | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:14:41 AM | PLATINUM | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:14:19 AM | ETH | UP | 40 sec | -0.072% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:14:19 AM | NEAR | UP | 40 sec | -0.239% | 0¢ | ❌ Lost | $0.00 |
| 12/28 1:14:19 AM | ZEC | UP | 40 sec | -0.252% | 0¢ | ❌ Lost | $0.00 |
| 12/28 1:14:03 AM | NATGAS | DOWN | 56 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:13:31 AM | BNB | UP | 89 sec | -0.214% | 0¢ | ❌ Lost | $0.00 |
| 12/28 1:13:31 AM | XRP | UP | 89 sec | -0.221% | 0¢ | ❌ Lost | $0.00 |
| 12/28 1:13:15 AM | SILVER | DOWN | 1.8 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/28 1:12:59 AM | GOLD | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:12:22 AM | DOGE | UP | 2.6 min | -0.315% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:12:22 AM | HYPE | UP | 2.6 min | -0.328% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 1:12:05 AM | USDCAD | DOWN | 2.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:11:49 AM | USDJPY | DOWN | 3.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:11:17 AM | BRENT | UP | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:11:17 AM | COPPER | DOWN | 3.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 1:10:12 AM | WTI | UP | 4.8 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:59:35 AM | BRENT | UP | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:59:35 AM | USDCAD | DOWN | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:59:35 AM | USDJPY | UP | 25 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:59:35 AM | WTI | UP | 25 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 12:59:16 AM | PALLADIUM | DOWN | 44 sec | — | 2¢ | ❌ Lost | -$0.15 |
| 12/28 12:59:00 AM | GOLD | DOWN | 60 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:59:00 AM | SILVER | DOWN | 60 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:57:53 AM | NEAR | DOWN | 2.1 min | +0.398% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 12:57:37 AM | PLATINUM | DOWN | 2.4 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 12:57:22 AM | BNB | DOWN | 2.6 min | +0.170% | 0¢ | ❌ Lost | $0.00 |
| 12/28 12:57:22 AM | BTC | DOWN | 2.6 min | +0.362% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
