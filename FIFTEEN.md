# 15-Minute 1¢ Study

*Updated Wed Dec 16, 10:08 AM MT. Paper money: every Kalshi 15-minute up/down market (crypto, currencies, commodities). Each time the UP or DOWN side hits 1¢ we buy 14 contracts (14¢ + 1¢ fee) and track that side's price every ~2 seconds until the window closes.*

[← Back to all bots](README.md) · [Sports 1¢ Study](STUDY.md)

## Current strategy

🟢 **Trade.** Profitable in both halves of the data over 100+ bets.

1. **Watch** every 15-minute up/down market (Volatility model ≥ 5%).
2. **Buy** the UP or DOWN side the moment it costs **1¢**: **14 contracts** with a 1¢ limit order (15¢ including the fee). One buy per side per window.
3. **Hold** until the 15 minutes are up. No selling.

| Rule | Based on | Hit rate | P&L (14 per buy) | Return | Avg per bet | Earlier half / later half |
|---|---|---|---|---|---|---|
| Volatility model ≥ 5%, hold to the close | 5719 finished bets | 1% | $181.05 | +29% | +3.17¢ | $68.90 / $112.15 |

*Expect about **72 buys a day** (~$10.80/day at risk); max loss per buy **15¢**.*

<details><summary>Runner-up rules</summary>

| Rule | Bets | P&L | Return |
|---|---|---|---|
| Momentum model ≥ 5%, hold to the close | 5450 | $82.60 | +14% |
| Volatility model ≥ 2%, hold to the close | 10755 | -$69.95 | -5% |
| Volatility model ≥ 5%, sell at 50¢ | 5719 | -$78.20 | -13% |

</details>

*Re-picked from the latest data every refresh, using only what's knowable at the moment of buying (market type, time left, price, model readings).*

## Headline

| 1¢ moments caught | Finished | Came back & won | Break-even win rate | Hold-to-close P&L | Best exit so far |
|---|---|---|---|---|---|
| 80683 | 80603 | 289 (0%) | 1.07% | -$5,683.75 (-58%) | Hold to the close: -$5,683.75 (-58%) |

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
| Volatility model | 47346 | 4.5% | 0.4% (183) | -667% | ❌ Worse |
| Momentum model | 47346 | 4.4% | 0.4% (183) | -690% | ❌ Worse |
| Mean-reversion model | 47346 | 7.9% | 0.4% (183) | -815% | ❌ Worse |

*Accuracy vs market compares the model's predictions with Kalshi's 1¢ price (log-loss skill). Positive = the model predicted outcomes better than the market.*

### Would the models have helped?

| Buy only when… | Bets | Won | Hold return | Sell@2¢ | Sell@3¢ | Sell@5¢ |
|---|---|---|---|---|---|---|
| **Any 1¢ (no model)** | 47346 | 183 | -49% | -86% | -86% | -84% |
| Volatility model ≥ 2% | 10755 | 86 | -5% | -77% | -76% | -72% |
| Volatility model ≥ 5% | 5719 | 57 | +29% | -72% | -71% | -67% |
| Volatility model ≥ 10% | 3302 | 35 | +60% | -63% | -62% | -58% |
| Momentum model ≥ 2% | 8956 | 65 | -10% | -79% | -79% | -75% |
| Momentum model ≥ 5% | 5450 | 47 | +14% | -74% | -74% | -70% |
| Momentum model ≥ 10% | 3547 | 31 | +28% | -67% | -67% | -63% |
| Mean-reversion model ≥ 2% | 19462 | 122 | -31% | -81% | -81% | -79% |
| Mean-reversion model ≥ 5% | 13555 | 100 | -18% | -79% | -79% | -76% |
| Mean-reversion model ≥ 10% | 8940 | 73 | -7% | -77% | -77% | -74% |

*Compare each row with the first one: a model helps if its filtered bets earn more.*

![Bounce curve](fifteen/charts/bounce.png)

## How high did the price bounce?

*Share of bets where the bid for our side later reached at least this much before the close.*

| Market type | Bets | ≥2¢ | ≥3¢ | ≥5¢ | ≥10¢ | ≥25¢ | ≥50¢ |
|---|---|---|---|---|---|---|---|
| Crypto | 47558 | 5% | 3% | 2% | 1% | 1% | 0% |
| Commodities | 19139 | 3% | 2% | 1% | 1% | 0% | 0% |
| Financials | 13906 | 3% | 2% | 1% | 1% | 0% | 0% |
| **All** | 80603 | 4% | 3% | 2% | 1% | 1% | 0% |

## Exit strategies

*Sell the first time our side's bid reaches the target (after Kalshi's selling fee); otherwise hold to the close. Uses our 2-second snapshots, assuming a 14-contract sale fills.*

