# 15-Minute 1¢ Study

*Updated Sun Dec 20, 4:21 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6092 finished bets | 1% | $195.50 | +30% | +3.21¢ | $77.85 / $117.65 |

*Expect about **73 buys a day** (~$10.92/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5799 | $114.20 | +19% |
| Volatility model ≥ 2%, hold to the close | 11439 | -$24.65 | -2% |
| Momentum model ≥ 2%, hold to the close | 9515 | -$52.00 | -5% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 85487 | 85406 | 322 (0%) | 1.07% | -$5,786.35 (-56%) | Hold to the close: -$5,786.35 (-56%) |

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
| Volatility model | 50168 | 4.5% | 0.4% (206) | -643% | ❌ Worse |
| Momentum model | 50168 | 4.4% | 0.4% (206) | -667% | ❌ Worse |
| Mean-reversion model | 50168 | 7.9% | 0.4% (206) | -786% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 50168 | 206 | -46% | -86% | -86% | -85% |
| Volatility model ≥ 2% | 11439 | 95 | -2% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 6092 | 61 | +30% | -72% | -71% | -68% |
| Volatility model ≥ 10% | 3529 | 38 | +61% | -65% | -64% | -60% |
| Momentum model ≥ 2% | 9515 | 73 | -5% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5799 | 52 | +19% | -74% | -74% | -71% |
| Momentum model ≥ 10% | 3776 | 34 | +31% | -68% | -68% | -64% |
| Mean-reversion model ≥ 2% | 20690 | 134 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14416 | 110 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9527 | 80 | -4% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 50424 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20101 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14881 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 85406 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 322 | 0% | -$5,786.35 | -56% | — |
| Sell at 2¢ | 3608 | 4% | -$8,978.27 | -87% | 47 sec |
| Sell at 3¢ | 2417 | 3% | -$8,973.72 | -87% | 49 sec |
| Sell at 5¢ | 1620 | 2% | -$8,835.35 | -86% | 63 sec |
| Sell at 10¢ | 971 | 1% | -$8,518.34 | -83% | 65 sec |
| Sell at 25¢ | 529 | 1% | -$7,857.36 | -76% | 80 sec |
| Sell at 50¢ | 336 | 0% | -$7,088.35 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4843 | 20 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 27896 | 144 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20846 | 74 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31807 | 84 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5634 | 21 | 5% | 2% | -51% | -88% | -87% |
| ZEC | 5632 | 26 | 5% | 2% | -38% | -87% | -87% |
| ETH | 5616 | 25 | 7% | 3% | -43% | -82% | -82% |
| DOGE | 5613 | 18 | 5% | 2% | -58% | -86% | -86% |
| SOL | 5613 | 22 | 5% | 2% | -49% | -87% | -87% |
| BNB | 5607 | 26 | 5% | 2% | -40% | -86% | -86% |
| XRP | 5580 | 20 | 4% | 2% | -54% | -88% | -88% |
| BTC | 5568 | 28 | 5% | 2% | -30% | -86% | -88% |
| NEAR | 5561 | 22 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2922 | 11 | 4% | 1% | -53% | -78% | -79% |
| GOLD | 2916 | 10 | 6% | 2% | -58% | -82% | -83% |
| SILVER | 2858 | 11 | 5% | 2% | -54% | -84% | -84% |
| PLATINUM | 2596 | 5 | 3% | 1% | -82% | -95% | -94% |
| EURUSD | 2550 | 9 | 3% | 1% | -67% | -91% | -91% |
| GBPUSD | 2522 | 10 | 3% | 1% | -63% | -95% | -95% |
| COPPER | 2456 | 7 | 2% | 1% | -73% | -81% | -81% |
| USDJPY | 2445 | 7 | 2% | 1% | -73% | -96% | -95% |
| NATGAS | 2435 | 11 | 3% | 1% | -58% | -80% | -80% |
| PALLADIUM | 2362 | 4 | 2% | 1% | -84% | -93% | -93% |
| AUDUSD | 2054 | 10 | 3% | 1% | -55% | -91% | -90% |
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
| UP (bought YES) | 43203 | 176 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 42203 | 146 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6822 | 26 | 2% | 1% | -28% | -81% | -80% |
| 0.05–0.1% | 7642 | 33 | 3% | 1% | -28% | -89% | -89% |
| 0.1–0.2% | 12174 | 43 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16299 | 76 | 7% | 3% | -46% | -85% | -85% |
| Over 0.5% | 7428 | 30 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21350 | 64 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19921 | 92 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20695 | 101 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 23440 | 65 | 4% | 2% | -68% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,414 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/20 4:13:02 PM | USDJPY | DOWN | 1.9 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 4:10:23 PM | BTC | DOWN | 4.6 min | +0.545% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 4:10:08 PM | ETH | DOWN | 4.8 min | +0.541% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 4:10:08 PM | DOGE | DOWN | 4.8 min | +0.654% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 4:09:46 PM | AUDUSD | DOWN | 5.2 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/20 4:09:46 PM | NEAR | DOWN | 5.2 min | +0.890% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 4:09:46 PM | BNB | DOWN | 5.2 min | +0.414% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 4:08:11 PM | ZEC | DOWN | 6.8 min | +0.830% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 4:08:11 PM | HYPE | DOWN | 6.8 min | +0.637% | 2¢ | ❌ Lost | -$0.15 |
| 12/20 4:07:55 PM | SOL | DOWN | 7.1 min | +0.838% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 4:07:55 PM | XRP | DOWN | 7.1 min | +0.623% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:59:19 PM | NEAR | UP | 40 sec | -0.289% | 0¢ | ❌ Lost | $0.00 |
| 12/20 3:58:31 PM | DOGE | UP | 89 sec | -0.227% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:58:13 PM | HYPE | UP | 1.8 min | -0.311% | 1¢ | ❌ Lost | $0.00 |
| 12/20 3:58:13 PM | ETH | UP | 1.8 min | -0.229% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:58:13 PM | BNB | UP | 1.8 min | -0.234% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:57:57 PM | ZEC | UP | 2.0 min | -0.529% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:57:57 PM | SOL | UP | 2.0 min | -0.284% | 1¢ | ❌ Lost | -$0.15 |
| 12/20 3:57:41 PM | BTC | UP | 2.3 min | -0.382% | 0¢ | ❌ Lost | $0.00 |
| 12/20 3:57:41 PM | XRP | UP | 2.3 min | -0.324% | 1¢ | ❌ Lost | -$0.15 |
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

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
