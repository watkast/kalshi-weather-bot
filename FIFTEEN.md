# 15-Minute 1¢ Study

*Updated Wed Dec 23, 10:23 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 6312 finished bets | 1% | $186.55 | +27% | +2.96¢ | $81.05 / $105.50 |

*Expect about **73 buys a day** (~$10.89/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5993 | $109.15 | +17% |
| Volatility model ≥ 2%, hold to the close | 11867 | -$32.75 | -2% |
| Momentum model ≥ 2%, hold to the close | 9848 | -$74.75 | -7% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 90050 | 89961 | 340 (0%) | 1.07% | -$6,093.85 (-56%) | Hold to the close: -$6,093.85 (-56%) |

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
| Volatility model | 52197 | 4.5% | 0.4% (217) | -634% | ❌ Worse |
| Momentum model | 52197 | 4.4% | 0.4% (217) | -659% | ❌ Worse |
| Mean-reversion model | 52197 | 7.9% | 0.4% (217) | -775% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 52197 | 217 | -45% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 11867 | 98 | -2% | -77% | -76% | -73% |
| Volatility model ≥ 5% | 6312 | 62 | +27% | -73% | -72% | -68% |
| Volatility model ≥ 10% | 3653 | 39 | +60% | -65% | -64% | -61% |
| Momentum model ≥ 2% | 9848 | 74 | -7% | -79% | -79% | -76% |
| Momentum model ≥ 5% | 5993 | 53 | +17% | -75% | -75% | -71% |
| Momentum model ≥ 10% | 3895 | 35 | +31% | -68% | -68% | -65% |
| Mean-reversion model ≥ 2% | 21543 | 143 | -27% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 15011 | 117 | -13% | -79% | -79% | -77% |
| Mean-reversion model ≥ 10% | 9911 | 85 | -2% | -77% | -77% | -75% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 52454 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 21437 | 4% | 2% | 2% | 1% | 0% | 0% |
| Financials | 16070 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 89961 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 340 | 0% | -$6,093.85 | -56% | — |
| Sell at 2¢ | 3831 | 4% | -$9,451.79 | -87% | 47 sec |
| Sell at 3¢ | 2562 | 3% | -$9,448.67 | -87% | 49 sec |
| Sell at 5¢ | 1703 | 2% | -$9,312.90 | -86% | 63 sec |
| Sell at 10¢ | 1016 | 1% | -$8,962.89 | -83% | 65 sec |
| Sell at 25¢ | 553 | 1% | -$8,267.42 | -76% | 80 sec |
| Sell at 50¢ | 352 | 0% | -$7,455.85 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 15 | 0 | 27% | 20% | -100% | -54% | -31% |
| 5–10 min | 5140 | 21 | 10% | 4% | -61% | -82% | -83% |
| 2–5 min | 29434 | 151 | 8% | 3% | -49% | -85% | -85% |
| 1–2 min | 21875 | 80 | 3% | 2% | -59% | -91% | -91% |
| Under 1 min | 33497 | 88 | 1% | 0% | -61% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| HYPE | 5862 | 22 | 5% | 2% | -50% | -88% | -87% |
| ZEC | 5855 | 26 | 5% | 2% | -40% | -87% | -87% |
| ETH | 5847 | 27 | 7% | 3% | -41% | -82% | -82% |
| SOL | 5840 | 24 | 5% | 2% | -46% | -87% | -87% |
| DOGE | 5835 | 19 | 5% | 2% | -58% | -86% | -86% |
| BNB | 5833 | 27 | 5% | 2% | -39% | -86% | -86% |
| XRP | 5799 | 21 | 4% | 2% | -53% | -88% | -88% |
| BTC | 5797 | 30 | 5% | 2% | -28% | -86% | -87% |
| NEAR | 5786 | 23 | 5% | 2% | -47% | -86% | -87% |
| GOLD | 3099 | 10 | 6% | 2% | -60% | -83% | -84% |
| WTI | 3094 | 11 | 4% | 1% | -55% | -78% | -80% |
| SILVER | 3031 | 12 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2765 | 5 | 3% | 2% | -83% | -95% | -94% |
| EURUSD | 2709 | 11 | 3% | 1% | -62% | -91% | -91% |
| GBPUSD | 2676 | 10 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2614 | 7 | 2% | 1% | -75% | -82% | -82% |
| USDJPY | 2609 | 8 | 2% | 1% | -71% | -92% | -92% |
| NATGAS | 2585 | 11 | 3% | 1% | -60% | -81% | -80% |
| PALLADIUM | 2522 | 5 | 2% | 1% | -81% | -93% | -93% |
| AUDUSD | 2225 | 10 | 3% | 1% | -58% | -91% | -90% |
| USDCAD | 2087 | 5 | 3% | 1% | -78% | -91% | -90% |
| BRENT | 1727 | 3 | 2% | 1% | -84% | -91% | -91% |
| 30YRRATE | 783 | 2 | 2% | 1% | -76% | -96% | -94% |
| 10YRRATE | 763 | 2 | 3% | 1% | -76% | -82% | -81% |
| 5YRRATE | 745 | 3 | 3% | 1% | -62% | -95% | -96% |
| 2YRRATE | 680 | 4 | 3% | 1% | -45% | -67% | -66% |
| USDMXN | 468 | 1 | 1% | 0% | -80% | -79% | -79% |
| INX | 325 | 1 | 3% | 1% | -71% | -95% | -96% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 45473 | 185 | 4% | 2% | -53% | -88% | -87% |
| DOWN (bought NO) | 44488 | 155 | 4% | 2% | -60% | -86% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 7021 | 27 | 2% | 1% | -27% | -81% | -81% |
| 0.05–0.1% | 7886 | 33 | 3% | 1% | -30% | -90% | -89% |
| 0.1–0.2% | 12675 | 44 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 17039 | 82 | 7% | 3% | -44% | -85% | -85% |
| Over 0.5% | 7773 | 33 | 7% | 3% | -55% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 22513 | 65 | 4% | 2% | -67% | -88% | -88% |
| Morning (6am–12pm) | 21005 | 99 | 5% | 2% | -46% | -86% | -86% |
| Afternoon (12–6pm) | 21790 | 106 | 4% | 2% | -42% | -84% | -84% |
| Evening (6pm–12am) | 24653 | 70 | 4% | 2% | -67% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,342 |
| Time from buy to best bounce (bounced bets) | 54 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/23 10:14:54 PM | HYPE | DOWN | 6 sec | -0.041% | 0¢ | ❌ Lost | $0.00 |
| 12/23 10:14:52 PM | COPPER | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 10:14:52 PM | SILVER | DOWN | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 10:14:42 PM | BTC | DOWN | 18 sec | +0.072% | 0¢ | ❌ Lost | $0.00 |
| 12/23 10:14:40 PM | XRP | DOWN | 20 sec | +0.026% | 0¢ | ❌ Lost | $0.00 |
| 12/23 10:14:30 PM | BNB | UP | 30 sec | -0.068% | 0¢ | ❌ Lost | $0.00 |
| 12/23 10:14:30 PM | DOGE | UP | 30 sec | -0.108% | 0¢ | ❌ Lost | $0.00 |
| 12/23 10:14:04 PM | ETH | DOWN | 56 sec | +0.104% | 0¢ | ❌ Lost | $0.00 |
| 12/23 10:13:57 PM | GOLD | DOWN | 62 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/23 10:13:48 PM | ZEC | DOWN | 71 sec | +0.192% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 10:13:25 PM | PALLADIUM | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 10:13:25 PM | PLATINUM | DOWN | 1.6 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 10:13:05 PM | SOL | DOWN | 1.9 min | +0.166% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 10:12:57 PM | BRENT | DOWN | 2.0 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 10:12:09 PM | WTI | DOWN | 2.8 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 10:11:22 PM | NEAR | UP | 3.6 min | -0.368% | 2¢ | ❌ Lost | -$0.15 |
| 12/23 10:09:26 PM | NATGAS | DOWN | 5.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 9:59:53 PM | BNB | DOWN | 7 sec | -0.042% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 9:59:53 PM | WTI | UP | 7 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/23 9:59:53 PM | SOL | UP | 7 sec | +0.005% | 0¢ | ❌ Lost | -$0.15 |
| 12/23 9:59:41 PM | BTC | DOWN | 18 sec | +0.032% | 0¢ | ❌ Lost | $0.00 |
| 12/23 9:59:39 PM | HYPE | DOWN | 20 sec | +0.017% | 0¢ | ❌ Lost | $0.00 |
| 12/23 9:59:15 PM | PLATINUM | DOWN | 44 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 9:59:13 PM | EURUSD | UP | 46 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 9:58:46 PM | GBPUSD | UP | 73 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 9:58:46 PM | USDJPY | DOWN | 73 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 9:58:20 PM | AUDUSD | UP | 1.7 min | — | 0¢ | ❌ Lost | -$0.15 |
| 12/23 9:57:56 PM | XRP | DOWN | 2.1 min | +0.128% | 1¢ | ❌ Lost | -$0.15 |
| 12/23 9:57:15 PM | ZEC | DOWN | 2.7 min | +0.562% | 0¢ | ❌ Lost | $0.00 |
| 12/23 9:55:54 PM | GOLD | DOWN | 4.1 min | — | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