| Strategy | Hits | Hit rate | P&L | Return | Typical wait |
|---|---|---|---|---|---|
| Hold to the close | 289 | 0% | -$5,683.75 | -58% | — |
| Sell at 2¢ | 3382 | 4% | -$8,514.43 | -88% | 47 sec |
| Sell at 3¢ | 2262 | 3% | -$8,511.57 | -87% | 49 sec |
| Sell at 5¢ | 1523 | 2% | -$8,375.80 | -86% | 63 sec |
| Sell at 10¢ | 915 | 1% | -$8,083.10 | -83% | 66 sec |
| Sell at 25¢ | 492 | 1% | -$7,471.23 | -77% | 80 sec |
| Sell at 50¢ | 307 | 0% | -$6,803.50 | -70% | 1.6 min |

![Exit strategies](fifteen/charts/exits.png)

## By time left when it hit 1¢

| Time left in window | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Over 10 min | 13 | 0 | 31% | 23% | -100% | -47% | -20% |
| 5–10 min | 4433 | 19 | 10% | 4% | -59% | -82% | -83% |
| 2–5 min | 26318 | 129 | 8% | 3% | -52% | -86% | -86% |
| 1–2 min | 19835 | 68 | 3% | 2% | -61% | -92% | -92% |
| Under 1 min | 30004 | 73 | 1% | 0% | -64% | -87% | -87% |

## By market

| Market | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| ZEC | 5315 | 24 | 5% | 2% | -39% | -87% | -87% |
| HYPE | 5310 | 17 | 5% | 2% | -58% | -89% | -87% |
| SOL | 5299 | 21 | 5% | 2% | -48% | -87% | -87% |
| DOGE | 5294 | 15 | 5% | 2% | -63% | -86% | -86% |
| ETH | 5291 | 21 | 7% | 3% | -50% | -82% | -82% |
| BNB | 5288 | 24 | 5% | 2% | -41% | -86% | -86% |
| XRP | 5256 | 17 | 4% | 2% | -58% | -88% | -88% |
| BTC | 5254 | 25 | 5% | 2% | -34% | -86% | -88% |
| NEAR | 5251 | 21 | 5% | 2% | -47% | -86% | -87% |
| WTI | 2789 | 10 | 4% | 2% | -55% | -82% | -83% |
| GOLD | 2783 | 9 | 6% | 2% | -60% | -83% | -84% |
| SILVER | 2734 | 11 | 5% | 2% | -52% | -84% | -84% |
| PLATINUM | 2485 | 5 | 3% | 1% | -81% | -95% | -95% |
| EURUSD | 2432 | 7 | 3% | 1% | -73% | -91% | -91% |
| GBPUSD | 2394 | 9 | 3% | 1% | -65% | -95% | -95% |
| COPPER | 2344 | 7 | 2% | 1% | -72% | -81% | -80% |
| USDJPY | 2324 | 6 | 2% | 1% | -76% | -96% | -95% |
| NATGAS | 2313 | 11 | 3% | 1% | -56% | -79% | -79% |
| PALLADIUM | 2253 | 4 | 2% | 1% | -83% | -93% | -93% |
| AUDUSD | 1928 | 9 | 2% | 1% | -56% | -91% | -90% |
| USDCAD | 1816 | 3 | 3% | 1% | -85% | -95% | -95% |
| BRENT | 1438 | 2 | 2% | 1% | -87% | -97% | -96% |
| 10YRRATE | 653 | 2 | 3% | 1% | -71% | -80% | -79% |
| 30YRRATE | 648 | 1 | 2% | 1% | -86% | -96% | -94% |
| 5YRRATE | 628 | 3 | 3% | 2% | -55% | -94% | -95% |
| 2YRRATE | 595 | 4 | 3% | 2% | -37% | -63% | -62% |
| USDMXN | 261 | 0 | 0% | 0% | -100% | -99% | -99% |
| INX | 227 | 1 | 4% | 1% | -59% | -94% | -95% |

## UP vs DOWN

| Side | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| UP (bought YES) | 40922 | 154 | 4% | 2% | -56% | -88% | -88% |
| DOWN (bought NO) | 39681 | 135 | 4% | 2% | -61% | -87% | -87% |

## By how far price had to move (crypto)

*Distance between the coin's live price (Coinbase) and the window's target price when we bought.*

| Gap to target at buy | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Under 0.05% | 6547 | 25 | 2% | 1% | -28% | -80% | -80% |
| 0.05–0.1% | 7270 | 29 | 3% | 1% | -34% | -89% | -89% |
| 0.1–0.2% | 11466 | 40 | 4% | 2% | -53% | -89% | -89% |
| 0.2–0.5% | 15254 | 63 | 7% | 3% | -52% | -85% | -85% |
| Over 0.5% | 7006 | 28 | 7% | 3% | -58% | -86% | -87% |

