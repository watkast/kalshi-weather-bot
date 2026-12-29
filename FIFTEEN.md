# 15-Minute 1¢ Study

*Updated Mon Dec 28, 7:46 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6718 finished bets | 1% | $141.10 | +19% | +2.10¢ | $115.00 / $26.10 |

*Expect about **73 buys a day** (~$10.98/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 6344 | $72.55 | +11% |
| Momentum model ≥ 2%, hold to the close | 10415 | -$111.25 | -9% |
| Volatility model ≥ 2%, hold to the close | 12639 | -$111.60 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 94616 | 94527 | 354 (0%) | 1.07% | -$6,421.95 (-56%) | Hold to the close: -$6,421.95 (-56%) |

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
| Volatility model | 55474 | 4.5% | 0.4% (225) | -640% | ❌ Worse |
| Momentum model | 55474 | 4.4% | 0.4% (225) | -665% | ❌ Worse |
| Mean-reversion model | 55474 | 7.9% | 0.4% (225) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 55474 | 225 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 12639 | 99 | -7% | -77% | -77% | -73% |
| Volatility model ≥ 5% | 6718 | 62 | +19% | -74% | -73% | -70% |
| Volatility model ≥ 10% | 3887 | 39 | +50% | -67% | -66% | -62% |
| Momentum model ≥ 2% | 10415 | 76 | -9% | -79% | -79% | -77% |
| Momentum model ≥ 5% | 6344 | 53 | +11% | -75% | -75% | -72% |
| Momentum model ≥ 10% | 4124 | 35 | +24% | -69% | -69% | -66% |
| Mean-reversion model ≥ 2% | 22937 | 145 | -30% | -81% | -81% | -80% |
| Mean-reversion model ≥ 5% | 16010 | 118 | -18% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 10570 | 85 | -8% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 55733 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 22188 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16606 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 94527 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 354 | 0% | -$6,421.95 | -56% | — |
| Sell at 2¢ | 4078 | 4% | -$9,869.67 | -87% | 47 sec |
| Sell at 3¢ | 2739 | 3% | -$9,861.74 | -87% | 49 sec |
| Sell at 5¢ | 1812 | 2% | -$9,724.15 | -85% | 63 sec |
| Sell at 10¢ | 1072 | 1% | -$9,371.63 | -82% | 66 sec |
| Sell at 25¢ | 582 | 1% | -$8,639.53 | -76% | 80 sec |
| Sell at 50¢ | 370 | 0% | -$7,788.45 | -68% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5502 | 22 | 11% | 4% | -62% | -82% | -83% |
| 2–5 min | 31061 | 156 | 8% | 3% | -50% | -85% | -85% |
| 1–2 min | 22866 | 85 | 3% | 2% | -58% | -91% | -91% |
| Under 1 min | 35083 | 91 | 1% | 0% | -62% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 6222 | 27 | 5% | 2% | -41% | -87% | -87% |
| HYPE | 6220 | 23 | 5% | 2% | -51% | -88% | -87% |
| ETH | 6212 | 27 | 7% | 3% | -44% | -82% | -82% |
| SOL | 6201 | 25 | 5% | 2% | -47% | -87% | -87% |
| BNB | 6201 | 27 | 5% | 2% | -43% | -86% | -86% |
| DOGE | 6197 | 19 | 5% | 2% | -60% | -86% | -86% |
| XRP | 6168 | 23 | 4% | 2% | -52% | -88% | -87% |
| BTC | 6159 | 33 | 5% | 2% | -25% | -86% | -87% |
| NEAR | 6153 | 23 | 5% | 2% | -50% | -86% | -86% |
| WTI | 3241 | 12 | 4% | 2% | -53% | -78% | -79% |
| GOLD | 3175 | 10 | 6% | 2% | -61% | -83% | -84% |
| SILVER | 3107 | 12 | 6% | 3% | -53% | -84% | -84% |
| PLATINUM | 2833 | 5 | 3% | 2% | -84% | -95% | -94% |
| EURUSD | 2783 | 12 | 3% | 1% | -60% | -88% | -88% |
| GBPUSD | 2757 | 10 | 3% | 1% | -66% | -95% | -95% |
| NATGAS | 2695 | 12 | 3% | 1% | -58% | -78% | -77% |
| COPPER | 2689 | 7 | 2% | 1% | -76% | -83% | -83% |
| USDJPY | 2679 | 8 | 2% | 1% | -72% | -92% | -92% |
| PALLADIUM | 2590 | 5 | 2% | 1% | -82% | -93% | -93% |
| AUDUSD | 2306 | 11 | 3% | 1% | -55% | -91% | -90% |
| USDCAD | 2164 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1858 | 5 | 2% | 1% | -75% | -86% | -86% |
| 30YRRATE | 804 | 2 | 2% | 1% | -77% | -96% | -94% |
| 10YRRATE | 780 | 2 | 3% | 1% | -76% | -83% | -82% |
| 5YRRATE | 767 | 3 | 3% | 2% | -63% | -95% | -96% |
| 2YRRATE | 693 | 4 | 3% | 1% | -46% | -68% | -67% |
| USDMXN | 534 | 1 | 1% | 1% | -83% | -80% | -80% |
| INX | 339 | 1 | 3% | 1% | -72% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 47749 | 193 | 4% | 2% | -53% | -87% | -87% |
| DOWN (bought NO) | 46778 | 161 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7457 | 27 | 2% | 1% | -31% | -82% | -81% |
| 0.05–0.1% | 8425 | 33 | 3% | 1% | -34% | -90% | -89% |
| 0.1–0.2% | 13528 | 49 | 4% | 2% | -50% | -89% | -88% |
| 0.2–0.5% | 18207 | 85 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 8054 | 33 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 23629 | 69 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 22060 | 100 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 22980 | 110 | 5% | 2% | -43% | -83% | -83% |
| Evening (6pm–12am) | 25858 | 75 | 4% | 2% | -66% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,648 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/28 7:44:47 PM | BRENT | DOWN | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:44:47 PM | ETH | DOWN | 12 sec | +0.003% | 0¢ | ❌ Lost | $0.00 |
| 12/28 7:44:47 PM | EURUSD | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:44:47 PM | SOL | UP | 12 sec | -0.022% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:44:47 PM | USDJPY | UP | 12 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:44:47 PM | WTI | DOWN | 12 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 7:44:47 PM | XRP | DOWN | 12 sec | +0.026% | 0¢ | ❌ Lost | $0.00 |
| 12/28 7:44:28 PM | AUDUSD | UP | 32 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:44:28 PM | HYPE | UP | 32 sec | -0.099% | 0¢ | ❌ Lost | $0.00 |
| 12/28 7:44:28 PM | ZEC | DOWN | 32 sec | +0.063% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:44:12 PM | BNB | DOWN | 48 sec | +0.028% | 0¢ | ❌ Lost | $0.00 |
| 12/28 7:44:12 PM | DOGE | DOWN | 48 sec | +0.080% | 0¢ | ❌ Lost | $0.00 |
| 12/28 7:44:12 PM | GOLD | DOWN | 48 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/28 7:44:12 PM | NEAR | DOWN | 48 sec | +0.280% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:44:12 PM | PLATINUM | DOWN | 48 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:43:41 PM | PALLADIUM | DOWN | 78 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:42:13 PM | COPPER | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:29:43 PM | USDJPY | UP | 17 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:29:12 PM | GBPUSD | DOWN | 47 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/28 7:28:03 PM | USDCAD | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:28:03 PM | USDMXN | UP | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:27:43 PM | XRP | DOWN | 2.3 min | +0.222% | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:27:27 PM | ETH | DOWN | 2.5 min | +0.192% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 7:27:27 PM | NEAR | DOWN | 2.5 min | +0.359% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 7:27:11 PM | AUDUSD | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:27:11 PM | BNB | DOWN | 2.8 min | +0.148% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 7:27:11 PM | BRENT | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/28 7:27:11 PM | BTC | DOWN | 2.8 min | +0.226% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 7:27:11 PM | DOGE | DOWN | 2.8 min | +0.265% | 1¢ | ❌ Lost | -$0.15 |
| 12/28 7:27:11 PM | SOL | DOWN | 2.8 min | +0.237% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
