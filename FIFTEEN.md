# 15-Minute 1¢ Study

*Updated Wed Dec 9, 2:54 PM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5529 finished bets | 1% | $201.00 | +34% | +3.64¢ | $78.80 / $122.20 |

*Expect about **76 buys a day** (~$11.42/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5275 | $100.30 | +18% |
| Volatility model ≥ 2%, hold to the close | 10409 | -$30.80 | -2% |
| Volatility model ≥ 5%, sell at 50¢ | 5529 | -$58.25 | -10% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 77519 | 77449 | 282 (0%) | 1.07% | -$5,408.85 (-58%) | Hold to the close: -$5,408.85 (-58%) |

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
| Volatility model | 45586 | 4.5% | 0.4% (181) | -654% | ❌ Worse |
| Momentum model | 45586 | 4.4% | 0.4% (181) | -678% | ❌ Worse |
| Mean-reversion model | 45586 | 7.9% | 0.4% (181) | -798% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 45586 | 181 | -48% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10409 | 86 | -2% | -76% | -76% | -72% |
| Volatility model ≥ 5% | 5529 | 57 | +34% | -71% | -70% | -67% |
| Volatility model ≥ 10% | 3189 | 35 | +65% | -62% | -61% | -57% |
| Momentum model ≥ 2% | 8652 | 65 | -7% | -78% | -78% | -75% |
| Momentum model ≥ 5% | 5275 | 47 | +18% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3421 | 31 | +32% | -66% | -66% | -61% |
| Mean-reversion model ≥ 2% | 18757 | 122 | -28% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13054 | 100 | -14% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8621 | 73 | -3% | -76% | -76% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 45798 | 5% | 3% | 2% | 1% | 1% | 1% |
| Commodities | 18409 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13242 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 77449 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 282 | 0% | -$5,408.85 | -58% | — |
| Sell at 2¢ | 3240 | 4% | -$8,192.45 | -88% | 47 sec |
| Sell at 3¢ | 2170 | 3% | -$8,188.55 | -88% | 49 sec |
| Sell at 5¢ | 1458 | 2% | -$8,059.15 | -86% | 63 sec |
| Sell at 10¢ | 880 | 1% | -$7,770.05 | -83% | 65 sec |
| Sell at 25¢ | 476 | 1% | -$7,165.29 | -77% | 80 sec |
| Sell at 50¢ | 302 | 0% | -$6,506.35 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4209 | 19 | 10% | 4% | -57% | -82% | -83% |
| 2–5 min | 25229 | 129 | 8% | 3% | -50% | -86% | -86% |
| 1–2 min | 19114 | 63 | 3% | 2% | -63% | -92% | -92% |
| Under 1 min | 28884 | 71 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5120 | 24 | 5% | 2% | -37% | -87% | -87% |
| HYPE | 5111 | 17 | 5% | 2% | -57% | -89% | -88% |
| SOL | 5103 | 21 | 5% | 2% | -46% | -86% | -86% |
| DOGE | 5101 | 15 | 5% | 2% | -62% | -86% | -86% |
| BNB | 5095 | 23 | 5% | 2% | -42% | -86% | -85% |
| ETH | 5090 | 21 | 7% | 3% | -48% | -82% | -82% |
| BTC | 5060 | 25 | 5% | 2% | -32% | -86% | -87% |
| XRP | 5060 | 17 | 4% | 2% | -57% | -88% | -88% |
| NEAR | 5058 | 20 | 5% | 2% | -48% | -86% | -87% |
| WTI | 2697 | 9 | 4% | 2% | -59% | -86% | -87% |
| GOLD | 2686 | 9 | 6% | 2% | -59% | -83% | -84% |
| SILVER | 2634 | 11 | 5% | 2% | -50% | -83% | -84% |
| PLATINUM | 2393 | 5 | 3% | 1% | -80% | -95% | -95% |
| EURUSD | 2347 | 7 | 3% | 1% | -72% | -91% | -91% |
| GBPUSD | 2295 | 8 | 3% | 1% | -67% | -96% | -95% |
| COPPER | 2258 | 7 | 2% | 1% | -71% | -80% | -80% |
| USDJPY | 2244 | 6 | 2% | 1% | -75% | -96% | -96% |
| NATGAS | 2230 | 11 | 3% | 1% | -54% | -79% | -78% |
| PALLADIUM | 2164 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1835 | 8 | 2% | 1% | -59% | -91% | -90% |
| USDCAD | 1725 | 1 | 3% | 1% | -95% | -96% | -95% |
| BRENT | 1347 | 2 | 2% | 1% | -86% | -96% | -96% |
| 10YRRATE | 625 | 2 | 3% | 1% | -70% | -79% | -78% |
| 30YRRATE | 605 | 1 | 3% | 1% | -85% | -95% | -94% |
| 5YRRATE | 587 | 3 | 4% | 2% | -52% | -94% | -95% |
| 2YRRATE | 570 | 4 | 4% | 2% | -35% | -61% | -60% |
| INX | 212 | 1 | 3% | 1% | -56% | -94% | -96% |
| USDMXN | 197 | 0 | 1% | 1% | -100% | -99% | -99% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 39315 | 149 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 38134 | 133 | 4% | 2% | -60% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6348 | 25 | 2% | 1% | -26% | -80% | -79% |
| 0.05–0.1% | 7022 | 29 | 3% | 1% | -32% | -89% | -88% |
| 0.1–0.2% | 11015 | 39 | 4% | 2% | -52% | -89% | -89% |
| 0.2–0.5% | 14578 | 62 | 7% | 3% | -51% | -86% | -85% |
| Over 0.5% | 6820 | 28 | 7% | 3% | -57% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 19210 | 58 | 4% | 2% | -65% | -88% | -88% |
| Morning (6am–12pm) | 18025 | 83 | 5% | 2% | -47% | -86% | -86% |
| Afternoon (12–6pm) | 18981 | 84 | 4% | 2% | -48% | -87% | -87% |
| Evening (6pm–12am) | 21233 | 57 | 4% | 2% | -69% | -89% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,234 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/9 2:44:57 PM | BTC | UP | 2 sec | -0.085% | 0¢ | ❌ Lost | $0.00 |
| 12/9 2:44:57 PM | BNB | DOWN | 2 sec | +0.026% | 0¢ | ❌ Lost | $0.00 |
| 12/9 2:44:41 PM | BRENT | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 2:44:41 PM | HYPE | UP | 18 sec | -0.123% | 0¢ | ❌ Lost | $0.00 |
| 12/9 2:44:41 PM | PLATINUM | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 2:44:41 PM | XRP | UP | 18 sec | -0.049% | 0¢ | ❌ Lost | -$0.15 |
| 12/9 2:44:41 PM | SOL | DOWN | 18 sec | +0.406% | 0¢ | ❌ Lost | $0.00 |
| 12/9 2:44:41 PM | SILVER | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 2:44:41 PM | GOLD | DOWN | 18 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/9 2:44:41 PM | WTI | DOWN | 18 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/9 2:44:18 PM | DOGE | DOWN | 41 sec | +0.179% | 0¢ | ❌ Lost | $0.00 |
| 12/9 2:44:18 PM | NEAR | DOWN | 41 sec | +0.231% | 0¢ | ❌ Lost | -$0.15 |
| 12/9 2:44:18 PM | PALLADIUM | DOWN | 41 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 2:44:02 PM | ZEC | DOWN | 58 sec | +0.635% | 1¢ | ❌ Lost | -$0.15 |
| 12/9 2:43:46 PM | NATGAS | UP | 73 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 2:42:26 PM | USDCAD | DOWN | 2.5 min | — | 7¢ | ❌ Lost | -$0.15 |
| 12/9 2:40:34 PM | ETH | UP | 4.4 min | -0.647% | 39¢ | ❌ Lost | -$0.15 |
| 12/9 2:40:34 PM | 5YRRATE | UP | 4.4 min | — | 80¢ | ✅ Won | $13.85 |
| 12/9 2:40:34 PM | COPPER | UP | 4.4 min | — | 98¢ | ✅ Won | $13.85 |
| 12/9 2:40:34 PM | USDJPY | UP | 4.4 min | — | 31¢ | ❌ Lost | -$0.15 |
| 12/9 2:40:34 PM | AUDUSD | UP | 4.4 min | — | 78¢ | ✅ Won | $13.85 |
| 12/9 2:40:34 PM | 30YRRATE | UP | 4.4 min | — | 61¢ | ✅ Won | $13.85 |
| 12/9 2:29:52 PM | 5YRRATE | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 2:29:52 PM | BNB | UP | 8 sec | -0.147% | 0¢ | ❌ Lost | $0.00 |
| 12/9 2:29:52 PM | SOL | DOWN | 8 sec | +0.059% | 0¢ | ❌ Lost | $0.00 |
| 12/9 2:29:52 PM | GBPUSD | UP | 8 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/9 2:29:52 PM | GOLD | UP | 8 sec | — | 1¢ | ❌ Lost | -$0.15 |
| 12/9 2:29:36 PM | BTC | UP | 24 sec | -0.034% | 0¢ | ❌ Lost | $0.00 |
| 12/9 2:29:36 PM | ETH | UP | 24 sec | -0.040% | 0¢ | ❌ Lost | $0.00 |
| 12/9 2:29:36 PM | HYPE | DOWN | 24 sec | +0.063% | 0¢ | ❌ Lost | $0.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
