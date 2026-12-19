# 15-Minute 1¢ Study

*Updated Sat Dec 19, 2:49 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5980 finished bets | 1% | $208.55 | +32% | +3.49¢ | $83.70 / $124.85 |

*Expect about **72 buys a day** (~$10.86/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5705 | $125.15 | +21% |
| Volatility model ≥ 2%, hold to the close | 11248 | -$15.85 | -1% |
| Momentum model ≥ 2%, hold to the close | 9361 | -$34.30 | -3% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 84847 | 84767 | 318 (0%) | 1.07% | -$5,774.40 (-56%) | Hold to the close: -$5,774.40 (-56%) |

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
| Volatility model | 49532 | 4.5% | 0.4% (202) | -645% | ❌ Worse |
| Momentum model | 49532 | 4.4% | 0.4% (202) | -668% | ❌ Worse |
| Mean-reversion model | 49532 | 7.9% | 0.4% (202) | -788% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 49532 | 202 | -46% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11248 | 94 | -1% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5980 | 61 | +32% | -72% | -71% | -68% |
| Volatility model ≥ 10% | 3462 | 38 | +64% | -64% | -63% | -59% |
| Momentum model ≥ 2% | 9361 | 73 | -3% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5705 | 52 | +21% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3723 | 34 | +33% | -67% | -67% | -64% |
| Mean-reversion model ≥ 2% | 20376 | 132 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14193 | 108 | -15% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9366 | 79 | -3% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 49788 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 20101 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 14878 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 84767 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 318 | 0% | -$5,774.40 | -56% | — |
| Sell at 2¢ | 3580 | 4% | -$8,917.60 | -87% | 47 sec |
| Sell at 3¢ | 2399 | 3% | -$8,912.79 | -87% | 49 sec |
| Sell at 5¢ | 1609 | 2% | -$8,774.55 | -86% | 63 sec |
| Sell at 10¢ | 964 | 1% | -$8,459.56 | -83% | 65 sec |
| Sell at 25¢ | 524 | 1% | -$7,805.96 | -76% | 80 sec |
| Sell at 50¢ | 332 | 0% | -$7,047.40 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 4777 | 19 | 10% | 4% | -62% | -82% | -84% |
| 2–5 min | 27694 | 143 | 8% | 3% | -49% | -85% | -86% |
| 1–2 min | 20697 | 73 | 3% | 2% | -60% | -91% | -91% |
| Under 1 min | 31585 | 83 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5564 | 26 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5560 | 19 | 5% | 2% | -55% | -88% | -87% |
| SOL | 5546 | 22 | 5% | 2% | -48% | -87% | -87% |
| ETH | 5543 | 25 | 7% | 3% | -43% | -82% | -82% |
| DOGE | 5541 | 17 | 5% | 2% | -60% | -86% | -86% |
| BNB | 5534 | 26 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5510 | 20 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5500 | 28 | 5% | 2% | -29% | -86% | -88% |
| NEAR | 5490 | 21 | 5% | 2% | -49% | -86% | -87% |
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
| UP (bought YES) | 42893 | 174 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 41874 | 144 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6747 | 26 | 2% | 1% | -27% | -80% | -80% |
| 0.05–0.1% | 7538 | 33 | 3% | 1% | -27% | -89% | -89% |
| 0.1–0.2% | 12005 | 41 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 16088 | 74 | 7% | 3% | -47% | -85% | -85% |
| Over 0.5% | 7351 | 30 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 21145 | 63 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 19719 | 90 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 20542 | 101 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 23361 | 64 | 4% | 2% | -68% | -90% | -90% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,327 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/19 2:44:21 PM | BTC | DOWN | 39 sec | +0.089% | 0¢ | ❌ Lost | $0.00 |
| 12/19 2:43:34 PM | BNB | DOWN | 85 sec | +0.112% | 0¢ | ❌ Lost | $0.00 |
| 12/19 2:43:02 PM | DOGE | DOWN | 1.9 min | +0.123% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:42:16 PM | SOL | DOWN | 2.7 min | +0.208% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:42:00 PM | XRP | DOWN | 3.0 min | +0.202% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:42:00 PM | ETH | DOWN | 3.0 min | +0.232% | 0¢ | ❌ Lost | -$0.15 |
| 12/19 2:42:00 PM | HYPE | DOWN | 3.0 min | +0.321% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:39:40 PM | NEAR | DOWN | 5.3 min | +0.647% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:39:24 PM | ZEC | DOWN | 5.6 min | +0.842% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:29:47 PM | ETH | UP | 13 sec | -0.039% | 0¢ | ❌ Lost | $0.00 |
| 12/19 2:29:31 PM | BTC | UP | 29 sec | -0.030% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:29:14 PM | ZEC | UP | 45 sec | -0.254% | 0¢ | ❌ Lost | $0.00 |
| 12/19 2:29:14 PM | DOGE | UP | 45 sec | -0.129% | 0¢ | ❌ Lost | $0.00 |
| 12/19 2:29:14 PM | SOL | UP | 45 sec | -0.102% | 0¢ | ❌ Lost | $0.00 |
| 12/19 2:28:42 PM | HYPE | DOWN | 77 sec | +0.164% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:28:26 PM | XRP | UP | 1.6 min | -0.176% | 0¢ | ❌ Lost | $0.00 |
| 12/19 2:28:26 PM | BNB | UP | 1.6 min | -0.194% | 0¢ | ❌ Lost | -$0.15 |
| 12/19 2:27:11 PM | NEAR | UP | 2.8 min | -0.382% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:14:07 PM | HYPE | UP | 53 sec | -0.148% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:09:49 PM | ZEC | DOWN | 5.2 min | +0.794% | 2¢ | ❌ Lost | -$0.15 |
| 12/19 2:09:18 PM | XRP | DOWN | 5.7 min | +0.507% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:09:18 PM | BTC | DOWN | 5.7 min | +0.582% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:09:18 PM | DOGE | DOWN | 5.7 min | +0.669% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:08:46 PM | BNB | DOWN | 6.2 min | +0.353% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:08:46 PM | ETH | DOWN | 6.2 min | +0.582% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:08:14 PM | NEAR | DOWN | 6.8 min | +1.216% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 2:08:14 PM | SOL | DOWN | 6.8 min | +0.649% | 1¢ | ❌ Lost | -$0.15 |
| 12/19 1:59:57 PM | DOGE | DOWN | 2 sec | -0.008% | 0¢ | ❌ Lost | $0.00 |
| 12/19 1:59:41 PM | ETH | DOWN | 18 sec | +0.034% | 0¢ | ❌ Lost | -$0.15 |
| 12/19 1:59:25 PM | BTC | UP | 34 sec | -0.053% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
