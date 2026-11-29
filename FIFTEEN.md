# 15-Minute 1¢ Study

*Updated Sun Nov 29, 8:11 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5167 finished bets | 1% | $195.15 | +35% | +3.78¢ | $98.90 / $96.25 |

*Expect about **83 buys a day** (~$12.43/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 4898 | $96.25 | +19% |
| Volatility model ≥ 2%, hold to the close | 9617 | $5.75 | +1% |
| Momentum model ≥ 2%, hold to the close | 8002 | -$51.10 | -6% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 70431 | 70394 | 262 (0%) | 1.07% | -$4,837.60 (-57%) | Hold to the close: -$4,837.60 (-57%) |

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
| Volatility model | 41830 | 4.6% | 0.4% (170) | -663% | ❌ Worse |
| Momentum model | 41830 | 4.5% | 0.4% (170) | -685% | ❌ Worse |
| Mean-reversion model | 41830 | 7.9% | 0.4% (170) | -803% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 41830 | 170 | -47% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 9617 | 82 | +1% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5167 | 54 | +35% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3002 | 33 | +64% | -61% | -60% | -56% |
| Momentum model ≥ 2% | 8002 | 61 | -6% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 4898 | 44 | +19% | -73% | -73% | -70% |
| Momentum model ≥ 10% | 3196 | 29 | +32% | -64% | -64% | -60% |
| Mean-reversion model ≥ 2% | 17109 | 115 | -26% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 11918 | 94 | -12% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 7915 | 67 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 42042 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 16665 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 11687 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 70394 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 262 | 0% | -$4,837.60 | -57% | — |
| Sell at 2¢ | 2891 | 4% | -$7,431.94 | -87% | 47 sec |
| Sell at 3¢ | 1942 | 3% | -$7,426.22 | -87% | 48 sec |
| Sell at 5¢ | 1314 | 2% | -$7,301.50 | -86% | 63 sec |
| Sell at 10¢ | 808 | 1% | -$7,013.12 | -82% | 65 sec |
| Sell at 25¢ | 434 | 1% | -$6,481.06 | -76% | 80 sec |
| Sell at 50¢ | 276 | 0% | -$5,872.60 | -69% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 3675 | 18 | 10% | 4% | -54% | -82% | -83% |
| 2–5 min | 22812 | 117 | 7% | 3% | -49% | -86% | -86% |
| 1–2 min | 17483 | 60 | 3% | 2% | -62% | -92% | -92% |
| Under 1 min | 26411 | 67 | 1% | 0% | -63% | -86% | -86% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 4708 | 22 | 5% | 2% | -38% | -87% | -87% |
| HYPE | 4690 | 16 | 4% | 2% | -56% | -89% | -88% |
| SOL | 4687 | 20 | 4% | 2% | -44% | -86% | -86% |
| BNB | 4680 | 22 | 5% | 2% | -40% | -86% | -85% |
| DOGE | 4678 | 14 | 5% | 2% | -61% | -86% | -86% |
| ETH | 4670 | 19 | 6% | 3% | -49% | -82% | -82% |
| BTC | 4649 | 25 | 5% | 2% | -26% | -86% | -88% |
| NEAR | 4640 | 18 | 5% | 2% | -49% | -85% | -86% |
| XRP | 4640 | 16 | 4% | 2% | -56% | -88% | -88% |
| GOLD | 2456 | 8 | 5% | 2% | -60% | -83% | -84% |
| WTI | 2451 | 9 | 4% | 2% | -55% | -86% | -87% |
| SILVER | 2406 | 9 | 5% | 2% | -55% | -83% | -84% |
| PLATINUM | 2173 | 5 | 3% | 1% | -79% | -95% | -95% |
| EURUSD | 2134 | 7 | 3% | 1% | -69% | -91% | -90% |
| GBPUSD | 2078 | 8 | 2% | 1% | -64% | -96% | -95% |
| COPPER | 2061 | 6 | 2% | 1% | -73% | -79% | -79% |
| USDJPY | 2028 | 6 | 2% | 1% | -72% | -97% | -96% |
| NATGAS | 2023 | 10 | 2% | 1% | -54% | -77% | -77% |
| PALLADIUM | 1963 | 4 | 1% | 1% | -81% | -93% | -93% |
| AUDUSD | 1604 | 7 | 2% | 1% | -59% | -90% | -90% |
| USDCAD | 1504 | 1 | 3% | 1% | -94% | -96% | -96% |
| BRENT | 1132 | 1 | 2% | 1% | -92% | -96% | -96% |
| 10YRRATE | 564 | 2 | 3% | 1% | -67% | -78% | -76% |
| 30YRRATE | 526 | 0 | 3% | 1% | -100% | -95% | -93% |
| 2YRRATE | 523 | 4 | 4% | 2% | -29% | -58% | -57% |
| 5YRRATE | 514 | 2 | 4% | 2% | -64% | -94% | -95% |
| INX | 142 | 1 | 2% | 1% | -34% | -96% | -96% |
| USDMXN | 70 | 0 | 0% | 0% | -100% | -100% | -100% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 35802 | 136 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 34592 | 126 | 4% | 2% | -58% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6108 | 25 | 2% | 1% | -24% | -79% | -79% |
| 0.05–0.1% | 6697 | 27 | 3% | 1% | -35% | -89% | -88% |
| 0.1–0.2% | 10434 | 37 | 5% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 13224 | 58 | 7% | 3% | -50% | -86% | -86% |
| Over 0.5% | 5564 | 25 | 7% | 3% | -53% | -87% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 16881 | 52 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 16719 | 82 | 4% | 2% | -44% | -86% | -85% |
| Afternoon (12–6pm) | 17254 | 76 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 19540 | 52 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,181 |
| Time from buy to best bounce (bounced bets) | 51 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 11/29 7:59:32 AM | BTC | UP | 27 sec | -0.138% | 0¢ | ❌ Lost | $0.00 |
| 11/29 7:59:32 AM | ZEC | DOWN | 27 sec | +0.083% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 7:57:51 AM | SOL | UP | 2.1 min | -0.247% | 3¢ | ❌ Lost | -$0.15 |
| 11/29 7:57:51 AM | DOGE | UP | 2.1 min | -0.278% | 23¢ | ❌ Lost | -$0.15 |
| 11/29 7:57:35 AM | ETH | UP | 2.4 min | -0.285% | 1¢ | ❌ Lost | $0.00 |
| 11/29 7:57:19 AM | XRP | UP | 2.7 min | -0.285% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 7:57:00 AM | BNB | UP | 3.0 min | -0.276% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 7:56:44 AM | NEAR | UP | 3.3 min | -0.615% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 7:42:02 AM | NEAR | DOWN | 3.0 min | +0.613% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 7:41:30 AM | ZEC | DOWN | 3.5 min | +0.821% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 7:40:36 AM | BNB | DOWN | 4.4 min | +0.317% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 7:40:20 AM | ETH | DOWN | 4.7 min | +0.557% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 7:40:20 AM | BTC | DOWN | 4.7 min | +0.549% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 7:40:20 AM | XRP | DOWN | 4.7 min | +0.616% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 7:40:20 AM | SOL | DOWN | 4.7 min | +0.577% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 7:40:20 AM | HYPE | DOWN | 4.7 min | +0.736% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 7:40:04 AM | DOGE | DOWN | 4.9 min | +0.586% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 7:29:52 AM | BNB | UP | 8 sec | -0.062% | 0¢ | ❌ Lost | $0.00 |
| 11/29 7:29:52 AM | DOGE | UP | 8 sec | -0.014% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 7:29:35 AM | ZEC | DOWN | 24 sec | +0.145% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 7:29:35 AM | SOL | DOWN | 24 sec | +0.083% | 0¢ | ❌ Lost | $0.00 |
| 11/29 7:29:17 AM | BTC | DOWN | 43 sec | +0.068% | 0¢ | ❌ Lost | $0.00 |
| 11/29 7:29:17 AM | NEAR | UP | 43 sec | -0.179% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 7:28:45 AM | ETH | UP | 75 sec | -0.153% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 7:28:29 AM | XRP | DOWN | 1.5 min | +0.170% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 7:27:21 AM | HYPE | DOWN | 2.6 min | +0.372% | 1¢ | ❌ Lost | -$0.15 |
| 11/29 7:14:47 AM | SOL | UP | 12 sec | -0.089% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 7:14:33 AM | ZEC | UP | 26 sec | -0.115% | 0¢ | ❌ Lost | -$0.15 |
| 11/29 7:14:14 AM | BTC | UP | 45 sec | -0.094% | 0¢ | ❌ Lost | $0.00 |
| 11/29 7:13:42 AM | XRP | UP | 77 sec | -0.202% | 0¢ | ❌ Lost | -$0.15 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
