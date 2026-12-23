# 15-Minute 1¢ Study

*Updated Wed Dec 23, 1:48 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6277 finished bets | 1% | $176.00 | +26% | +2.80¢ | $82.10 / $93.90 |

*Expect about **73 buys a day** (~$10.88/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5965 | $97.85 | +16% |
| Volatility model ≥ 2%, hold to the close | 11810 | -$40.60 | -3% |
| Momentum model ≥ 2%, hold to the close | 9805 | -$84.10 | -8% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 89499 | 89410 | 338 (0%) | 1.07% | -$6,056.75 (-56%) | Hold to the close: -$6,056.75 (-56%) |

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
| Volatility model | 51919 | 4.5% | 0.4% (216) | -631% | ❌ Worse |
| Momentum model | 51919 | 4.4% | 0.4% (216) | -657% | ❌ Worse |
| Mean-reversion model | 51919 | 7.9% | 0.4% (216) | -772% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 51919 | 216 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11810 | 97 | -3% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6277 | 61 | +26% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3629 | 38 | +57% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9805 | 73 | -8% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5965 | 52 | +16% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3874 | 34 | +28% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21432 | 142 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 14928 | 116 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9852 | 84 | -3% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52176 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21278 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 15956 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 89410 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 338 | 0% | -$6,056.75 | -56% | — |
| Sell at 2¢ | 3809 | 4% | -$9,406.41 | -87% | 47 sec |
| Sell at 3¢ | 2549 | 3% | -$9,402.64 | -87% | 49 sec |
| Sell at 5¢ | 1696 | 2% | -$9,266.35 | -86% | 63 sec |
| Sell at 10¢ | 1014 | 1% | -$8,914.41 | -83% | 66 sec |
| Sell at 25¢ | 551 | 1% | -$8,222.94 | -76% | 80 sec |
| Sell at 50¢ | 350 | 0% | -$7,418.25 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 14 | 0 | 29% | 21% | -100% | -50% | -26% |
| 5–10 min | 5098 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29277 | 150 | 8% | 3% | -49% | -86% | -86% |
| 1–2 min | 21755 | 79 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33266 | 88 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5833 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5822 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5814 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5809 | 24 | 5% | 2% | -46% | -86% | -87% |
| DOGE | 5806 | 19 | 5% | 2% | -57% | -86% | -86% |
| BNB | 5804 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5767 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5764 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5757 | 22 | 5% | 2% | -49% | -86% | -87% |
| GOLD | 3079 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3073 | 11 | 4% | 1% | -55% | -78% | -79% |
| SILVER | 3010 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2742 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2691 | 11 | 3% | 1% | -62% | -91% | -91% |
| GBPUSD | 2656 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2598 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2587 | 7 | 2% | 1% | -75% | -96% | -95% |
| NATGAS | 2566 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2504 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2202 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2075 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1706 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 780 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 762 | 2 | 3% | 1% | -76% | -82% | -81% |
| 5YRRATE | 743 | 3 | 3% | 1% | -62% | -95% | -96% |
| 2YRRATE | 679 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 457 | 1 | 1% | 0% | -80% | -78% | -78% |
| INX | 324 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45207 | 184 | 4% | 2% | -53% | -88% | -88% |
| DOWN (bought NO) | 44203 | 154 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6979 | 26 | 2% | 1% | -29% | -81% | -81% |
| 0.05–0.1% | 7847 | 33 | 3% | 1% | -29% | -89% | -89% |
| 0.1–0.2% | 12590 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 16953 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7747 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22513 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21005 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21532 | 105 | 4% | 2% | -42% | -85% | -85% |
| Evening (6pm–12am) | 24360 | 69 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,339 |
| Time from buy to best bounce (bounced bets) | 53 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/23 1:44:40 PM | USDCAD | DOWN | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:44:40 PM | 2YRRATE | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:44:24 PM | 5YRRATE | UP | 36 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:44:08 PM | 30YRRATE | UP | 52 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:43:32 PM | USDMXN | DOWN | 87 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:43:16 PM | 10YRRATE | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:42:44 PM | HYPE | DOWN | 2.3 min | +0.317% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 1:42:22 PM | BTC | DOWN | 2.6 min | +0.196% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 1:41:12 PM | ZEC | DOWN | 3.8 min | +0.798% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 1:40:40 PM | DOGE | DOWN | 4.3 min | +0.264% | 2¢ | ❌ Lost | -$0.15 |
| 12/23 1:40:40 PM | NEAR | DOWN | 4.3 min | +0.553% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 1:40:40 PM | BNB | DOWN | 4.3 min | +0.172% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 1:40:25 PM | XRP | DOWN | 4.6 min | +0.272% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 1:40:10 PM | SOL | DOWN | 4.8 min | +0.355% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 1:39:54 PM | ETH | DOWN | 5.1 min | +0.286% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 1:29:53 PM | 5YRRATE | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:29:53 PM | WTI | DOWN | 7 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:29:53 PM | INX | UP | 7 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:29:35 PM | GOLD | DOWN | 24 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:29:15 PM | DOGE | DOWN | 44 sec | +0.108% | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:28:59 PM | ETH | DOWN | 60 sec | +0.065% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 1:28:43 PM | USDCAD | UP | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:28:25 PM | COPPER | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:28:25 PM | BTC | DOWN | 1.6 min | +0.127% | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:28:25 PM | NEAR | UP | 1.6 min | -0.303% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 1:28:25 PM | SILVER | DOWN | 1.6 min | — | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:28:25 PM | XRP | DOWN | 1.6 min | +0.130% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 1:28:25 PM | SOL | UP | 1.6 min | -0.212% | 0¢ | ❌ Lost | $0.00 |
| 12/23 1:27:33 PM | BNB | DOWN | 2.4 min | +0.037% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 1:26:41 PM | ZEC | DOWN | 3.3 min | +0.636% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