## By time of day

| When (MT) | Bets | Won | ≥2¢ | ≥5¢ | Hold return | Sell@2¢ | Sell@3¢ |
|---|---|---|---|---|---|---|---|
| Night (12–6am MT) | 20362 | 61 | 4% | 2% | -66% | -88% | -88% |
| Morning (6am–12pm) | 18452 | 84 | 5% | 2% | -48% | -86% | -86% |
| Afternoon (12–6pm) | 19435 | 85 | 4% | 2% | -48% | -86% | -86% |
| Evening (6pm–12am) | 22354 | 59 | 4% | 2% | -69% | -90% | -89% |

## Speed & liquidity

| Metric | Typical (median) |
|---|---|
| Our buy vs Kalshi's first 1¢ trade | 26 sec |
| Contracts traded at 1¢ after our buy (room to buy more) | 5,290 |
| Time from buy to best bounce (bounced bets) | 52 sec |
| Price snapshots per bet | 42 |

![Price paths](fifteen/charts/paths.png)

## Latest bets

| When (MT) | Market | Side | Time left | Gap | Peak bid | Result | Hold P&L |
|---|---|---|---|---|---|---|---|
| 12/16 9:59:41 AM | USDJPY | UP | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:59:41 AM | ETH | UP | 18 sec | -0.133% | 0¢ | ❌ Lost | $0.00 |
| 12/16 9:59:41 AM | GBPUSD | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:59:41 AM | 5YRRATE | DOWN | 18 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:59:25 AM | DOGE | DOWN | 34 sec | +0.196% | 0¢ | ❌ Lost | $0.00 |
| 12/16 9:59:25 AM | SOL | DOWN | 34 sec | +0.120% | 0¢ | ❌ Lost | $0.00 |
| 12/16 9:59:25 AM | 2YRRATE | DOWN | 34 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:59:09 AM | BTC | DOWN | 50 sec | +0.226% | 0¢ | ❌ Lost | $0.00 |
| 12/16 9:59:09 AM | BRENT | DOWN | 50 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:59:09 AM | XRP | DOWN | 50 sec | +0.180% | 0¢ | ❌ Lost | $0.00 |
| 12/16 9:59:09 AM | BNB | DOWN | 50 sec | +0.168% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 9:58:53 AM | COPPER | UP | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:58:53 AM | USDMXN | DOWN | 66 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:57:41 AM | ZEC | UP | 2.3 min | -0.860% | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:57:26 AM | SILVER | DOWN | 2.5 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 9:57:06 AM | HYPE | DOWN | 2.9 min | +0.479% | 4¢ | ❌ Lost | -$0.15 |
| 12/16 9:54:53 AM | GOLD | DOWN | 5.1 min | — | 1¢ | ❌ Lost | -$0.15 |
| 12/16 9:44:50 AM | GOLD | DOWN | 9 sec | — | 0¢ | ❌ Lost | $0.00 |
| 12/16 9:44:50 AM | BNB | DOWN | 9 sec | -0.058% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 9:44:30 AM | BTC | DOWN | 30 sec | +0.237% | 0¢ | ❌ Lost | $0.00 |
| 12/16 9:44:30 AM | USDJPY | DOWN | 30 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:44:30 AM | XRP | DOWN | 30 sec | +0.181% | 0¢ | ❌ Lost | $0.00 |
| 12/16 9:44:14 AM | ETH | DOWN | 46 sec | +0.182% | 0¢ | ❌ Lost | $0.00 |
| 12/16 9:44:14 AM | DOGE | DOWN | 46 sec | +0.168% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 9:43:43 AM | SOL | DOWN | 76 sec | +0.317% | 1¢ | ❌ Lost | -$0.15 |
| 12/16 9:43:43 AM | 2YRRATE | DOWN | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:43:43 AM | NEAR | DOWN | 76 sec | +0.561% | 0¢ | ❌ Lost | $0.00 |
| 12/16 9:43:43 AM | SILVER | DOWN | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:43:43 AM | GBPUSD | DOWN | 76 sec | — | 0¢ | ❌ Lost | -$0.15 |
| 12/16 9:43:07 AM | BNB | UP | 1.9 min | -0.364% | 99¢ | ✅ Won | $14.00 |

## Raw data

- [fifteen/bets.csv](fifteen/bets.csv) — one row per bet with every metric
- `fifteen/snaps/` — our ~2-second bid/ask snapshots for every open bet, one file per day
- `fifteen/ticks/` — every Kalshi trade in each market from 1 min before our buy to the close
- [fifteen/status.json](fifteen/status.json) — bot health
