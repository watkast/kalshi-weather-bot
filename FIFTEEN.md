# 15-Minute 1¢ Study

*Updated Mon Nov 30, 1:35 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5248 finished bets | 1% | $200.90 | +35% | +3.83¢ | $94.70 / $106.20 |

*Expect about **83 buys a day** (~$12.38/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4964 | $103.80 | +20% |
| Volatility model ≥ 2%, hold to the close | 9769 | $1.90 | +0% |
| Momentum model ≥ 2%, hold to the close | 8123 | -$50.75 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 71632 | 71595 | 263 (0%) | 1.07% | -$4,971.65 (-57%) | Hold to the close: -$4,971.65 (-57%) |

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
| Volatility model | 42422 | 4.6% | 0.4% (171) | -666% | ❌ Worse |
| Momentum model | 42422 | 4.5% | 0.4% (171) | -688% | ❌ Worse |
| Mean-reversion model | 42422 | 7.9% | 0.4% (171) | -807% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 42422 | 171 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9769 | 83 | +0% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5248 | 55 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3042 | 34 | +67% | -61% | -60% | -57% |
| Momentum model ≥ 2% | 8123 | 62 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4964 | 45 | +20% | -73% | -73% | -69% |
| Momentum model ≥ 10% | 3241 | 30 | +35% | -65% | -65% | -60% |
| Mean-reversion model ≥ 2% | 17396 | 116 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 12120 | 95 | -12% | -79% | -78% | -76% |
| Mean-reversion model ≥ 10% | 8041 | 68 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42634 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 16981 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 11980 | 2% | 2% | 1% | 1% | 0% | 0% |
| **All** | 71595 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 263 | 0% | -$4,971.65 | -57% | — |
| Sell at 2¢ | 2936 | 4% | -$7,568.29 | -87% | 47 sec |
| Sell at 3¢ | 1980 | 3% | -$7,559.45 | -87% | 49 sec |
| Sell at 5¢ | 1335 | 2% | -$7,435.90 | -86% | 63 sec |
| Sell at 10¢ | 817 | 1% | -$7,149.38 | -83% | 65 sec |
| Sell at 25¢ | 442 | 1% | -$6,602.63 | -76% | 80 sec |
| Sell at 50¢ | 281 | 0% | -$5,986.90 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3750 | 18 | 10% | 4% | -55% | -82% | -83% |
| 2–5 min | 23203 | 117 | 7% | 3% | -50% | -86% | -86% |
| 1–2 min | 17767 | 60 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 26862 | 68 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4775 | 22 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 4757 | 16 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4753 | 20 | 5% | 2% | -45% | -86% | -86% |
| DOGE | 4743 | 14 | 5% | 2% | -62% | -86% | -86% |
| BNB | 4743 | 22 | 5% | 2% | -41% | -86% | -86% |
| ETH | 4737 | 19 | 6% | 3% | -49% | -82% | -82% |
| BTC | 4715 | 25 | 5% | 2% | -27% | -86% | -88% |
| NEAR | 4707 | 19 | 5% | 2% | -47% | -86% | -86% |
| XRP | 4704 | 16 | 4% | 2% | -56% | -88% | -88% |
| GOLD | 2502 | 8 | 5% | 2% | -61% | -83% | -84% |
| WTI | 2490 | 9 | 4% | 2% | -56% | -86% | -87% |
| SILVER | 2446 | 9 | 5% | 2% | -56% | -83% | -84% |
| PLATINUM | 2213 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2177 | 7 | 3% | 1% | -70% | -91% | -90% |
| GBPUSD | 2119 | 8 | 2% | 1% | -65% | -96% | -95% |
| COPPER | 2099 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2077 | 6 | 2% | 1% | -73% | -97% | -96% |
| NATGAS | 2059 | 10 | 2% | 1% | -55% | -78% | -77% |
| PALLADIUM | 2005 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1653 | 7 | 2% | 1% | -60% | -91% | -90% |
| USDCAD | 1545 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1167 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 569 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 534 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 529 | 4 | 4% | 2% | -29% | -58% | -57% |
| 5YRRATE | 518 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 160 | 1 | 2% | 1% | -42% | -97% | -97% |
| USDMXN | 99 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 36454 | 136 | 4% | 2% | -57% | -88% | -88% |
| DOWN (bought NO) | 35141 | 127 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6166 | 25 | 2% | 1% | -25% | -79% | -79% |
| 0.05–0.1% | 6773 | 27 | 3% | 1% | -35% | -89% | -88% |
| 0.1–0.2% | 10574 | 37 | 5% | 2% | -54% | -89% | -89% |
| 0.2–0.5% | 13443 | 59 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5663 | 25 | 7% | 3% | -54% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 17018 | 52 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 17060 | 82 | 4% | 2% | -45% | -86% | -85% |
| Afternoon (12–6pm) | 17623 | 76 | 4% | 2% | -49% | -86% | -86% |
| Evening (6pm–12am) | 19894 | 53 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,171 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 11/30 1:29:55 PM | DOGE | DOWN | 4 sec | -0.010% | 0¢ | ❌ Lost | $0.00 |
| 11/30 1:29:55 PM | PLATINUM | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 1:29:55 PM | USDMXN | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 1:29:55 PM | GOLD | UP | 4 sec | — | 0¢ | ❌ Lost | $0.00 |
| 11/30 1:29:55 PM | SOL | UP | 4 sec | -0.078% | 0¢ | ❌ Lost | $0.00 |
| 11/30 1:29:55 PM | USDJPY | UP | 4 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 1:29:39 PM | ETH | UP | 20 sec | -0.098% | 0¢ | ❌ Lost | -$0.15 |
| 11/30 1:29:39 PM | NEAR | UP | 20 sec | -0.178% | 0¢ | ❌ Lost | $0.00 |
| 11/30 1:29:39 PM | BTC | UP | 20 sec | -0.273% | 0¢ | ❌ Lost | $0.00 |
| 11/30 1:29:39 PM | XRP | UP | 20 sec | -0.163% | 0¢ | ❌ Lost | $0.00 |
| 11/30 1:29:39 PM | HYPE | UP | 20 sec | -0.109% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 1:29:39 PM | PALLADIUM | UP | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 1:29:39 PM | INX | DOWN | 20 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 1:29:23 PM | SILVER | UP | 36 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 11/30 1:29:23 PM | WTI | UP | 36 sec | — | 0¢ | ❌ Lost | $0.00 |
| 11/30 1:29:23 PM | BNB | UP | 36 sec | -0.103% | 0¢ | ❌ Lost | $0.00 |
| 11/30 1:29:07 PM | GBPUSD | DOWN | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 1:29:07 PM | ZEC | UP | 53 sec | -0.246% | 0¢ | ❌ Lost | $0.00 |
| 11/30 1:29:07 PM | NATGAS | DOWN | 53 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 1:28:49 PM | EURUSD | DOWN | 71 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 1:27:30 PM | USDCAD | DOWN | 2.5 min | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 1:26:26 PM | AUDUSD | DOWN | 3.6 min | — | 3¢ | ❌ Lost | -$0.15 |
| 11/30 1:14:49 PM | SOL | DOWN | 11 sec | +0.080% | 0¢ | ❌ Lost | -$0.15 |
| 11/30 1:14:49 PM | NEAR | UP | 11 sec | +0.044% | 0¢ | ❌ Lost | $0.00 |
| 11/30 1:14:49 PM | XRP | UP | 11 sec | -0.011% | 1¢ | ❌ Lost | -$0.15 |
| 11/30 1:14:49 PM | ZEC | DOWN | 11 sec | +0.176% | 0¢ | ❌ Lost | $0.00 |
| 11/30 1:14:23 PM | PLATINUM | DOWN | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 1:14:23 PM | PALLADIUM | DOWN | 37 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 1:14:08 PM | USDMXN | DOWN | 51 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 11/30 1:14:08 PM | ETH | UP | 51 sec | -0.064% | 1¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
