# 15-Minute 1¢ Study

*Updated Sun Dec 20, 3:49 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6090 finished bets | 1% | $195.80 | +30% | +3.22¢ | $78.00 / $117.80 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5798 | $114.35 | +19% |
| Volatility model ≥ 2%, hold to the close | 11428 | -$23.00 | -2% |
| Momentum model ≥ 2%, hold to the close | 9511 | -$51.40 | -5% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 85467 | 85386 | 322 (0%) | 1.07% | -$5,783.80 (-56%) | Hold to the close: -$5,783.80 (-56%) |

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
| Volatility model | 50150 | 4.5% | 0.4% (206) | -643% | ❌ Worse |
| Momentum model | 50150 | 4.4% | 0.4% (206) | -667% | ❌ Worse |
| Mean-reversion model | 50150 | 7.9% | 0.4% (206) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50150 | 206 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11428 | 95 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6090 | 61 | +30% | -72% | -71% | -68% |
| Volatility model ≥ 10% | 3529 | 38 | +61% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9511 | 73 | -5% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5798 | 52 | +19% | -74% | -74% | -71% |
| Momentum model ≥ 10% | 3776 | 34 | +31% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20677 | 134 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14408 | 110 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9522 | 80 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50406 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20101 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14879 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 85386 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 322 | 0% | -$5,783.80 | -56% | — |
| Sell at 2¢ | 3608 | 4% | -$8,975.72 | -87% | 47 sec |
| Sell at 3¢ | 2417 | 3% | -$8,971.17 | -87% | 49 sec |
| Sell at 5¢ | 1620 | 2% | -$8,832.80 | -86% | 63 sec |
| Sell at 10¢ | 971 | 1% | -$8,515.79 | -83% | 65 sec |
| Sell at 25¢ | 529 | 1% | -$7,854.81 | -76% | 80 sec |
| Sell at 50¢ | 336 | 0% | -$7,085.80 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4836 | 20 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 27889 | 144 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20841 | 74 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31806 | 84 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5632 | 21 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5630 | 26 | 5% | 2% | -38% | -87% | -87% |
| ETH | 5614 | 25 | 7% | 3% | -43% | -82% | -82% |
| DOGE | 5611 | 18 | 5% | 2% | -58% | -86% | -86% |
| SOL | 5611 | 22 | 5% | 2% | -48% | -87% | -87% |
| BNB | 5605 | 26 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5578 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5566 | 28 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 5559 | 22 | 5% | 2% | -47% | -86% | -87% |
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
| USDCAD | 1936 | 5 | 3% | 1% | -76% | -90% | -90% |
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
| UP (bought YES) | 43194 | 176 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 42192 | 146 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6822 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7642 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12174 | 43 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16290 | 76 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 7419 | 30 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21350 | 64 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19921 | 92 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20675 | 101 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 23440 | 65 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,411 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/20 3:43:39 PM | HYPE | UP | 80 sec | -0.285% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:42:17 PM | BTC | UP | 2.7 min | -0.328% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:41:12 PM | ETH | UP | 3.8 min | -0.454% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:38:41 PM | BNB | UP | 6.3 min | -0.858% | 2¢ | ❌ Lost | -$0.15 |
| 12/20 3:37:31 PM | NEAR | UP | 7.5 min | -1.782% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:37:31 PM | DOGE | UP | 7.5 min | -1.151% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:37:31 PM | XRP | UP | 7.5 min | -0.901% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:37:15 PM | ZEC | UP | 7.8 min | -1.839% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:37:15 PM | SOL | UP | 7.8 min | -1.344% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:29:58 PM | USDCAD | DOWN | 2 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 3:29:05 PM | DOGE | UP | 54 sec | -0.270% | 0¢ | ❌ Lost | $0.00 |
| 12/20 3:29:05 PM | ZEC | UP | 54 sec | -0.292% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 3:28:33 PM | SOL | UP | 87 sec | -0.366% | 0¢ | ❌ Lost | $0.00 |
| 12/20 3:28:33 PM | BNB | UP | 87 sec | -0.271% | 0¢ | ❌ Lost | $0.00 |
| 12/20 3:28:16 PM | BTC | UP | 1.7 min | -0.181% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:28:16 PM | ETH | UP | 1.7 min | -0.229% | 0¢ | ❌ Lost | $0.00 |
| 12/20 3:28:16 PM | NEAR | UP | 1.7 min | -0.465% | 0¢ | ❌ Lost | $0.00 |
| 12/20 3:28:16 PM | XRP | UP | 1.7 min | -0.167% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:27:28 PM | HYPE | UP | 2.5 min | -0.377% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:14:54 PM | BNB | DOWN | 5 sec | -0.040% | 0¢ | ❌ Lost | $0.00 |
| 12/20 3:14:38 PM | XRP | DOWN | 22 sec | +0.038% | 0¢ | ❌ Lost | $0.00 |
| 12/20 3:14:19 PM | NEAR | UP | 40 sec | -0.223% | 0¢ | ❌ Lost | -$0.15 |
| 12/20 3:14:19 PM | SOL | DOWN | 40 sec | +0.084% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:14:03 PM | BTC | DOWN | 56 sec | +0.090% | 0¢ | ❌ Lost | $0.00 |
| 12/20 3:14:03 PM | ETH | DOWN | 56 sec | +0.148% | 0¢ | ❌ Lost | $0.00 |
| 12/20 3:13:47 PM | DOGE | DOWN | 72 sec | +0.182% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:13:47 PM | ZEC | DOWN | 72 sec | +0.238% | 0¢ | ❌ Lost | $0.00 |
| 12/20 2:59:30 PM | ETH | DOWN | 29 sec | +0.052% | 0¢ | ❌ Lost | $0.00 |
| 12/20 2:59:30 PM | XRP | UP | 29 sec | -0.090% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 2:59:09 PM | SOL | DOWN | 51 sec | +0.116% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
