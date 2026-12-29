# 15-Minute 1¢ Study

*Updated Tue Dec 29, 3:18 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6762 finished bets | 1% | $150.60 | +21% | +2.23¢ | $112.45 / $38.15 |

*Expect about **73 buys a day** (~$10.95/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6388 | $68.20 | +10% |
| Momentum model ≥ 2%, hold to the close | 10492 | -$105.95 | -9% |
| Volatility model ≥ 2%, hold to the close | 12731 | -$108.40 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 95731 | 95642 | 360 (0%) | 1.07% | -$6,470.55 (-56%) | Hold to the close: -$6,470.55 (-56%) |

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
| Volatility model | 55963 | 4.5% | 0.4% (226) | -643% | ❌ Worse |
| Momentum model | 55963 | 4.4% | 0.4% (226) | -667% | ❌ Worse |
| Mean-reversion model | 55963 | 7.9% | 0.4% (226) | -788% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55963 | 226 | -47% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12731 | 100 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6762 | 63 | +21% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3915 | 39 | +49% | -67% | -66% | -63% |
| Momentum model ≥ 2% | 10492 | 77 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6388 | 53 | +10% | -76% | -75% | -73% |
| Momentum model ≥ 10% | 4150 | 35 | +23% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 23111 | 146 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16131 | 119 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10640 | 85 | -9% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 56222 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22518 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16902 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 95642 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 360 | 0% | -$6,470.55 | -56% | — |
| Sell at 2¢ | 4144 | 4% | -$9,985.11 | -87% | 47 sec |
| Sell at 3¢ | 2779 | 3% | -$9,964.74 | -87% | 49 sec |
| Sell at 5¢ | 1840 | 2% | -$9,824.55 | -85% | 63 sec |
| Sell at 10¢ | 1085 | 1% | -$9,431.20 | -82% | 66 sec |
| Sell at 25¢ | 586 | 1% | -$8,702.89 | -76% | 80 sec |
| Sell at 50¢ | 372 | 0% | -$7,851.55 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5597 | 23 | 11% | 4% | -61% | -81% | -83% |
| 2–5 min | 31426 | 157 | 8% | 3% | -51% | -85% | -85% |
| 1–2 min | 23111 | 87 | 3% | 2% | -57% | -91% | -91% |
| Under 1 min | 35493 | 93 | 1% | 0% | -61% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6278 | 27 | 5% | 2% | -42% | -87% | -87% |
| HYPE | 6273 | 23 | 5% | 2% | -52% | -88% | -87% |
| ETH | 6267 | 28 | 7% | 3% | -43% | -82% | -82% |
| BNB | 6256 | 27 | 5% | 2% | -43% | -86% | -86% |
| SOL | 6255 | 25 | 5% | 2% | -47% | -87% | -87% |
| DOGE | 6251 | 19 | 5% | 2% | -61% | -86% | -86% |
| XRP | 6221 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6213 | 33 | 5% | 2% | -26% | -86% | -87% |
| NEAR | 6208 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3282 | 12 | 4% | 2% | -54% | -79% | -79% |
| GOLD | 3215 | 11 | 6% | 2% | -58% | -83% | -84% |
| SILVER | 3153 | 14 | 6% | 3% | -46% | -83% | -80% |
| PLATINUM | 2880 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2820 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2798 | 10 | 3% | 1% | -67% | -95% | -95% |
| NATGAS | 2737 | 12 | 3% | 1% | -59% | -78% | -78% |
| COPPER | 2722 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2716 | 8 | 2% | 1% | -73% | -92% | -92% |
| PALLADIUM | 2631 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2347 | 12 | 3% | 1% | -52% | -91% | -90% |
| USDCAD | 2209 | 5 | 3% | 1% | -79% | -91% | -90% |
| BRENT | 1898 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 823 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 793 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 784 | 3 | 3% | 2% | -64% | -95% | -96% |
| 2YRRATE | 705 | 4 | 3% | 1% | -47% | -68% | -67% |
| USDMXN | 559 | 2 | 2% | 1% | -67% | -80% | -80% |
| INX | 348 | 1 | 3% | 1% | -73% | -96% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 48352 | 198 | 4% | 2% | -52% | -87% | -87% |
| DOWN (bought NO) | 47290 | 162 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7523 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8501 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13677 | 50 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18368 | 85 | 7% | 3% | -47% | -85% | -85% |
| Over 0.5% | 8091 | 33 | 7% | 3% | -57% | -85% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23948 | 70 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22301 | 102 | 5% | 2% | -47% | -87% | -86% |
| Afternoon (12–6pm) | 23219 | 110 | 5% | 2% | -44% | -83% | -83% |
| Evening (6pm–12am) | 26174 | 78 | 4% | 2% | -65% | -89% | -88% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,602 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/29 3:14:44 PM | USDJPY | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:14:28 PM | BNB | DOWN | 32 sec | -0.066% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:14:07 PM | AUDUSD | DOWN | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:13:51 PM | GBPUSD | DOWN | 68 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:13:35 PM | BTC | DOWN | 84 sec | +0.136% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 3:13:35 PM | ETH | DOWN | 84 sec | +0.118% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 3:13:19 PM | DOGE | DOWN | 1.7 min | +0.186% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 3:12:58 PM | SOL | DOWN | 2.0 min | +0.307% | 0¢ | ❌ Lost | -$0.15 |
| 12/29 3:12:26 PM | ZEC | DOWN | 2.5 min | +0.603% | 0¢ | ❌ Lost | $0.00 |
| 12/29 3:11:29 PM | NEAR | DOWN | 3.5 min | +0.587% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 3:11:13 PM | HYPE | DOWN | 3.8 min | +0.622% | 5¢ | ❌ Lost | -$0.15 |
| 12/29 3:11:13 PM | XRP | DOWN | 3.8 min | +0.227% | 2¢ | ❌ Lost | -$0.15 |
| 12/29 2:59:44 PM | 2YRRATE | UP | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:59:44 PM | NATGAS | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:59:44 PM | USDJPY | DOWN | 15 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:59:44 PM | WTI | DOWN | 15 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/29 2:59:28 PM | BRENT | DOWN | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:59:28 PM | EURUSD | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:59:28 PM | GOLD | UP | 31 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:59:28 PM | USDMXN | UP | 31 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:59:12 PM | GBPUSD | UP | 47 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:58:25 PM | 30YRRATE | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:58:09 PM | ZEC | DOWN | 1.8 min | +0.433% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:57:53 PM | COPPER | DOWN | 2.1 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/29 2:57:18 PM | BTC | DOWN | 2.7 min | +0.162% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:57:18 PM | PLATINUM | DOWN | 2.7 min | — | 2¢ | ❌ Lost | -$0.15 |
| 12/29 2:56:26 PM | BNB | DOWN | 3.5 min | +0.101% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:56:26 PM | NEAR | DOWN | 3.5 min | +0.528% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:56:03 PM | DOGE | DOWN | 3.9 min | +0.219% | 1¢ | ❌ Lost | -$0.15 |
| 12/29 2:55:47 PM | ETH | DOWN | 4.2 min | +0.188% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
